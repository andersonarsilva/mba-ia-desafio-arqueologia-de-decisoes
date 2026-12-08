# ADR-003: Isolamento dos dados por um schema do Postgres por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO), por orientação do advogado da empresa
- **Relações:**
  - superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema ia guardar dados de saúde de pacientes de várias clínicas, que a LGPD trata como dados sensíveis. O advogado da empresa, Dr. Otávio, recomendou que os dados de cada clínica ficassem isolados uns dos outros "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica a outra (ata do kickoff, item 3).

O problema era como separar os dados das clínicas no banco.

## Fatores de decisão

- Exigência legal e de risco: dado de saúde é sensível pela LGPD.
- Resistência a erro de programação: uma consulta esquecida não pode enxergar outra clínica.
- Custo operacional: viria a ser preciso migrar todos os schemas e criar schema para clínica nova. Rafael levantou isso na reunião.

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) com as mesmas tabelas, e a aplicação apontando para o schema certo em cada requisição.
2. **Banco único com coluna `clinica_id`** em cada tabela, filtrando nas consultas.

## Decisão

Opção 1. Cada clínica ganha seu próprio schema. O middleware `DefinirSchemaTenant` troca o `search_path` da conexão para `clinica_<slug>, public` conforme o usuário logado. As migrations da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`. O schema `public` guarda só `tenants` e `users` (`docs/ARQUITETURA.md`, seção "Banco de dados e clínicas").

A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica".

As fontes concordam sobre o motivo. A ata do kickoff e o `docs/ARQUITETURA.md` (escrito pelo CTO em 2019) atribuem o isolamento por schema à LGPD e à orientação do advogado.

## Consequências

### Positivas

- Isolamento físico entre clínicas: uma consulta sem filtro não alcança outra clínica. A DPO chamou isso, em 2022, de proteção que vinha "de graça" pela separação (`contexto/emails/2022-05-03-dpo-criptografia.md`).
- Comandos dedicados para operar o modelo: `tenants:migrate` (`797ec44`) e `tenants:criar` (`47031f4`).

### Negativas

- O tempo de migration cresce com o número de clínicas. Com 380 schemas, o `tenants:migrate` levou cerca de 5h30 no deploy de 2022-04-12 e deixou clínicas com erro 500 durante a execução (`docs/postmortems/2022-04-12-deploy-travado.md`).
- O deploy passa por um estado misto, com parte das clínicas no schema novo e parte no antigo.
- Exige disciplina: uma migration de clínica criada na pasta errada vai só para o `public` e quebra a tela (`docs/ARQUITETURA.md`).
- Complicou decisões posteriores, por exemplo em qual schema ficariam a tabela de jobs (Slack #arquitetura, 2020-02-12) e a `personal_access_tokens` do Sanctum (Slack #arquitetura, 2021-02-18).
- Os incidentes de 2022 levaram à substituição pela ADR-014. O schema por clínica foi removido no commit `827b1b7`.

## Evidências

- Commits: `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica e `search_path` no middleware), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`), `827b1b7` (remoção, já sob a ADR-014).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php` e `app/Console/Commands/TenantsMigrate.php` (existiram até `827b1b7`), `app/Tenancy/GerenciadorSchemas.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 3); `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md` (2019-05-14).
