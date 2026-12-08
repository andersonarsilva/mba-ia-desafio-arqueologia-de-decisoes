# Mapeamento de fontes (artefato intermediário)

Rascunho de trabalho usado para montar as ADRs. Não é uma ADR. Ele cruza cada decisão candidata com as três fontes (código no HEAD, histórico do git e rastros) e registra o que cada fonte prova.

## Fontes lidas

| Fonte | O que prova | Limite |
|-------|-------------|--------|
| `git log main` (163 commits, 2019-04-01 a 2025-11-18, mais 2 commits de 2026 com o material do desafio) | o que mudou e quando | não diz por quê |
| `contexto/atas/2019-04-02-kickoff-tecnico.md` | motivos e alternativas de 2019 | escrita pela Juliana; comentários laterais perdidos |
| `contexto/atas/2022-05-20-reuniao-tenancy.md` | opções (a)–(d) da tenancy e a condição da DPO | export do Notion |
| `contexto/emails/2022-05-03-dpo-criptografia.md` | orientação da DPO e aceite do Rafael (2022-05-04) | — |
| `contexto/slack/arquitetura.md` | discussões de 2019–2025 | mensagens apagadas não aparecem; DMs e calls perdidas |
| `contexto/slack/geral.md` | anúncios e divergências de 2022 em diante | recorte só a partir de 2022 |
| `docs/ARQUITETURA.md` | estado de 2019 e planos | desatualizado desde 2019-07 |
| `docs/postmortems/2022-04-12-deploy-travado.md` | infraestrutura de 2022 e a causa da ADR-014 | — |

## Decisão → prova

| ADR | Discussão (rastro) | Primeiro commit | Último commit que implementa | Data adotada |
|-----|--------------------|-----------------|------------------------------|--------------|
| 001 | ata 2019-04-02 | `c5c258b` (2019-04-01) | `92b00f0` (2019-04-01) | 2019-04-02 (ata) |
| 002 | ata 2019-04-02 (sem motivo) | `c5c258b` | `c5c258b` | 2019-04-02 (ata) |
| 003 | ata 2019-04-02 | `3b304c1` (2019-05-06) | `47031f4` (2019-05-17) | 2019-04-02 (ata) |
| 004 | ata 2019-04-02; Slack 2019-06-03 | `2187466` (2019-06-04) | `4115d91` (2019-07-05) | 2019-06-03 (Slack) |
| 005 | Slack 2020-02-11/12 | `e4cf1d5` (2020-02-12) | `8142e75` (2020-02-27) | 2020-02-12 |
| 006 | Slack 2020-03-10 | `850b301` (2020-03-10) | `ecca671` (2020-03-16) | 2020-03-10 |
| 007 | Slack 2020-03-10 | `8aad430` (2020-03-12) | `ecca671` (2020-03-16) | 2020-03-10 |
| 008 | Slack 2021-02-17 | `e75f608` (2021-03-04) | `4f09b9c` (2021-03-23) | 2021-02-17 |
| 009 | Slack 2021-02-17 | `4381c6b` (2021-03-02) | `e75f608` (2021-03-04) | 2021-02-17 |
| 010 | Slack 2021-06-07 (só depois de feita) | `69b2887` (2021-05-11) | `3f8c39d` (2021-06-22) | 2021-06-07 (Slack) |
| 011 | Slack 2021-08-10 | `72295a3` (2021-08-10) | `220dd2e` (2021-08-12) | 2021-08-10 |
| 012 | Slack 2021-08-10 | `4e96d46` (2021-08-17) | `4e96d46` | 2021-08-10 |
| 013 | e-mail 2022-05-03/04 | `1be1d22` (2022-05-10) | `1896d92` (2022-05-17) | 2022-05-04 (aceite) |
| 014 | ata 2022-05-20 | `396964c` (2022-06-07) | `827b1b7` (2022-06-28) | 2022-05-20 (ata) |
| 015 | Slack #geral 2023-09-12 | `174d1ba` (2023-09-05) | `0e38e8f` (2023-09-19) | 2023-09-12 |

## Lacunas (viraram Needs Input)

- ADR-002: por que Postgres e se houve alternativas.
- ADR-004: alternativas ao envio síncrono em 2019.
- ADR-006: se o canal por clínica voltou a ser discutido.
- ADR-007: outros provedores de SMS e a planilha de custo.
- ADR-008: por que o GraphQL do plano de 2019 foi abandonado.
- ADR-010: motivo, alternativas e data da migração para a AWS; por que a fila não foi para o SQS.
- ADR-011 e ADR-012: alternativas ao S3 e ao Redis (EFS, afinidade de sessão, sessão no banco).
- ADR-013: onde ficam as chaves em produção e se a conversão rodou em todos os schemas.
- ADR-014: por que o job deixou de carregar `tenant_id` no payload, ao contrário do que a ata previa; atualização do RIPD.
- ADR-015: como rodou o piloto de julho e agosto, sem commits antes de setembro; quais BSPs foram avaliados.

## Divergências

- **Motivo da unificação (ADR-014):** a ata de 2022 diz que foi o deploy, e o Slack de 2023 diz que foi economia de RDS. Adotada a ata.
- **API (ADR-008):** o plano de 2019 previa GraphQL, e a decisão de 2021 foi REST. Não há fonte que explique a mudança.
- **Piloto do WhatsApp (ADR-015):** o Slack fala em piloto em julho e agosto, mas o git só tem commits em setembro.
- **S3 local:** o Slack de 2021 cita MinIO, e o HEAD usa `adobe/s3mock` desde `23ac85a`. Não é divergência de motivo, mas o HLD e o C2 seguem o HEAD.
