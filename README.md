# gatuno-manga/workflows

Workflows reutilizáveis compartilhados pelos repositórios do sistema Gatuno.

| Workflow | Uso |
| --- | --- |
| `node-ci.yml` | lint, testes e build de projetos Node/Angular |
| `go-ci.yml` | build e testes de projetos Go |
| `flutter-ci.yml` | analyze e testes de projetos Flutter |
| `registry.yml` | build da imagem Docker e publicação no registry interno |

## Pré-requisitos

### Secrets

`registry.yml` lê as credenciais do registry interno via `secrets`, **não** via `vars`:

| Secret | Obrigatório | Padrão |
| --- | --- | --- |
| `REGISTRY_HOST` | sim | — |
| `REGISTRY_PORT` | não | `5000` |
| `REGISTRY_USERNAME` | não | login é pulado se ausente |
| `REGISTRY_PASSWORD` | não | login é pulado se ausente |

Defina-os como secrets de organização e chame o workflow com `secrets: inherit`.

### Runner

As actions usadas rodam no runtime **Node 24**, que exige runner **≥ 2.327.1**. Os
self-hosted runners que executam `registry.yml` precisam estar atualizados.

## Uso

```yaml
jobs:
  ci:
    uses: gatuno-manga/workflows/.github/workflows/go-ci.yml@main
    with:
      go_version: "1.26"

  build-and-publish:
    needs: ci
    uses: gatuno-manga/workflows/.github/workflows/registry.yml@main
    with:
      image_name: gatuno-exemplo
      image_tag: ${{ github.ref == 'refs/heads/main' && 'latest' || 'staging' }}
      dockerfile_path: Dockerfile.prod
    secrets: inherit
```

## Notas operacionais

### O builder buildx é persistente — não o destrua

`registry.yml` reaproveita um builder `docker-container` chamado `gatuno-ci-builder` entre
execuções. Isso é intencional: destruí-lo apaga o volume de estado do BuildKit e, junto,
todo o conteúdo dos `RUN --mount=type=cache` dos Dockerfiles (npm, apt, `/go/pkg/mod`,
`/root/.cache/go-build`). Cache mounts [não são exportados][buildkit-2370] pelo
`--cache-to type=registry`, então o builder local é o único lugar onde eles sobrevivem.

O builder é recriado automaticamente se `REGISTRY_HOST`/`REGISTRY_PORT` mudarem. O BuildKit
faz garbage collection do próprio cache por padrão; para limpeza manual no runner:

```sh
docker buildx prune --builder gatuno-ci-builder
```

### Cache de build é por branch

Cada branch grava em `<imagem>:buildcache-<branch>` e lê também de `buildcache-main`, para
que branches novas partam do cache da `main` sem sobrescrevê-lo.

### Nunca passe secrets em `build_args`

O comando `docker buildx build` resolvido é impresso no log, e valores de `--build-arg`
ficam gravados nas camadas da imagem. Use apenas `vars` de configuração.

### Timeouts

Os workflows de CI têm `timeout-minutes: 30` fixo. `registry.yml` aceita o input
`timeout_minutes` (padrão `60`).

## Versionamento

Os callers hoje apontam para `@main`, o que significa que um commit aqui atinge todos os
repositórios de uma vez, sem rollback. Recomenda-se migrar para uma tag móvel (`@v1`).

As actions de terceiros (`subosito/flutter-action`, `browser-actions/setup-chrome`) usam tag
de major, não SHA. O Dependabot (`.github/dependabot.yml`) acompanha as atualizações
semanalmente.

[buildkit-2370]: https://github.com/moby/buildkit/issues/2370
