# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:** nenhuma de saída (a ADR-003 declara depends on esta ADR)

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e usuários. A ata do kickoff registra o banco só como item de stack, sem discussão: "Banco: Postgres (o Rafael já deixou configurado)". O commit inicial `c5c258b`, de 2019-04-01, já trazia `DB_CONNECTION=pgsql` no `.env.example` e um serviço `postgres:11` no `docker-compose.yml`. A escolha foi feita pelo CTO antes da reunião e só registrada nela.

## Opções consideradas

- **PostgreSQL**: a opção adotada.
- **Needs Input:** as fontes não registram nenhuma alternativa avaliada (MySQL ou outro banco). Falta saber se houve comparação e com quais opções.

## Decisão

Usar PostgreSQL como banco único da aplicação.

**Needs Input:** as fontes não dizem por que o Postgres foi escolhido. A ata diz apenas que ele "já" estava configurado, e nenhum rastro traz o motivo. Falta saber se a escolha veio de preferência do CTO, de um requisito técnico (por exemplo, o suporte a schemas, que a ADR-003 usaria na mesma reunião) ou do provedor da VPS. Não há fonte que permita afirmar qualquer um desses motivos.

## Consequências

### Positivas

- O isolamento por schema decidido na mesma reunião (ADR-003) usa `search_path`, um recurso do Postgres (commit `7a4da6a`).
- O banco atravessou as duas fases da tenancy sem troca de tecnologia: um schema por clínica até 2022 e schema único com `tenant_id` depois (ADR-014).
- Em produção, o banco passou a rodar no RDS da AWS (postmortem de 2022-04-12, seção "Contexto da infraestrutura").
- No HEAD, a busca de pacientes por nome usa `ilike` (`app/Http/Controllers/PacienteController.php`), operador próprio do Postgres. Quando o teste com Meilisearch foi revertido em 2023, essa busca no banco foi considerada suficiente (Slack #geral, 2023-06-06).

### Negativas

- O código depende de recursos específicos do Postgres (`ilike` na busca, `ALTER COLUMN ... TYPE text` na migration `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`), o que torna uma troca de banco mais cara.
- O banco teve atualizações de versão maior que exigem janela de manutenção: 11 → 13 (`ea99585`), 15 (`3962b4f`) e 16 (`c83bd4a`); ver também o aviso de indisponibilidade do RDS em 2024-02-07 (Slack #arquitetura).

## Evidências

- Commits: `c5c258b` (projeto inicial, `DB_CONNECTION=pgsql` e `postgres:11` no compose), `7a4da6a` (`search_path` por clínica), `c83bd4a` (Postgres 16).
- Arquivos: `.env.example`, `docker-compose.yml`, `config/database.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, "Outros pontos de stack"); `docs/postmortems/2022-04-12-deploy-travado.md` (RDS).
