# ADR-004: Envio síncrono de lembretes por comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-03
- **Decisores:** Juliana Prado, Rafael Lima
- **Relações:**
  - superseded by [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O escopo do MVP incluía o "lembrete do atendimento para o paciente por e-mail" (ata do kickoff, item 1). Na mesma ata, a forma de execução ficou só esboçada: "Lembretes: comando agendado no cron (detalhes com a Juliana)". O MVP atendia três clínicas.

A questão era como disparar os lembretes: que processo envia, quando e de que forma.

## Opções consideradas

1. **Comando agendado que seleciona e envia os lembretes na hora, de forma síncrona**, chamado pelo cron.
2. **Needs Input:** as fontes não registram outra alternativa avaliada em 2019, como fila ou envio assíncrono. A frase "por enquanto síncrono mesmo" sugere que o envio assíncrono foi lembrado como possibilidade futura, mas não há registro de uma avaliação.

## Decisão

Opção 1. O comando `lembretes:enviar` roda a cada 10 minutos pelo schedule do Laravel (o cron do servidor chama `schedule:run` a cada minuto). Ele busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora pelo SMTP configurado e grava `lembrete_enviado_em`. O motivo registrado para ser síncrono foi o volume: "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, Slack #arquitetura, 2019-06-03).

## Consequências

### Positivas

- Implementação simples e rápida para o MVP: um comando, uma coluna `lembrete_enviado_em` e um e-mail (`2187466`).
- Nenhuma infraestrutura nova além do cron que a VPS já tinha.

### Negativas

- O tempo de execução cresce com o volume. Em fevereiro de 2020 o comando levou 14 minutos para rodar. Como o cron dispara a cada 10, duas execuções se sobrepuseram e pacientes receberam o lembrete duas ou três vezes (Slack #arquitetura, 2020-02-11).
- O envio é feito em série e depende da latência do SMTP da VPS, que "fica lento de tarde" (Juliana, 2020-02-11).
- Esses problemas levaram à substituição pela ADR-005.

## Evidências

- Commits: `2187466` (lembrete de consulta por e-mail), `4115d91` (não manda lembrete para agendamento cancelado), `d79772d` (o comando vira `lembretes:enfileirar`, já sob a ADR-005).
- Arquivos: `app/Console/Commands/EnviarLembretes.php` (existiu até `d79772d`), `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`, `docs/ARQUITETURA.md` (seção "Lembretes").
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`; `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11).
