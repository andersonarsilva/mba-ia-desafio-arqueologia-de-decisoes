# ADR-009: Autenticação da API com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md)

## Contexto e problema

A API do app do paciente (ADR-008) precisava autenticar pacientes, que até então não tinham acesso ao sistema. Era preciso poder derrubar o acesso de um paciente, por exemplo quando ele perde o celular ou quando a clínica o bloqueia (Juliana, Slack #arquitetura, 2021-02-17).

## Fatores de decisão

- Revogação simples e imediata do acesso.
- Evitar "reinventar sessão em cima de JWT" (Rafael).
- Preferência por pacote oficial do Laravel, com uma dependência de terceiro a menos (Beatriz).

## Opções consideradas

1. **JWT com o pacote jwt-auth (de Tymon Designs)**, proposta da Beatriz, que o usava no emprego anterior, com revogação por blacklist no cache ou token curto com refresh.
2. **Laravel Sanctum**: token opaco guardado no banco, em que revogar é apagar a linha.

## Decisão

Opção 2. "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (Rafael). O paciente troca e-mail, senha e clínica por um token em `POST /api/v1/auth/token`, que recebe o nome do dispositivo.

A opção 1 foi descartada porque o JWT stateless "é chato de revogar", e as saídas propostas (blacklist ou refresh) recriariam uma sessão sobre o JWT.

## Consequências

### Positivas

- A revogação é feita apagando o registro em `personal_access_tokens`.
- Um token por dispositivo, nomeado no login (`app/Http/Controllers/Api/V1/AuthController.php`).
- Pacote oficial, atualizado junto com o framework (dependência do Sanctum declarada no `composer.json`).

### Negativas

- Cada requisição autenticada consulta o banco para validar o token.
- No modelo de schema por clínica, a tabela `personal_access_tokens` ficava no schema da clínica. Por isso o app precisava mandar o slug da clínica no login e no header `X-Clinica` (Slack #arquitetura, 2021-02-18). Com a ADR-014, a clínica passou a ser identificada pelo dono do token, e o middleware por cabeçalho foi removido (`9356b12`).
- No HEAD, `config/sanctum.php` está com `'expiration' => null`, então os tokens não expiram sozinhos. Esse risco está descrito no HLD.

## Evidências

- Commits: `4381c6b` (instala o Sanctum), `e75f608` (login do paciente por token), `7e10085` (senha do app na ficha do paciente), `9356b12` (tenant identificado pelo dono do token).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
