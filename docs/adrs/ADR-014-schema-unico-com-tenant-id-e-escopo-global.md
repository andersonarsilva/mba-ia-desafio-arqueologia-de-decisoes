# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-013](ADR-013-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md): a unificação só começaria com a criptografia de campos em produção

## Contexto e problema

Em 2022-04-12, a release 2.14 adicionou a coluna `convenio` em `agendamentos`. O `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas, e as clínicas ainda não migradas ficaram com erro 500 no painel e na API. Houve 112 chamados e cerca de 300 lembretes não enviados (`docs/postmortems/2022-04-12-deploy-travado.md`). A primeira ação do postmortem foi "Avaliar o modelo de multi-tenancy".

Na reunião de 2022-05-20, Rafael listou os dois problemas que qualquer opção teria de resolver: (1) o tempo de migration cresce com o número de clínicas (380, com previsão de passar de 600 até o fim de 2023); (2) o deploy tem um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Fatores de decisão

- Tempo de migration independente do número de clínicas.
- Fim do estado misto durante o deploy.
- Isolamento entre clínicas que o time consiga operar com segurança.
- Limite de conexões do RDS.
- Condição da DPO: criptografia de campos antes de unificar (ADR-013).

## Opções consideradas

1. **(a) Manter um schema por clínica, com migrations em paralelo por schema** (protótipo da Juliana: de 5h30 para cerca de 50 minutos com 8 processos).
2. **(b) Um banco por clínica.**
3. **(c) Schema único com Row Level Security (RLS) do Postgres.**
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.**

## Decisão

Opção (d). Todas as tabelas da clínica ganham `tenant_id`. A trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação. Um middleware identifica a clínica do usuário logado, ou do dono do token na API, e guarda o tenant da requisição em `TenantContext`. O `tenants:migrate` deixa de existir, e volta a ser usado o `php artisan migrate` normal. Segundo a ata, a opção foi escolhida porque "a migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto".

- (a) foi descartada porque "só reduz o tempo; não muda a natureza do problema": o estado misto continua, e o paralelismo é limitado pela carga que o banco aguenta.
- (b) foi descartada porque piora a migração (380 bancos) e a gestão de conexões, e o limite do RDS "já é uma preocupação hoje".
- (c) foi descartada porque conflita com o pool de conexões: há risco de uma requisição herdar a variável de sessão da anterior. Além disso, "ninguém do time domina RLS". Rafael registrou que a ideia "pode ser revisitada se o time ganhar experiência".

A migração em produção foi feita numa janela de sábado e concluída em 2022-06-27 (Slack #arquitetura). O schema por clínica foi removido em `827b1b7`.

### Divergência entre as fontes sobre o motivo

- **Ata de 2022-05-20** (`contexto/atas/2022-05-20-reuniao-tenancy.md`): o motivo é o deploy, ou seja, o tempo de migration e o estado misto. A economia de RDS aparece como "efeito colateral bem-vindo" e, em destaque, "**Não foi motivo da escolha**". Rafael "pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **Slack #geral, 2023-10-17** (`contexto/slack/geral.md`): Helena afirma que "a unificação do banco foi pra economizar no RDS", e Thiago confirma que "a conta caiu bastante depois disso".

**Fonte adotada: a ata de 2022-05-20.** Ela foi escrita no dia da decisão por um participante (Marcos Teixeira), registra as alternativas e os critérios, e antecipa e rejeita explicitamente a leitura "economia" por instrução de quem conduziu a decisão. A mensagem de 2023 foi escrita de memória, mais de um ano depois, para montar uma apresentação. A confirmação do Thiago fala da queda de custo, que é um fato compatível com o "efeito colateral" previsto, e não do motivo da escolha. O `contexto/LEIA-ME.md` também alerta que "as pessoas falam de memória".

### Plano e implementação divergem num ponto

A ata previa que "os jobs carregam o `tenant_id` no payload". No commit `827b1b7`, o job `EnviarLembreteAgendamento` perdeu o `tenantId` do construtor e passou a carregar só o `agendamentoId`, obtendo o tenant pela relação do agendamento. As fontes não explicam a mudança (**Needs Input**). O HLD registra o efeito disso no isolamento dentro do worker.

## Consequências

### Positivas

- `php artisan migrate` roda uma vez para todas as clínicas. O entrypoint do ambiente de desenvolvimento roda `migrate` direto (`docker/entrypoint.sh`).
- Menos conexões e menos metadados no banco. O custo de infraestrutura caiu depois da mudança (Slack #geral, 2023-10-17), como efeito colateral.
- Testes automatizados de isolamento entre clínicas (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`), atendendo à recomendação da DPO.

### Negativas

- O isolamento deixou de ser físico e passou a depender da aplicação. Consultas fora do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) podem trazer outra clínica. A mitigação combinada foi testes de isolamento e revisão obrigatória desses usos.
- A API teve de mudar a identificação do tenant do header `X-Clinica` para o dono do token (`9356b12`).
- A reescrita do `lembretes:enfileirar` na unificação introduziu o bug de fuso horário que adiantou os lembretes em 3 horas, corrigido em 2022-11-08 (`81c9949`; Slack #geral).
- **Needs Input:** as fontes não confirmam se o RIPD foi atualizado pela DPO depois da migração, como previsto na ata.

## Evidências

- Commits: `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no `public` com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento), `827b1b7` (remove o schema por clínica), `9356b12` (tenant pelo dono do token), `d7a7363` (remove os comandos de migração já executados).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Console/Commands/UnificarSchemas.php` (existiu até `d7a7363`).
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-06-27); `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
