# ADR-012: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca
- **Relações:**
  - depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md): reaproveita o Redis introduzido para a fila
  - relates to [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md): decidida no mesmo movimento, pelo mesmo motivo

## Contexto e problema

Desde 2019, a sessão do painel era a padrão do Laravel, em arquivo (`storage/framework/sessions`) (`docs/ARQUITETURA.md`, seção "Autenticação"). Quando a segunda instância entrou no balanceador, em 2021-08-09, usuários começaram a ser deslogados "do nada": a requisição trocava de instância e perdia a sessão (Thiago e Juliana, Slack #arquitetura, 2021-08-10).

O problema era manter a sessão do painel com várias instâncias da aplicação.

## Opções consideradas

1. **Sessão em arquivo** com uma instância só, como foi feito provisoriamente.
2. **Sessão no Redis** já existente (ElastiCache).

**Needs Input:** as fontes não registram outras alternativas, como sessão no banco (driver `database`), sessão em cookie ou afinidade de sessão no balanceador.

## Decisão

Opção 2. Rafael: "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe". O commit também passou o cache para o Redis (`config/cache.php`).

## Consequências

### Positivas

- Sessão compartilhada entre as instâncias. A volta das duas instâncias foi confirmada em 2021-08-18.
- Nenhuma infraestrutura nova: reaproveita o Redis da fila (ADR-005).
- No HEAD, o `.env.example` traz `SESSION_DRIVER=redis` e `CACHE_DRIVER=redis`. O lock anti-duplicação dos lembretes (`Cache::add`) também vive nesse Redis.

### Negativas

- Fila, cache, locks e sessões passam a depender da mesma instância de Redis. Uma indisponibilidade dela afeta o login do painel e os lembretes ao mesmo tempo.
- As sessões são perdidas se o Redis for reiniciado sem persistência.

## Evidências

- Commits: `4e96d46` (sessões no Redis).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18); `docs/ARQUITETURA.md` (seção "Autenticação", estado anterior).
