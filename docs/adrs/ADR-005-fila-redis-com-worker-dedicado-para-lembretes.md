# ADR-005: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-004](ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md)
  - relates to [ADR-010](ADR-010-migracao-da-vps-para-servicos-gerenciados-da-aws.md): o SQS, descartado aqui por a empresa não estar na AWS, ficou para ser revisto se ela fosse para lá

## Contexto e problema

Em fevereiro de 2020, o `lembretes:enviar` síncrono (ADR-004) levava até 14 minutos para rodar e o cron o chamava a cada 10. Execuções sobrepostas pegavam os mesmos agendamentos, e pacientes recebiam o lembrete duas ou três vezes. A Clínica Movimento reclamou (Slack #arquitetura, 2020-02-11).

Colocar `withoutOverlapping` no schedule resolveria a duplicação, mas não o tempo: a execução seguinte só pularia e os lembretes atrasariam (Juliana). A decisão foi tirar o envio de dentro do comando. Faltava escolher o mecanismo.

## Fatores de decisão

- Não sobrecarregar o Postgres, que "já fica apertado na VPS de tarde" (Rafael).
- Não criar dúvida sobre em qual schema ficaria a tabela da fila (consequência da ADR-003).
- Não depender de um provedor de nuvem que a empresa ainda não usava.
- Usar o suporte a filas que o Laravel já oferece.

## Opções consideradas

1. **Driver `database`** (tabela `jobs` no Postgres).
2. **Amazon SQS.**
3. **Redis** com um worker em contêiner separado.

## Decisão

Opção 3: Redis com worker dedicado. O comando passa a ser `lembretes:enfileirar` e só seleciona o que precisa sair, despachando um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes`, separada da `default`. O `withoutOverlapping` entra junto. Um lock no cache por agendamento evita despachar o mesmo lembrete duas vezes (Slack #arquitetura, 2020-02-12).

- A opção 1 foi descartada porque o polling e os locks do worker na tabela `jobs` pesariam no Postgres, e ainda havia a dúvida do schema.
- A opção 2 foi descartada porque a empresa não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael).

## Consequências

### Positivas

- O enfileiramento caiu para 3 segundos, e não houve mais reclamação de lembrete duplicado (Slack #arquitetura, 2020-02-17 e 2020-02-18).
- Os jobs que falham ficam no Redis e podem ser reprocessados. Isso permitiu reenviar lembretes depois do incidente de 2022-04-12 (postmortem, "O que funcionou").
- O Redis passou a ser reaproveitado para cache e sessões (ADR-012).
- No HEAD, a estrutura continua a mesma: `app/Console/Commands/EnfileirarLembretes.php` despacha `app/Jobs/EnviarLembreteAgendamento.php`, protegido por `Cache::add`, e o contêiner `worker` roda `queue:work redis --queue=notificacoes,default`.

### Negativas

- Mais um serviço para operar (Redis) e mais um processo de longa duração (worker, inicialmente sob supervisor na VPS).
- Timeouts mal combinados entre job e worker causaram jobs presos e SMS repetidos em 2024. Foi preciso ajustar `$timeout`, `$tries` e `$backoff` no job e `--tries`/`--timeout` no worker, coerentes com o `retry_after` (`83763e2`; Slack #arquitetura, 2024-03-12).
- A entrega passou a ser assíncrona e com tentativas. Por isso a idempotência depende do lock no cache e da verificação de `lembrete_enviado_em` dentro do job.

## Evidências

- Commits: `e4cf1d5` (Redis e worker no docker-compose), `2fb26b9` (job de envio), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila), `83763e2` (timeout, tries e backoff).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf` (existiu até `cad4e26`).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18 e 2024-03-12); `docs/postmortems/2022-04-12-deploy-travado.md`.
