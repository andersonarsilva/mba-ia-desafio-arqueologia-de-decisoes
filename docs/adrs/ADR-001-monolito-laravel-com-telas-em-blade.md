# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relações:**
  - relates to [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app-do-paciente.md): a API do app foi construída dentro deste mesmo monólito

## Contexto e problema

Em abril de 2019, a Horalis precisava colocar no ar, em três meses, um MVP de agendamento para três clínicas parceiras (agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e relatório do mês). O prazo era inegociável porque a mensalidade das parceiras começava em julho. O time técnico era de duas pessoas, Rafael e Juliana.

A pergunta era com que stack e em que forma construir o sistema: uma aplicação única com telas no servidor ou um back-end separado de um front-end.

## Fatores de decisão

- Prazo de três meses para produção (ata do kickoff, item 1).
- Domínio do time: Rafael e Juliana já tinham entregado projetos em PHP e Laravel.
- Não haveria espaço para manter dois projetos (API + front).
- As telas do MVP eram formulários e listagens, sem interface muito dinâmica.

## Opções consideradas

1. **Monólito PHP/Laravel com telas em Blade**, sem front-end separado.
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1. Ficou decidido um monólito em PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end separado. A ata registra os três motivos acima. O commit `92b00f0`, do dia anterior à reunião, já removia o scaffolding de front-end do skeleton (Vue, Sass, `webpack.mix.js`) com a mensagem "vamos de blade puro".

A opção 2 foi descartada porque ninguém do time tinha experiência real com essa combinação e o prazo do MVP não comportava a curva de aprendizado. Rafael comentou que valeria rever no futuro se houvesse app ou front mais rico.

## Consequências

### Positivas

- O MVP entrou em produção para as três parceiras em 2019-07-01 (Slack #arquitetura), dentro do prazo.
- Um projeto só, sem build de JavaScript: cada tela é uma view Blade e o visual vem de `public/css/painel.css` (`docs/ARQUITETURA.md`).
- Quando o app do paciente surgiu, em 2021, a API foi construída no mesmo monólito, em `routes/api.php` (ver ADR-008). Assim não foi preciso criar outro serviço.
- No HEAD, o framework continua o mesmo, atualizado para Laravel 10 e PHP 8.2 (`40d1dc9`, `composer.json`).

### Negativas

- O sistema depende de manter o Laravel atualizado. O histórico tem quatro upgrades de versão maior (`5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`), cada um seguido de commits de ajuste (`607f9c8`, `110855e`, `d83fcc2`, `9e96e89`).
- Todos os módulos (painel, API, lembretes, relatórios) são implantados juntos.
- O "Próximos passos" do `docs/ARQUITETURA.md` previa separar a agenda num microsserviço em 2020. Isso nunca aconteceu, e as fontes não dizem por quê. Em 2025 a disponibilidade foi extraída para uma classe de serviço dentro do monólito (`e3b2252`), não para um microsserviço.

## Evidências

- Commits: `c5c258b` (projeto inicial em Laravel 5.8), `92b00f0` (remove o front-end do skeleton), `40d1dc9` (Laravel 10 e PHP 8.2).
- Arquivos: `composer.json`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, "Stack e forma de construir o sistema"); `contexto/slack/arquitetura.md` (2019-07-01, MVP no ar).
