# ADR-011: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-010](ADR-010-migracao-da-vps-para-servicos-gerenciados-da-aws.md): o bucket e a role ficam na conta AWS de produção
  - relates to [ADR-012](ADR-012-sessoes-no-redis.md): decidida no mesmo movimento, pelo mesmo motivo

## Contexto e problema

Desde 2019, os exames e documentos ficavam no disco local do servidor, numa pasta `anexos` dentro de `storage/app`, e o download passava pelo Laravel (`docs/ARQUITETURA.md`, seção "Anexos"). Em 2021-08-09, Thiago subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o upload caía numa instância e o download na outra, e dava 404 (Slack #arquitetura, 2021-08-10). A segunda instância foi retirada até o problema ser resolvido.

O problema era guardar os anexos de forma acessível a todas as instâncias, sem expor arquivos com dado de saúde.

## Fatores de decisão

- Funcionar com várias instâncias da aplicação.
- O arquivo nunca pode ficar público.
- Acesso mínimo: a aplicação só precisa gravar e ler.

## Opções consideradas

1. **Manter o disco local** e operar com uma instância só, como foi feito provisoriamente.
2. **Object storage (S3)**, com download por URL pré-assinada de curta validade.

**Needs Input:** as fontes não registram outras alternativas, como disco compartilhado (EFS/NFS) ou afinidade de sessão no balanceador. A discussão foi direto para o S3.

## Decisão

Opção 2. Rafael: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put/get. Um comando copiou os arquivos existentes, cerca de 41 mil, e atualizou os caminhos no banco (`anexos:migrar-para-s3`). Os arquivos locais foram apagados depois da conferência das contagens (Slack #arquitetura, 2021-08-12 a 2021-08-19).

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18, e o upload e o download foram testados alternando instância.
- O arquivo não é servido pela aplicação: no HEAD, `GET /anexos/{id}` confere o login e o tenant e redireciona para uma URL temporária de 10 minutos (`app/Anexos/ArmazenamentoAnexos.php`, `VALIDADE_MINUTOS = 10`).
- Os caminhos no bucket são separados por tenant e agendamento (prefixo "tenants", id da clínica, "agendamentos", id do agendamento).

### Negativas

- Dependência de serviço externo para upload e download, e mais uma credencial para gerir.
- Quem tem a URL consegue baixar o arquivo enquanto ela vale.
- O ambiente de desenvolvimento precisa de um S3 local. Ele começou com MinIO (`72295a3`) e hoje usa a imagem s3mock da Adobe (`23ac85a`), com um `endpoint_publico` separado para gerar URLs acessíveis do navegador.
- Bugs de metadados no upload: Content-Type incorreto (`6ac7756`).

## Evidências

- Commits: `72295a3` (disco S3 e serviço S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar anexos locais para o S3), `6ac7756` (content-type dos anexos), `e1f518b` (testes com storage fake), `d7a7363` (remove o comando de migração já executado).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (existiu até `d7a7363`).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19); `docs/ARQUITETURA.md` (estado anterior).
