# ADR-008: API REST versionada na URL (`/api/v1`) para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, com Marcos Teixeira
- **Relações:**
  - relates to [ADR-001](ADR-001-monolito-laravel-com-telas-em-blade.md): a API mora no mesmo monólito

## Contexto e problema

Em fevereiro de 2021, Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então tudo era Blade, sem API (Slack #arquitetura, 2021-02-17).

O problema era expor essas operações para um app de loja (iOS/Android), em que não dá para forçar a atualização: "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz).

## Fatores de decisão

- Não quebrar o contrato com versões antigas do app instaladas.
- Facilidade de enxergar a versão no log e de rotear.
- Simplicidade no app, que só precisa trocar a base URL.
- Reaproveitar o monólito existente.

## Opções consideradas

1. **REST com a versão na URL** (`/api/v1/...`), dentro do monólito, em `routes/api.php`.
2. **REST com a versão no header** (sugestão do Marcos, que achou "mais correto").
3. **API GraphQL**, prevista no "Próximos passos" do `docs/ARQUITETURA.md` de 2019 ("App do paciente em React Native, consumindo uma API GraphQL").

## Decisão

Opção 1. Rafael: "vai de URL. simples". A API mora no mesmo monólito, em `routes/api.php`. Uma mudança incompatível vira `/api/v2`, e a v1 continua viva até o pessoal atualizar (Beatriz).

- A opção 2 foi descartada porque, com a versão na URL, fica "mais fácil de enxergar no log e de rotear. e no app é só a base url".
- **Needs Input:** a opção 3 aparece só no plano de 2019 e não foi discutida em 2021. As fontes não dizem por que o GraphQL foi abandonado nem se ele chegou a ser reavaliado. O plano de 2019 e a decisão de 2021 divergem, e não há fonte que explique a mudança. Esta ADR registra o que foi decidido em 2021 com base no Slack, o rastro mais recente e o único que descreve a decisão efetivamente tomada.

## Consequências

### Positivas

- A v1 entrou em produção em 2021-03-24. Em 2023-08-01, Beatriz registrou que o app 3.0 "continua usando /api/v1, não precisou de v2" (Slack #arquitetura).
- Os campos da API evoluíram de forma compatível: paginação (`1cd87ff`), dados do profissional e do serviço (`5da94bb`) e reagendamento via `reagendar_de` no `POST /api/v1/agendamentos` (`09c6423`).
- O código da API fica separado do painel (`app/Http/Controllers/Api/V1/`) e reaproveita os models, a tenancy e o serviço de disponibilidade (`8cd4f7d`).

### Negativas

- O contrato da v1 não está versionado no repositório. Ele ficava num workspace do Postman, cujo link chegou a quebrar (Slack #arquitetura, 2021-02-22 e 2022-01-19).
- Painel e API são implantados juntos, então uma falha no deploy derruba os dois. Isso aconteceu em 2022-04-12, com erro 500 em `GET /api/v1/agendamentos` (postmortem).

## Evidências

- Commits: `e75f608` (login do paciente por token), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1), `09c6423` (reagendamento pelo app).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`, `docs/ARQUITETURA.md` (seção "Próximos passos").
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24 e 2023-08-01).
