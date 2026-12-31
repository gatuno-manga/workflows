# gatuno-manga/workflows

Workflows reutilizáveis compartilhados pelos repositórios do sistema Gatuno.

| Workflow | Uso |
| --- | --- |
| `node-ci.yml` | lint, testes e build de projetos Node/Angular |
| `go-ci.yml` | build e testes de projetos Go |
| `flutter-ci.yml` | analyze e testes de projetos Flutter |
| `registry.yml` | build da imagem Docker no GitHub (`ghcr.io`) e sincronização para o registry interno |
| `cache-cleanup.yml` | limpeza automática de caches do GitHub Actions (PRs fechados e teto por idade/tamanho) |

## Pré-requisitos

### Permissões no caller

Como `registry.yml` faz build e push para o **GitHub Container Registry (`ghcr.io`)** antes de sincronizar para o registry interno, o job chamador deve conceder `packages: write`:

```yaml
  build-and-publish:
    permissions:
      contents: read
      packages: write
    uses: gatuno-manga/workflows/.github/workflows/registry.yml@main
```

### Secrets

`registry.yml` lê as credenciais do registry interno via `secrets`, **não** via `vars`:

| Secret | Obrigatório | Padrão |
| --- | --- | --- |
| `REGISTRY_HOST` | sim | — |
| `REGISTRY_PORT` | não | `5000` (HTTP) ou `443` (HTTPS estrito sem `--insecure`) |
| `REGISTRY_USERNAME` | não | login é pulado se ausente |
| `REGISTRY_PASSWORD` | não | login é pulado se ausente |

Defina-os como secrets de organização e chame o workflow com `secrets: inherit`.

### Runner

O build pesado roda em `ubuntu-24.04` (GitHub-hosted). O self-hosted runner executa apenas o job leve `sync-to-registry`, que precisa ter `crane` (`google/go-containerregistry`) instalado no `PATH` e runner **≥ 2.327.1** (runtime Node 24).

## Uso

```yaml
jobs:
  ci:
    uses: gatuno-manga/workflows/.github/workflows/go-ci.yml@main
    with:
      go_version: "1.26"

  build-and-publish:
    needs: ci
    permissions:
      contents: read
      packages: write
    uses: gatuno-manga/workflows/.github/workflows/registry.yml@main
    with:
      image_name: gatuno-exemplo
      image_tag: ${{ github.ref == 'refs/heads/main' && 'latest' || 'staging' }}
      dockerfile_path: Dockerfile.prod
    secrets: inherit
```

## Notas operacionais

### Arquitetura híbrida (GHCR + Registry interno)

1. `build-and-push-ghcr` (`ubuntu-24.04`): compila a imagem com Buildx + cache nativo do GitHub Actions (`type=gha`) e publica em `ghcr.io/<org>/<image_name>`.
2. `sync-to-registry` (`self-hosted`): sem checkout nem build local, copia o digest imutável publicado no `ghcr.io` para o registry interno usando `crane copy --insecure` e valida os manifests publicados.

### Cache de build é por branch

Cada branch grava no cache do GitHub Actions com escopo `<imagem>-<branch>` e lê também de `<imagem>-main`, para que branches novas partam do cache da `main` sem sobrescrevê-lo. Builds de tags (`refs/tags/*`) não restauram cache.

### Nunca passe secrets em `build_args`

O comando `docker buildx build` resolvido é impresso no log, e valores de `--build-arg`
ficam gravados nas camadas da imagem. Use apenas `vars` de configuração.

### Timeouts

Os workflows de CI têm `timeout-minutes: 30` fixo. `registry.yml` aceita o input
`timeout_minutes` (padrão `60`).

## Versionamento

Os callers hoje apontam para `@main`, o que significa que um commit aqui atinge todos os
repositórios de uma vez, sem rollback. Recomenda-se migrar para uma tag móvel (`@v1`).

Antes de migrar `registry.yml`, libere a nova ref no runner group `self-hosted-registry`: ele só
aceita `registry.yml@refs/heads/main`, e com outra ref o job `sync-to-registry` não recebe runner.

Todas as actions são fixadas por SHA completo, com a versão em comentário. O Dependabot
(`.github/dependabot.yml`) acompanha as atualizações semanalmente, e o `lint.yml` roda actionlint
e zizmor em cada pull request.
