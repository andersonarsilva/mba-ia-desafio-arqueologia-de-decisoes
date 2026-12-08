# ADR-015: WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Relações:**
  - amends [ADR-007](ADR-007-lembretes-por-sms-via-twilio.md): o SMS deixa de ser o canal único e passa a ser fallback
  - depends on [ADR-006](ADR-006-interface-canal-lembrete-para-desacoplar-o-canal-de-envio.md)

## Contexto e problema

O WhatsApp era pedido pelas clínicas desde 2020, mas foi adiado porque o canal oficial era "bem burocrático" (ADR-007). Em 2023, o SMS era caro por mensagem e o paciente o lia "muito menos que whatsapp" (Rafael, Slack #geral, 2023-09-12).

O problema era reduzir as faltas com um canal que o paciente lê, respeitando o consentimento do paciente e mantendo um caminho alternativo quando o WhatsApp não puder ser usado.

## Fatores de decisão

- Efeito nas faltas: o piloto em 40 clínicas, em julho e agosto, mostrou queda de 18% para 11%.
- Custo por mensagem.
- Menos intermediários guardando dado de paciente.
- Consentimento explícito do paciente para receber WhatsApp.

## Opções consideradas

1. **Ficar só no SMS**, que já funcionava (pergunta do Thiago).
2. **WhatsApp por um BSP** (Business Solution Provider), o caminho "mais comum" segundo o Thiago.
3. **WhatsApp direto na Cloud API da Meta**, com SMS de fallback.

## Decisão

Opção 3, anunciada por Rafael em 2023-09-12: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback". O WhatsApp só vai para pacientes com `aceita_whatsapp` marcado. Sem aceite, ou se a mensagem falhar, sai SMS. No código, o WhatsApp entrou como mais uma implementação de `CanalLembrete`, e uma cadeia (`CanalComFallback`) tenta os canais na ordem de `config/lembretes.php` (`['whatsapp', 'sms']`).

- A opção 1 foi descartada porque o SMS corresponde aos 18% de faltas do piloto, é caro por mensagem e é pouco lido.
- A opção 2 foi descartada porque os dois BSPs avaliados "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana). A Cloud API direta "ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

### Divergência entre as fontes sobre o piloto

O Slack cita um piloto em 40 clínicas em julho e agosto de 2023. No histórico do git, porém, o canal de WhatsApp só aparece em `174d1ba` (2023-09-05), o opt-in em `e1dc55f` (2023-09-06) e a cadeia com fallback em `16d93d2` (2023-09-12). Não há commit de piloto antes de setembro. **Needs Input:** as fontes não dizem como o piloto rodou, se foi em branch não integrado, em outro sistema ou por envio manual, nem quais BSPs foram avaliados. Esta ADR usa a data do anúncio e do commit da cadeia (2023-09-12) e registra os números do piloto como informados no Slack, sem confirmação no repositório.

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto, segundo Rafael (Slack #geral, 2023-09-12).
- O job quase não mudou, graças à ADR-006 ("a interface de 2020 se pagou").
- A falha de um canal não perde o lembrete: a cadeia registra o erro e tenta o próximo. Só lança `FalhaNoEnvioDoLembrete` se nenhum canal conseguir, e aí a fila faz retry (`app/Lembretes/CanalComFallback.php`).
- Consentimento registrado por paciente (`aceita_whatsapp`).

### Negativas

- Mais um provedor externo e mais uma credencial (`WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`), além de dependência de template aprovado na Meta e de versão da Graph API (`v18.0` por padrão em `config/lembretes.php`).
- O opt-in só existe no cadastro do painel. No app, ficou "para a próxima versão" (Beatriz), e as fontes não confirmam se entrou.
- A cadeia pode enviar o lembrete duas vezes, se o WhatsApp falhar depois de entregar e o SMS sair em seguida. As fontes não tratam esse caso.
- O canal de e-mail ficou sem uso e foi removido em `5b4aca3`.

## Evidências

- Commits: `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10).
