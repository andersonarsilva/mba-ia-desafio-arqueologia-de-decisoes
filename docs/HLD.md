# HLD: Horalis (estado atual)

- **Escopo:** a Horalis como está no HEAD da `main` (último commit de código: `989d7cc`, 2025-11-18).
- **Como foi conferido:** cada afirmação sobre o sistema foi verificada no código, na configuração e nas migrations do HEAD. O que só os rastros sustentam, como a topologia de produção, está marcado como **(rastro)**, com a fonte.
- **Decisões:** quando uma escolha descrita aqui tem ADR vigente, o link aparece no texto. O índice está em [`docs/adrs/README.md`](adrs/README.md).

> O `docs/ARQUITETURA.md` descreve o sistema de 2019 e está desatualizado: schema por clínica, lembrete síncrono por e-mail, anexos em disco, sessão em arquivo e VPS. Este HLD o substitui como retrato do sistema atual. O arquivo original foi mantido como está, por ser um rastro.

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, o sistema precisa:

- servir o **painel da recepção** (agenda do dia, agendamentos, pacientes, profissionais, lista de espera e anexos) para a equipe de cada clínica;
- servir uma **API versionada** para o app do paciente consultar horários livres, marcar, reagendar, listar e cancelar agendamentos;
- enviar **lembretes automáticos** de consulta com até 24h de antecedência, pelo canal que o paciente lê;
- manter os dados de cada clínica **isolados** das demais e os dados sensíveis (CPF e notas clínicas) **cifrados** no banco, por exigência da LGPD;
- permitir **deploy com migration única**, sem estado misto entre clínicas.

Escala informada nos rastros: 380 clínicas em 2022 e 900 clínicas ativas em 2025-02 **(rastro: Slack #geral, 2025-02-03)**. A maior clínica tinha cerca de 30 mil pacientes em 2023 **(rastro: Slack #geral, 2023-06-06)**.

## 2. Arquitetura geral

Monólito Laravel 10 / PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-em-blade.md)), com três processos a partir da mesma imagem: aplicação web (PHP-FPM atrás do nginx), worker de fila e scheduler. O estado fica em serviços externos à aplicação: PostgreSQL ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)), Redis ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md)) e object storage S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). Por isso a aplicação pode rodar em várias instâncias.

```mermaid
flowchart LR
    rec["Equipe da clínica<br/>(navegador)"] -->|HTTPS| nginx
    app_m["App do paciente<br/>(iOS/Android)"] -->|HTTPS JSON /api/v1| nginx
    nginx["nginx"] -->|FastCGI| app["app<br/>PHP-FPM + Laravel"]
    scheduler["scheduler<br/>schedule:work"] -->|despacha jobs| redis
    worker["worker<br/>queue:work"] -->|consome fila notificacoes| redis
    app --> pg[("PostgreSQL")]
    app --> redis[("Redis<br/>fila, sessão, cache")]
    app -->|put + URL pré-assinada| s3[("S3<br/>anexos")]
    scheduler --> pg
    worker --> pg
    worker -->|HTTPS| wa["WhatsApp Cloud API"]
    worker -->|HTTPS| tw["Twilio SMS"]
    app -.->|exceções| sentry["Sentry"]
    worker -.->|exceções| sentry
    rec -->|GET URL pré-assinada| s3
```

**Ambientes:**

