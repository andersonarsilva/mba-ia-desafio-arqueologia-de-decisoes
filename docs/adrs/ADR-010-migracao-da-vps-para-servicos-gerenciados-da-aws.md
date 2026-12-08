# ADR-010: Migração da VPS para serviços gerenciados da AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input. A migração foi anunciada por Rafael Lima, mas as fontes não dizem quem decidiu.
- **Relações:**
  - relates to [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md): em 2020 o SQS foi descartado por a empresa não estar na AWS ("se um dia a gente for pra lá a gente revê")

## Contexto e problema

De 2019 a 2021, a produção rodou numa única VPS com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor. O deploy era feito por `scripts/deploy.sh` via SSH, e os backups eram responsabilidade do Rafael (`docs/ARQUITETURA.md`, seção "Infraestrutura"; ata do kickoff, item 2). Há sinais de limite operacional: disco da VPS em 85% por dumps antigos (Slack #arquitetura, 2020-05-06) e Postgres "apertado na VPS de tarde" (2020-02-12).

Esta decisão aparece nas fontes só depois de tomada. Em 2021-06-07, Rafael escreveu: "pra registrar aqui: a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". Não há registro da discussão que levou a ela. O `contexto/LEIA-ME.md` avisa que "há decisões que aparecem só depois de tomadas, sem a discussão que levou até elas".

## Opções consideradas

- **Migrar para a AWS com serviços gerenciados** (RDS para o Postgres, ElastiCache para o Redis, aplicação e worker em instâncias atrás de um balanceador): a opção adotada.
- **Needs Input:** as fontes não registram alternativas avaliadas, como continuar na VPS, usar outra nuvem ou outro provedor de VPS.

## Decisão

Produção migrada para a AWS: Postgres no RDS, Redis no ElastiCache, aplicação e worker na AWS, VPS desligada no fim de junho de 2021. No código, a mudança aparece como preparação para rodar atrás de um balanceador, com `TrustProxies` confiando no proxy e logs em `stderr` (`69b2887`, 2021-05-11). Também aparecem a remoção do deploy por SSH, do crontab e da configuração do supervisor da VPS (`cad4e26`), o scheduler em contêiner próprio com `schedule:work` no lugar do cron (`d93c79b`) e a rota `/health` (`3f8c39d`).

**Needs Input:** as fontes não dizem por que a empresa foi para a AWS. Os incômodos de 2020 (disco, carga do Postgres, backup manual) são compatíveis com essa motivação, mas nenhum rastro liga esses fatos à decisão. Tratá-los como motivo seria inferência. Também falta saber a data em que a decisão foi tomada. A data desta ADR é a do registro no Slack. O primeiro commit relacionado é de 2021-05-11.

**Needs Input:** as fontes não dizem por que, já na AWS, a fila continuou no Redis (ElastiCache) em vez de passar para o SQS, como Rafael tinha dito em 2020 que seria revisto.

## Consequências

### Positivas

- Banco e cache gerenciados: o RDS ganhou criptografia de disco (e-mail da DPO, 2022-05-03), e as atualizações passaram a ser agendadas (Slack #arquitetura, 2024-02-07).
- A aplicação pôde rodar em mais de uma instância atrás de um balanceador. Em 2022 eram duas instâncias e um contêiner de worker (postmortem de 2022-04-12, "Contexto da infraestrutura").
- O deploy passou a ser feito por pipeline (postmortem), no lugar do `scripts/deploy.sh` por SSH.

### Negativas

- A segunda instância expôs o estado local da aplicação: anexos em disco e sessões em arquivo. Ela teve de ser retirada até que os anexos fossem para o S3 (ADR-011) e as sessões para o Redis (ADR-012) (Slack #arquitetura, 2021-08-10).
- Surgiu o limite de conexões do RDS como preocupação, citado na reunião de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`).
- **Needs Input:** as fontes não trazem o custo da AWS comparado ao da VPS.

## Evidências

- Commits: `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remove o script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio), `3f8c39d` (rota de health check).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` e `scripts/crontab` (existiram até `cad4e26`), `docker-compose.yml`, `routes/web.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-06-07); `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/LEIA-ME.md`; `docs/ARQUITETURA.md` (seção "Infraestrutura", estado anterior).
