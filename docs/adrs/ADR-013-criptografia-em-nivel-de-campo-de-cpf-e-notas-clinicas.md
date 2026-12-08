# ADR-013: Criptografia em nível de campo de CPF e notas clínicas, com hash para busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por recomendação de Paula Mendes (DPO, consultoria externa), com Helena Duarte em cópia
- **Relações:** nenhuma de saída (a ADR-014 declara depends on esta ADR)

## Contexto e problema

Depois do incidente de 2022-04-12, o time passou a avaliar a unificação dos dados das clínicas numa base única (ver ADR-014) e consultou a DPO. Em 2022-05-03, ela respondeu que a unificação não é proibida pela LGPD, mas "muda o nível de proteção que hoje vem 'de graça' pela separação" (`contexto/emails/2022-05-03-dpo-criptografia.md`).

O problema era proteger o CPF e as notas clínicas (dado de saúde) quando a separação física entre clínicas deixasse de existir, sem perder a busca de paciente por CPF que a recepção usa o tempo todo.

## Fatores de decisão

- Quem lê a tabela direto, ou uma consulta mal escrita que traga outra clínica, não pode ver CPF e notas em texto claro.
- A busca por CPF precisa continuar funcionando.
- A chave de criptografia e a chave do hash devem ficar fora do banco.
- Ordem: unificar só depois que a criptografia estiver em produção e os dados convertidos.

## Opções consideradas

1. **Apenas a criptografia em repouso do banco gerenciado** (disco do RDS), que já estava ativa.
2. **Criptografia em nível de campo pela aplicação**, com um hash com chave do CPF para a busca.
3. **"Criptografar depois"**, ou fazer a criptografia junto com a unificação.

## Decisão

Opção 2, aceita por Rafael em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". `cpf` e `notas_clinicas` passaram a usar o cast `encrypted` do Laravel. A coluna `cpf_hash` (HMAC-SHA256 com chave própria, `CPF_HASH_KEY`) é usada na busca e na verificação de duplicidade. O comando `pacientes:criptografar` converteu os dados existentes (`contexto/atas/2022-05-20-reuniao-tenancy.md`, seção "Condição para a migração").

- A opção 1 foi descartada pela DPO: protege contra levarem o disco ou o backup, "não protege contra acesso pela aplicação nem contra consultas".
- A opção 3 também foi descartada pela DPO: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'".

**Needs Input:** as fontes não dizem onde ficam, em produção, a chave do Laravel (`APP_KEY`, usada pelo cast `encrypted`) e a `CPF_HASH_KEY`, nem se existe procedimento de rotação. A DPO pediu que a chave ficasse "separada do banco", mas não há registro de como isso foi atendido.

## Consequências

### Positivas

- No banco, o CPF e as notas aparecem como texto cifrado. Só a aplicação, com a chave, consegue ler (`app/Models/Paciente.php`, `app/Models/Agendamento.php`).
- A busca exata por CPF continua funcionando via `cpf_hash` (`app/Criptografia/HashCpf.php`, `app/Http/Controllers/PacienteController.php`).
- Cumpriu a condição que liberou a unificação da ADR-014.

### Negativas

- Não dá para buscar CPF por prefixo ou parte do número, nem ordenar ou filtrar notas clínicas no banco.
- Perder ou trocar a `APP_KEY` torna os campos ilegíveis. Trocar a `CPF_HASH_KEY` invalida todos os `cpf_hash`. O `.env.example` traz uma chave fixa de desenvolvimento porque o seed grava o hash com ela.
- A coluna `cpf` mudou de `varchar(14)` para `text` para caber o valor cifrado (`database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`).
- **Needs Input:** a ata de 2022-05-20 registra como pendente "confirmar que o comando de conversão rodou em todos os schemas sem pendência". As fontes não trazem essa confirmação.

## Evidências

- Commits: `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes).
- Arquivos: `app/Models/Paciente.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail da DPO de 2022-05-03 e resposta do Rafael de 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md`.
