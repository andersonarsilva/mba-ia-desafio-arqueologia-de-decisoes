# ADR-006: Interface `CanalLembrete` para desacoplar o envio do canal

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, com Marcos Teixeira e Juliana Prado
- **Relações:**
  - depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md): a interface é usada pelo job da fila

## Contexto e problema

Em março de 2020, as clínicas relataram que os pacientes não liam o e-mail de lembrete, e o time decidiu enviar SMS (ADR-007). Helena pediu que o sistema já ficasse preparado para o WhatsApp: "um dia vai ter WhatsApp, deixa preparado" (Slack #arquitetura, 2020-03-10).

A questão era como o job de envio (ADR-005) deveria falar com o provedor sem ficar amarrado a ele.

## Opções consideradas

1. **O job chama o provedor (Twilio) diretamente.**
2. **Uma interface de canal** (`CanalLembrete`, com `enviar($paciente, $mensagem)`), em que e-mail e SMS são implementações e o job depende só da interface.
3. Quanto à escolha do canal: **por clínica, nas configurações** (pergunta da Juliana) ou **um canal para todos, configurado no `.env`**.

## Decisão

Opção 2, com um canal para todos configurado no `.env`. Rafael: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` [...] e o e-mail vira só uma implementação dela. o SMS é outra implementação. quando vier whatsapp é só mais uma". A escolha por clínica foi adiada: "por enquanto simples: um canal pra todo mundo, configurado no .env".

**Needs Input:** as fontes não dizem se a configuração do canal por clínica voltou a ser discutida depois. No HEAD, a lista de canais continua global, em `config/lembretes.php`.

## Consequências

### Positivas

- Novos canais entraram sem mexer no job. Em 2020-07 entrou o `LogCanal` para desenvolvimento (`8e6ba6a`). Em 2023 o WhatsApp entrou "como mais uma implementação do `CanalLembrete` [...] quase não mexemos no job". Juliana comentou: "a interface de 2020 se pagou" (Slack #geral, 2023-09-12; ADR-015).
- Os canais podem ser testados isoladamente (`4c4d6a8`, `tests/Unit/CanalComFallbackTest.php`).
- No HEAD, `app/Lembretes/CanalLembrete.php` define `nome()`, `aceita()` e `enviar()`, e o container de serviços resolve o canal por `FabricaDeCanais` (`app/Providers/AppServiceProvider.php`).

### Negativas

- Uma camada a mais de indireção para entender o fluxo de envio.
- Como o canal é global, nenhuma clínica tem um canal diferente das outras.

## Evidências

- Commits: `850b301` (interface de canal para os lembretes), `ecca671` (configuração dos lembretes no env), `8e6ba6a` (canal log em dev), `16d93d2` (método `aceita` e cadeia de canais, já sob a ADR-015).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Providers/AppServiceProvider.php`, `config/lembretes.php`, `app/Lembretes/Canais/EmailCanal.php` (existiu até `5b4aca3`).
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10); `contexto/slack/geral.md` (2023-09-12).
