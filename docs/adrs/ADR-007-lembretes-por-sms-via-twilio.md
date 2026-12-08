# ADR-007: Lembretes por SMS via Twilio em vez de e-mail

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte (CEO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - amended by [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md): o SMS deixou de ser o canal principal e virou fallback do WhatsApp
  - depends on [ADR-006](ADR-006-interface-canal-lembrete-para-desacoplar-o-canal-de-envio.md)

## Contexto e problema

Em março de 2020, Helena conversou com seis clínicas, e todas disseram que o paciente não lia o e-mail de lembrete. A Odonto Vila Mariana mediu as faltas subindo para 22% em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp (Slack #arquitetura, 2020-03-10).

O problema era reduzir as faltas trocando ou complementando o canal de lembrete.

## Fatores de decisão

- O paciente não abre o e-mail, e o problema não é de horário (Helena).
- O WhatsApp oficial era "bem burocrático" naquele momento, e o SMS dava para fazer rápido (Juliana).
- Rafael preferia usar um provedor externo a construir algo próprio: "não vou inventar nada".

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário** (por exemplo, 24h e 2h antes), sugestão do Marcos.
2. **SMS por provedor externo (Twilio).**
3. **WhatsApp.**

## Decisão

Opção 2. Rafael: "ficar só no e-mail não resolve as faltas. vamos de SMS". O provedor escolhido foi o Twilio: "API simples e tem número brasileiro". O SMS entrou como implementação da interface da ADR-006 e foi configurado como canal único no `.env`. O rollout começou pelas três parceiras e depois passou às demais (2020-03-16).

- A opção 1 foi descartada porque o paciente não abre o e-mail, qualquer que seja o horário.
- A opção 3 foi adiada por causa da burocracia do WhatsApp oficial, e a arquitetura ficou preparada para ela (ADR-006).

**Needs Input:** as fontes não registram outros provedores de SMS comparados com o Twilio, nem a análise de custo. Marcos ficou de mandar "a planilha" de custo por SMS, que não está no material exportado.

## Consequências

### Positivas

- Novo canal em produção em uma semana (`8aad430`, `ecca671`).
- O canal de e-mail ficou sem uso e foi removido do código em 2023 (`5b4aca3`). No HEAD, `MAIL_MAILER=log`, e o mailhog saiu do compose em 2024 (`9ca4b39`).

### Negativas

- Custo por mensagem e dependência de um provedor externo. Em 2023, Rafael citou que "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Slack #geral, 2023-09-12).
- Telefone mal formatado passou a quebrar o envio, como no caso do telefone sem DDD (`13eb367`, `app/Lembretes/Telefone.php`).
- Instabilidade do provedor afeta a fila. Em 2024-03-11, timeouts do Twilio deixaram jobs presos e alguns lembretes repetidos (Slack #arquitetura, 2024-03-12).
- Decisão emendada pela ADR-015: o SMS hoje só sai quando o paciente não aceitou WhatsApp ou quando o WhatsApp falha.

## Evidências

- Commits: `8aad430` (canal de SMS via Twilio), `ecca671` (configuração dos lembretes no env), `13eb367` (telefone sem DDD), `4c4d6a8` (testes dos canais).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16 e 2024-03-12); `contexto/slack/geral.md` (2023-09-12).