| | Desenvolvimento (conferido no `docker-compose.yml`) | Produção **(rastro)** |
|---|---|---|
| Web | `nginx:1.27.5-alpine` na porta 8080 | balanceador e duas ou mais instâncias da aplicação (postmortem de 2022; Slack #arquitetura, 2021-08-18) |
| Aplicação | `app` (PHP-FPM, `docker/Dockerfile`) | instâncias na AWS ([ADR-010](adrs/ADR-010-migracao-da-vps-para-servicos-gerenciados-da-aws.md)) |
| Worker | `worker`: `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | contêiner de worker (postmortem de 2022) |
| Scheduler | `scheduler`: `schedule:work` | contêiner próprio desde `d93c79b` |
| Banco | `postgres:16.15-alpine` (bancos `horalis` e `horalis_test`) | RDS, uma instância |
| Redis | `redis:7.2.16-alpine` | ElastiCache |
| Object storage | `adobe/s3mock:4.7.0` com o bucket `horalis-anexos` | S3 com bloqueio de acesso público e criptografia (Slack #arquitetura, 2021-08-10) |

O deploy em produção é feito por pipeline, que atualiza o código e roda as migrations **(rastro: postmortem)**. Os arquivos da pipeline não estão no repositório. No desenvolvimento, `docker/entrypoint.sh` espera o Postgres (`docker/aguardar-banco.php`), roda `migrate` e `db:seed` e só então marca o contêiner como saudável.

## 3. Componentes

Componentes do container de aplicação (detalhados no [C3](c4/horalis-c3.puml)):

| Componente | Onde | Responsabilidade | ADR |
|------------|------|------------------|-----|
| Painel web | `routes/web.php`, `app/Http/Controllers/*Controller.php`, `resources/views/` | telas Blade de agenda, agendamento, pacientes, profissionais e lista de espera; login por sessão | [ADR-001](adrs/ADR-001-monolito-laravel-com-telas-em-blade.md) |
| API v1 | `routes/api.php`, `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php` | token, horários livres, agendamentos do paciente | [ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md), [ADR-009](adrs/ADR-009-autenticacao-da-api-com-tokens-opacos-do-sanctum.md) |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/` | identifica a clínica pelo usuário ou pelo dono do token e aplica o escopo global `tenant_id` | [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | horários livres, conflito de horário, bloqueios e feriados; usado pelo painel e pela API | — |
| Proteção de dados | casts `encrypted` em `app/Models/Paciente.php` e `app/Models/Agendamento.php`; `app/Criptografia/HashCpf.php` | criptografia de `cpf` e `notas_clinicas`; HMAC do CPF para a busca | [ADR-013](adrs/ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php` | upload para o S3 e redirecionamento para URL temporária de 10 min | [ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md) |
| Enfileiramento de lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php` | a cada 10 min, por clínica, seleciona os agendamentos das próximas 24h e despacha um job por agendamento | [ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) |
| Envio de lembretes | `app/Jobs/EnviarLembreteAgendamento.php` | monta a mensagem, envia pelo canal e grava `lembrete_enviado_em` | [ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) |
| Canais de lembrete | `app/Lembretes/` | `CanalLembrete`, `FabricaDeCanais`, `CanalComFallback`, `WhatsAppCloud`, `SmsTwilio`, `LogCanal` | [ADR-006](adrs/ADR-006-interface-canal-lembrete-para-desacoplar-o-canal-de-envio.md), [ADR-007](adrs/ADR-007-lembretes-por-sms-via-twilio.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) |
| Eventos de agendamento | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | na mudança de status, registra no log e marca a lista de espera como avisada quando há cancelamento | — |
| Relatórios e manutenção | `app/Console/Commands/RelatorioFaltas.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | taxa de faltas por profissional; conversão de dados legados para o formato cifrado | — |

## 4. Fluxo de requisição

### 4.1 Painel (navegador da recepção)

1. O navegador chama o nginx, que serve `public/` e encaminha `*.php` ao PHP-FPM (`docker/nginx/default.conf`).
2. Middleware global (`TrustProxies` com `'*'`, CORS e tamanho de POST) e grupo `web`: cookies cifrados, sessão no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)) e CSRF.
3. `auth` exige um usuário logado, com login por e-mail e senha em `LoginController`.
4. `tenant` (`IdentificarTenant`) carrega o `Tenant` do `tenant_id` do usuário e o guarda em `TenantContext`. Daí em diante, todo model com `BelongsToTenant` filtra por `tenant_id` e o preenche na criação ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
5. O controller consulta o Postgres via Eloquent, usa `Disponibilidade` para validar horário e bloqueio, e renderiza a view Blade.
6. A mudança de status (`PATCH /agendamentos/{id}/status`) chama `Agendamento::alterarStatus`, que dispara `AgendamentoStatusAlterado`. Os listeners rodam de forma síncrona na própria requisição.

### 4.2 API do app do paciente

1. `POST /api/v1/auth/token` recebe e-mail, senha, slug da clínica e dispositivo. O tenant é definido pelo slug, a senha é conferida e a resposta é um token Sanctum (`Bearer`) ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)).
2. Nas demais rotas: `throttle:api` (60 req/min por usuário ou IP), `auth:sanctum` (token em `personal_access_tokens`) e `tenant`. Aqui a clínica é a do paciente dono do token (`9356b12`).
3. `POST /api/v1/agendamentos` abre uma transação, trava o profissional com `lockForUpdate`, verifica conflito (409) e se o horário está na grade livre (422), cria o agendamento e, se vier `reagendar_de`, cancela o anterior.

### 4.3 Lembretes (assíncrono)

```mermaid
sequenceDiagram
    participant S as scheduler
    participant DB as PostgreSQL
    participant R as Redis
    participant W as worker
    participant WA as WhatsApp Cloud API
    participant TW as Twilio
    S->>S: a cada 10 min, lembretes:enfileirar (withoutOverlapping)
    loop para cada tenant
        S->>DB: agendamentos agendado/confirmado, sem lembrete, entre agora e +24h no fuso da clínica
        S->>R: Cache::add(lembretes:enfileirado:{id}, 1h)
        S->>R: dispatch EnviarLembreteAgendamento(id) na fila notificacoes
    end
    W->>R: consome job (timeout 30s, 3 tentativas, backoff 30/120/300s)
    W->>DB: recarrega agendamento; ignora se cancelado ou já enviado
    alt paciente aceita WhatsApp
        W->>WA: template lembrete_consulta
        WA-->>W: erro
        W->>TW: SMS (fallback)
    else sem aceite
        W->>TW: SMS
    end
    W->>DB: grava lembrete_enviado_em
```

O "agora" é calculado em PHP no fuso de cada clínica (`Tenant::agora()`), correção feita depois do incidente de 2022-11-08 (`81c9949`). Em desenvolvimento, os canais usam o driver `log` (`LogCanal`).

### 4.4 Anexos

Upload: `POST /agendamentos/{id}/anexos` valida o arquivo (até 10 MB; pdf, jpg, png ou txt) e grava em `s3://horalis-anexos/tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}` com o Content-Type. Download: `GET /anexos/{id}` procura o anexo dentro do tenant e responde com redirect para uma URL pré-assinada de 10 minutos. O arquivo não passa pela aplicação.

## 5. Modelo de dados

Um banco PostgreSQL, schema único (`public`). As tabelas de clínica têm `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    tenants ||--o{ agendamentos : ""
    tenants ||--o{ lista_espera : ""
    profissionais ||--o{ disponibilidades : "grade semanal"
    profissionais ||--o{ bloqueios : "férias/folga"
    pacientes ||--o{ agendamentos : ""
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : "duração"
    agendamentos ||--o{ anexos : ""
    pacientes ||--o{ lista_espera : ""
    pacientes ||--o{ personal_access_tokens : "tokenable"

    tenants {
        bigint id
        string nome
        string slug
        string timezone
    }
    users {
        bigint id
        bigint tenant_id
        string email
        string password
        string papel
    }
    pacientes {
        bigint id
        bigint tenant_id
        string nome
        text cpf_cifrado
        string cpf_hash
        string telefone
        string email
        string senha
        bool aceita_whatsapp
    }
    agendamentos {
        bigint id
        bigint tenant_id
        datetime inicio
        datetime fim
        string status
        text notas_clinicas_cifradas
        string link_teleconsulta
        string convenio
        timestamp lembrete_enviado_em
    }
    anexos {
        bigint id
        bigint tenant_id
        bigint agendamento_id
        string caminho
        string nome_original
        string tipo
        int tamanho
    }
    lista_espera {
        bigint id
        bigint tenant_id
        date data_desejada
        timestamp avisado_em
    }
```

- **Status do agendamento:** `agendado`, `confirmado`, `cancelado`, `faltou` e `realizado` (`app/Models/Agendamento.php`). Recebem lembrete os status `agendado` e `confirmado`.
- **Dados cifrados:** `pacientes.cpf` (`text`) e `agendamentos.notas_clinicas`, com o cast `encrypted` (chave `APP_KEY`). `pacientes.cpf_hash` é o HMAC-SHA256 do CPF, com `CPF_HASH_KEY` e índice ([ADR-013](adrs/ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)).
- **Unicidade:** `users.email` é único globalmente. O e-mail do paciente é único por clínica (`tenant_id, email`). O CPF é verificado por `cpf_hash` dentro da clínica.
- **Feriados:** não estão no banco. Ficam em `config/feriados.php` (fixos por `MM-DD` e móveis por data).
- **Tabelas de infraestrutura:** `personal_access_tokens` (Sanctum, com `expires_at` desde o Laravel 10), `failed_jobs` e `password_resets`.

## 6. Interfaces públicas

### 6.1 HTTP: painel (`routes/web.php`)

| Método e rota | Proteção | Função |
|---|---|---|
| `GET /health` | pública | `{"status":"ok"}` para o balanceador |
| `GET/POST /login`, `POST /logout` | guest / auth | sessão da equipe |
| `GET /agenda` | auth + tenant | agenda do dia, filtro por profissional, resumo por status |
| `GET /agendamentos/novo`, `POST /agendamentos` | auth + tenant | criar agendamento |
| `PATCH /agendamentos/{id}/status` | auth + tenant | mudar status (dispara evento) |
| `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` | auth + tenant | upload e download (redirect S3) |
| `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes` | auth + tenant | listagem e busca por nome (`ilike`) e por CPF (hash); ficha; cadastro |
| `GET /profissionais`, `GET /lista-espera` | auth + tenant | consultas |

### 6.2 HTTP: API do app (`routes/api.php`, prefixo `/api/v1`, JSON)

| Método e rota | Proteção | Função |
|---|---|---|
| `POST /api/v1/auth/token` | throttle | `{email, senha, clinica, dispositivo?}` → `{token, tipo: "Bearer", paciente}` (201) ou 422 |
| `GET /api/v1/horarios?profissional_id&servico_id&data` | Sanctum + tenant | horários livres (`H:i`); rejeita data no passado |
| `GET /api/v1/agendamentos` | Sanctum + tenant | agendamentos do paciente, paginados (20) |
| `POST /api/v1/agendamentos` | Sanctum + tenant | marcar ou reagendar (`reagendar_de`); 201, 409 ou 422 |
| `DELETE /api/v1/agendamentos/{id}` | Sanctum + tenant | cancelar (204); 404 para agendamento de outro paciente |

O contrato publicado é a v1. Mudanças incompatíveis exigiriam uma `/api/v2` em paralelo ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)).

### 6.3 Integrações de saída

| Sistema | Protocolo | Uso |
|---|---|---|
| WhatsApp Cloud API (Meta) | HTTPS/JSON, `graph.facebook.com/{versão}/{phone_number_id}/messages`, Bearer, timeout 10s | lembrete por template `lembrete_consulta` ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)) |
| Twilio | HTTPS/form, `api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`, Basic Auth, timeout 10s | SMS de fallback ([ADR-007](adrs/ADR-007-lembretes-por-sms-via-twilio.md)) |
| Amazon S3 | HTTPS (API S3) | anexos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) |
| Sentry | HTTPS (SDK `sentry/sentry-laravel` 4) | exceções |

### 6.4 Comandos Artisan

`lembretes:enfileirar` (agendado a cada 10 min), `relatorios:faltas {clinica} {--mes=}`, `pacientes:criptografar` (conversão legada, idempotente).

## 7. Escalabilidade

- **Aplicação web:** não guarda estado local, porque sessão e cache ficam no Redis e os anexos no S3. Por isso escala horizontalmente atrás do balanceador ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md)). `TrustProxies` aceita qualquer proxy, para funcionar atrás do balanceador.
- **Migrations:** rodam uma vez só, independentemente do número de clínicas ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). Esse era o gargalo que levou ao incidente de 2022.
- **Lembretes:** o enfileiramento é leve (seleciona ids). O envio é paralelizável aumentando o número de workers. A fila `notificacoes` tem prioridade sobre a `default` no worker.
- **Banco:** uma única instância de Postgres atende todas as clínicas. Os índices relevantes são `tenant_id` em todas as tabelas de clínica, `(profissional_id, inicio)` em `agendamentos`, `cpf_hash` e `(tenant_id, data_desejada)` na lista de espera.
- **Limites conhecidos:** o scheduler percorre todas as clínicas em série a cada 10 min, com uma consulta por clínica (900 clínicas em 2025). A tela de novo agendamento carrega todos os pacientes da clínica (`Paciente::orderBy('nome')->get()`), e há clínicas com cerca de 30 mil pacientes. Ver Riscos.

## 8. Segurança

- **Isolamento entre clínicas:** escopo global `TenantScope` em todos os models de clínica e preenchimento automático de `tenant_id`. A validação `exists` dos formulários também filtra por `tenant_id`. Há testes de isolamento em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` (paciente, agenda, busca por CPF, anexo e cancelamento via API) ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis:** CPF e notas clínicas cifrados por campo, e busca por CPF via HMAC ([ADR-013](adrs/ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)). `Paciente` esconde `cpf`, `cpf_hash` e `senha` na serialização.
- **Autenticação:** a equipe entra por sessão (senha com hash bcrypt, regeneração de sessão no login, CSRF). O paciente entra por token opaco Sanctum, um por dispositivo, que pode ser revogado apagando o registro ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-tokens-opacos-do-sanctum.md)). A API tem rate limit de 60 req/min.
- **Anexos:** bucket privado, URL pré-assinada de 10 minutos, caminho com o tenant, validação de tipo e tamanho ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). Em produção, a role da aplicação tem só put e get no bucket **(rastro: Slack #arquitetura, 2021-08-10)**.
- **Segredos:** ficam em variáveis de ambiente (`APP_KEY`, `CPF_HASH_KEY`, `WHATSAPP_TOKEN`, `TWILIO_*` e `AWS_*`). O `.env.example` traz apenas valores de desenvolvimento.
- **Consentimento:** o WhatsApp só é enviado com `aceita_whatsapp` marcado.
- **nginx:** nega arquivos ocultos (`/\.`) e limita o corpo da requisição a 20 MB.

## 9. Observabilidade

- **Erros:** Sentry via `sentry/sentry-laravel` 4 (`config/sentry.php`), com `send_default_pii` desligado por padrão e `traces_sample_rate` 0 no `.env.example`. No incidente de 2022, foi o Sentry que detectou o problema em 2 minutos **(rastro: postmortem)**.
- **Logs:** canal `stderr` (`LOG_CHANNEL=stderr`, desde a ida para o balanceador em `69b2887`), coletado pela plataforma de contêiner. Há registros de negócio: mudança de status (`RegistrarMudancaDeStatus`, com agendamento, tenant, de/para e usuário), falha de canal com fallback (`CanalComFallback`), aviso da lista de espera e lembretes enviados pelo driver `log`.
- **Health check:** `GET /health` responde `{"status":"ok"}` sem consultar o banco nem o Redis. O contêiner `app` de desenvolvimento usa um arquivo-sentinela criado depois de migrate e seed.
- **Fila:** jobs que esgotam as tentativas vão para `failed_jobs` e podem ser reprocessados com `queue:retry`.
- **Métricas:** não há métricas de aplicação nem tracing configurados no repositório.

## 10. Riscos

Riscos que identificamos ao ler o código do HEAD e as fontes. Não são decisões. Ficam registrados aqui para quem for mexer no sistema.

| # | Risco | Evidência | Impacto |
|---|-------|-----------|---------|
| R1 | **O isolamento depende do contexto de tenant.** O `TenantScope` só filtra quando há tenant em `TenantContext`. No worker, no scheduler e nos comandos não há contexto, e as consultas ficam sem filtro. Hoje o `lembretes:enfileirar` filtra `tenant_id` à mão, e o job busca por id. A ata de 2022 previa que os jobs levassem `tenant_id` no payload, mas o job leva só o `agendamentoId` (ADR-014). | `app/Tenancy/TenantScope.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `827b1b7` | Um código novo em job ou comando pode misturar clínicas sem perceber. |
| R2 | **`tenant_id` é anulável** nas tabelas migradas em 2022. Nada no banco impede uma linha sem clínica. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` | Registros órfãos, invisíveis no painel e visíveis em consultas sem escopo. |
| R3 | **Os feriados móveis param em 2020.** `config/feriados.php` tem datas móveis só de 2019 e 2020, então Carnaval, Sexta-feira Santa e Corpus Christi de 2021 em diante não bloqueiam a agenda. | `config/feriados.php`, `9a30a65` | Horários oferecidos no app em feriado. |
| R4 | **Os tokens da API não expiram** (`'expiration' => null`). | `config/sanctum.php` | Um token de celular perdido vale até alguém apagá-lo. |
| R5 | **Os papéis não são aplicados.** `users.papel` (admin, recepção, profissional) só aparece no layout. Não há autorização por papel nas rotas. | `app/Models/User.php`, `resources/views/layouts/painel.blade.php` | Toda a equipe da clínica vê notas clínicas e anexos. |
| R6 | **Corrida na marcação pelo painel.** A API trava o profissional (`lockForUpdate`) dentro da transação, mas o painel só checa o conflito, sem transação nem lock. | `app/Http/Controllers/AgendamentoController.php` vs. `app/Http/Controllers/Api/V1/AgendamentoController.php` | Dois agendamentos no mesmo horário, se painel e app marcarem juntos. |
| R7 | **Redis é ponto único** para fila, sessão, cache e locks de lembrete. | `.env.example`, ADR-005, ADR-012 | Uma falha do Redis derruba o login do painel e os lembretes ao mesmo tempo. |
| R8 | **O lembrete pode duplicar.** A trava é `Cache::add` por 1h, e a cadeia WhatsApp→SMS envia SMS se o WhatsApp lançar erro depois de ter entregado a mensagem. | `app/Console/Commands/EnfileirarLembretes.php`, `app/Lembretes/CanalComFallback.php` | Paciente recebe duas mensagens; custo de SMS. |
| R9 | **A lista de espera não avisa ninguém.** O listener só marca `avisado_em` e escreve no log. | `app/Listeners/AvisarListaEspera.php` | A clínica acredita que o paciente foi avisado. |
| R10 | **DDD padrão 11** para telefone sem DDD, inclusive em clínicas de outras regiões (por exemplo, Campinas, cliente desde 2024). | `app/Lembretes/Telefone.php`; Slack #geral, 2024-04-02 | SMS ou WhatsApp para o número errado. |
| R11 | **Chaves sem rotação documentada.** Perder ou trocar a `APP_KEY` deixa CPF e notas ilegíveis. Trocar a `CPF_HASH_KEY` quebra a busca. | ADR-013 (Needs Input) | Perda de dado sensível ou indisponibilidade da busca. |
| R12 | **O health check não verifica dependências.** | `routes/web.php` | O balanceador mantém uma instância sem banco ou Redis. |
| R13 | **Escala de telas e do scheduler.** A tela de novo agendamento carrega todos os pacientes, e o enfileiramento percorre as clínicas em série. | `app/Http/Controllers/AgendamentoController.php`, `app/Console/Commands/EnfileirarLembretes.php` | Lentidão em clínicas grandes e enfileiramento cada vez mais longo. |
| R14 | **A versão da Graph API está fixa em `v18.0`** por padrão. | `config/lembretes.php` | Quebra do canal principal quando a Meta descontinuar a versão. |
| R15 | **O `LogCanal` grava telefone e mensagem no log**, e `TrustProxies` aceita qualquer proxy. | `app/Lembretes/Canais/LogCanal.php`, `app/Http/Middleware/TrustProxies.php` | Dado pessoal em log, se o driver `log` for usado fora de dev; IP de cliente forjável sem um proxy confiável à frente. |
| R16 | **A documentação de 2019 está desatualizada e não há contrato da API no repositório.** O `docs/ARQUITETURA.md` descreve um sistema que não existe mais, e o contrato da v1 ficava no Postman. | `docs/ARQUITETURA.md`; Slack #arquitetura, 2022-01-19 | Pessoas e agentes de IA tratando como vigente o que já mudou. |
