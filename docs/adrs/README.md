# Decisões arquiteturais da Horalis (2019–2025)

Esta pasta é a porta de entrada das decisões arquiteturais da Horalis. As ADRs foram reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Cada ADR segue o formato MADR e cita os commits, os arquivos e os rastros em que se apoia. Onde as fontes não respondem, a ADR traz a marcação **Needs Input** em vez de um palpite.

Status usados: `Proposed`, `Accepted`, `Rejected`, `Deprecated` e `Superseded`. Relações usadas: `supersedes`/`superseded by`, `amends`/`amended by`, `depends on` e `relates to`.

## Linha do tempo

| # | Título | Status | Data | Relações |
|---|--------|--------|------|----------|
| [ADR-001](ADR-001-monolito-laravel-com-telas-em-blade.md) | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | 2019-04-02 | relates to ADR-008 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-02 | — |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | Isolamento dos dados por um schema do Postgres por clínica | Superseded | 2019-04-02 | superseded by ADR-014; depends on ADR-002 |
| [ADR-004](ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md) | Envio síncrono de lembretes por comando agendado no cron | Superseded | 2019-06-03 | superseded by ADR-005 |
| [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | supersedes ADR-004; relates to ADR-010 |
| [ADR-006](ADR-006-interface-canal-lembrete-para-desacoplar-o-canal-de-envio.md) | Interface `CanalLembrete` para desacoplar o envio do canal | Accepted | 2020-03-10 | depends on ADR-005 |
| [ADR-007](ADR-007-lembretes-por-sms-via-twilio.md) | Lembretes por SMS via Twilio em vez de e-mail | Accepted | 2020-03-10 | amended by ADR-015; depends on ADR-006 |
| [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md) | API REST versionada na URL (`/api/v1`) para o app do paciente | Accepted | 2021-02-17 | relates to ADR-001 |
| [ADR-009](ADR-009-autenticacao-da-api-com-tokens-opacos-do-sanctum.md) | Autenticação da API com tokens opacos do Laravel Sanctum | Accepted | 2021-02-17 | depends on ADR-008 |
| [ADR-010](ADR-010-migracao-da-vps-para-servicos-gerenciados-da-aws.md) | Migração da VPS para serviços gerenciados da AWS | Accepted | 2021-06-07 | relates to ADR-005 |
| [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com download por URL pré-assinada | Accepted | 2021-08-10 | depends on ADR-010; relates to ADR-012 |
| [ADR-012](ADR-012-sessoes-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 | depends on ADR-005; relates to ADR-011 |
| [ADR-013](ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md) | Criptografia em nível de campo de CPF e notas clínicas, com hash para busca por CPF | Accepted | 2022-05-04 | — |
| [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 | supersedes ADR-003; depends on ADR-013 |
| [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) | WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS | Accepted | 2023-09-12 | amends ADR-007; depends on ADR-006 |

A linha do tempo mostra quatro fases:

- **2019, MVP:** ADR-001 a ADR-004. Monólito, Postgres, um schema por clínica e lembrete síncrono, com 3 clínicas e prazo de 3 meses.
- **2020, crescimento dos lembretes:** ADR-005 a ADR-007. A fila resolve a duplicação, e a interface de canal abre caminho para o SMS.
- **2021, app e nuvem:** ADR-008 a ADR-012. API para o app, ida para a AWS e aplicação sem estado local para rodar em várias instâncias.
- **2022–2023, consequências da escala:** ADR-013 a ADR-015. O deploy de 5h30 leva ao schema único, condicionado à criptografia de campos, e o WhatsApp substitui o SMS como canal principal.

Não há decisão arquitetural registrada em 2024–2025. Os commits desse período são manutenção, correção e refatoração interna. Ver os candidatos descartados abaixo.

## Grafo de relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs, uma por par. A seta parte da ADR que declara `supersedes`, `amends` ou `depends on`. As relações `relates to` aparecem como linhas sem direção.

```mermaid
flowchart LR
    A001["ADR-001<br/>Monólito Laravel + Blade"]
    A002["ADR-002<br/>PostgreSQL"]
    A003["ADR-003<br/>Schema por clínica<br/>(Superseded)"]
    A004["ADR-004<br/>Lembrete síncrono no cron<br/>(Superseded)"]
    A005["ADR-005<br/>Fila Redis + worker"]
    A006["ADR-006<br/>Interface CanalLembrete"]
    A007["ADR-007<br/>SMS via Twilio"]
    A008["ADR-008<br/>API REST /api/v1"]
    A009["ADR-009<br/>Sanctum"]
    A010["ADR-010<br/>Migração para a AWS"]
    A011["ADR-011<br/>Anexos no S3"]
    A012["ADR-012<br/>Sessões no Redis"]
    A013["ADR-013<br/>Criptografia de campos"]
    A014["ADR-014<br/>Schema único + tenant_id"]
    A015["ADR-015<br/>WhatsApp + fallback SMS"]

    A003 -->|depends on| A002
    A005 -->|supersedes| A004
    A006 -->|depends on| A005
    A007 -->|depends on| A006
    A008 ---|relates to| A001
    A009 -->|depends on| A008
    A010 ---|relates to| A005
    A011 -->|depends on| A010
    A011 ---|relates to| A012
    A012 -->|depends on| A005
    A014 -->|supersedes| A003
    A014 -->|depends on| A013
    A015 -->|amends| A007
    A015 -->|depends on| A006

    classDef superseded fill:#eeeeee,stroke:#999999,color:#555555
    class A003,A004 superseded
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Uma decisão só vira ADR se for **estrutural** (molda a arquitetura e é cara de reverter), **evidente** (há prova nas fontes de que foi uma decisão, e não só um acontecimento) e **estável** (vigorou por tempo relevante, e não foi um teste nem um ajuste pontual).

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|--------------------------|
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`, revertidos por `a9de541`, `307e564` e `c99efbb`; Slack #geral, 2023-05-09 a 2023-06-07 | **Não é estável.** Foi um teste com prazo ("é teste. duas semanas e a gente decide"), revertido em três semanas, sem deixar estrutura no sistema. Registrar como ADR, mesmo `Rejected`, transformaria um experimento em decisão. O resultado aparece como contexto na ADR-002 (a busca no banco segue suficiente). |
| Troca do php-cs-fixer pelo Laravel Pint | `d179407`, `97ab0bf`; Slack #geral, 2023-01-10 | **Não é estrutural.** Ferramenta de formatação, que não muda componentes, dados nem integrações e pode ser revertida sem impacto no sistema. O commit de formatação de 120 arquivos é ruído no histórico, não arquitetura. |
| Upgrades do Laravel e do PHP (6/7.4, 8/8.0, 9/8.1, 10/8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; Slack #arquitetura, 2023-07-05 ("nada, só dependência") | **Não é estrutural.** É manutenção dentro da decisão já registrada na ADR-001 (o framework continua o mesmo). Nenhum upgrade mudou a forma do sistema nem o contrato da API. |
| Atualizações de versão do Postgres e do Redis | `ea99585`, `3962b4f`, `c83bd4a` | **Não é estrutural.** É manutenção das tecnologias escolhidas nas ADR-002 e ADR-005, sem alternativa avaliada nem mudança de forma. |
| Ajuste de `timeout`, `tries` e `backoff` dos jobs e do worker | `83763e2`; Slack #arquitetura, 2024-03-12 | **Não é estrutural.** É calibração operacional da fila da ADR-005, para resolver um incidente, e não muda a arquitetura. Aparece como consequência na ADR-005 e no HLD. |
| Hotfix dos lembretes 3h adiantados (fuso horário) | `81c9949`; Slack #geral, 2022-11-08 | **Não é estrutural.** É correção de bug introduzido na reescrita da unificação. Não houve escolha entre alternativas. Aparece como consequência na ADR-014. |
| Extração da disponibilidade para um serviço (`app/Agenda/Disponibilidade.php`) | `e3b2252`, `a09664a`, `8cd4f7d` | **Não é estrutural.** É refatoração interna do monólito (nível de design de código), reversível e sem efeito em containers, dados ou integrações. Não é o "microsserviço da agenda" previsto em 2019: continua sendo uma classe dentro da aplicação. |
| Planos do `docs/ARQUITETURA.md`: microsserviço da agenda em 2020 e app em React Native com API GraphQL | `fd9a487`, `dd800dc` (`docs/ARQUITETURA.md`, "Próximos passos") | **Não é evidente nem estável.** Eram intenções, que nunca foram discutidas como decisão nas fontes nem implementadas. A API real é REST (ADR-008). A divergência entre o plano e o que aconteceu está registrada na ADR-008 e na ADR-001. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3`; `9ca4b39` (remove o mailhog) | **Não há decisão nova.** É limpeza de código sem uso: o e-mail tinha deixado de ser o canal configurado em 2020 (ADR-007), e a cadeia de 2023 (ADR-015) não o inclui. Não houve alternativa nem discussão. |
| Sentry para captura de erros | `2bc64ae`, `4e03756`; postmortem de 2022-04-12 | **Não é estrutural nem evidente como decisão.** É uma ferramenta de operação ligada por um hook no tratamento de exceções, e trocá-la não muda a forma do sistema. A única fonte é um commit de uma palavra ("sentry"), sem motivo nem alternativas. Aparece no HLD (observabilidade) e no C4. |
| Evento `AgendamentoStatusAlterado` com listeners (log e lista de espera) | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não é estrutural.** É um padrão de design interno, com listeners síncronos no mesmo processo, sem fila nem integração externa. Não há rastro de discussão, e ele é localizado e reversível. Aparece no C3 e no HLD. |
| Versionar o `composer.lock` | `40d1dc9`; Slack #arquitetura, 2023-07-05 | **Não é estrutural.** É prática de gestão de dependências, sem efeito na arquitetura. |
| Regras de deploy (sem deploy na sexta, congelamento de fim de ano, deploy fora do horário comercial) | Slack #arquitetura, 2020-02-14, 2020-11-27 e 2022-12-15; Slack #geral, 2024-12-13; ações do postmortem de 2022-04-12 | **Não é estrutural.** São regras de processo do time, não decisões sobre a forma do sistema. |
| Scheduler em contêiner próprio, rota `/health` e `TrustProxies` | `d93c79b`, `3f8c39d`, `69b2887` | **Não há decisão autônoma.** São passos de implementação da migração para a AWS, registrados como evidência na ADR-010. Uma ADR para cada um repetiria a mesma decisão. |

## Artefatos de apoio

- [mapeamento-de-fontes.md](mapeamento-de-fontes.md): mapa de trabalho usado na investigação, que liga cada decisão aos seus commits e rastros e registra as conferências feitas.
