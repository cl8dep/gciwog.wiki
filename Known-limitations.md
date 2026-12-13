# Known limitations

gciwog is young. Keywords that are not supported are rejected with an error; nothing is silently skipped.

Legend: ✅ supported · ⚠️ partial · ❌ not supported

## Pipeline structure

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `stages` | ✅ | ✅ | |
| `variables` (top-level) | ✅ | ✅ | |
| `variables:expand: false`, `options:` | ✅ | ⚠️ | Accepted; variables always expand and `options` is not enforced |
| `workflow:rules`, `name`, `auto_cancel` | ✅ | ✅ | |
| `default:` (image, services, cache, scripts, artifacts, tags, timeout, interruptible) | ✅ | ✅ | |
| `default:retry` | ✅ | ❌ | Planeado (ver [#29](https://github.com/cl8dep/gciwog/issues/29)) |
| `default:id_tokens` | ✅ | ❌ | No planeado. Depende de `secrets:` y un identity provider (ver [discusión #28](https://github.com/cl8dep/gciwog/discussions/28)) |

## Job keywords

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `script`, `before_script`, `after_script` | ✅ | ✅ | |
| `stage`, `image`, `services`, `tags` | ✅ | ✅ | |
| `when: on_success / on_failure / always / manual / never` | ✅ | ✅ | |
| `when: delayed` + `start_in` | ✅ | ❌ | Planeado (ver [#30](https://github.com/cl8dep/gciwog/issues/30)) |
| `allow_failure`, `timeout`, `retry`, `retry:when` | ✅ | ✅ | |
| `variables` (job-level), `inherit` | ✅ | ✅ | |
| `needs`, `needs:artifacts` | ✅ | ✅ | |
| `needs:pipeline:job` | ✅ | ❌ | Planeado (ver [#31](https://github.com/cl8dep/gciwog/issues/31)) |
| `needs:project` | ✅ | ❌ | No planeado. Requiere APIs de forge externas sin interfaz uniforme entre GitHub, Forgejo y Bitbucket |
| `dependencies`, `interruptible` | ✅ | ✅ | |
| `resource_group` | ✅ | ❌ | Planeado (ver [#32](https://github.com/cl8dep/gciwog/issues/32)) |
| `coverage` | ✅ | ❌ | Planeado (ver [#33](https://github.com/cl8dep/gciwog/issues/33)) |
| `pages` | ✅ | ❌ | No planeado. Requiere hosting de sitios estáticos integrado |
| `secrets:`, `id_tokens:` | ✅ | ❌ | No planeado a corto plazo (ver [discusión #28](https://github.com/cl8dep/gciwog/discussions/28)). Sin `secrets:` no podrás usar Vault, GCP o AWS desde el pipeline |
| `manual_confirmation` | ✅ | ❌ | Planeado (ver [#34](https://github.com/cl8dep/gciwog/issues/34)) |
| `run` (Step Runner) | ✅ | ❌ | No planeado. Requiere el Step Runner binary separado de GitLab |
| `hooks:pre_get_sources_script` | ✅ | ❌ | No planeado |
| `identity`, `dast_configuration` | ✅ | ❌ | No planeado. Integraciones específicas de GitLab SaaS |

## Rules

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `rules:if`, `changes`, `exists`, `when`, `allow_failure`, `variables`, `interruptible` | ✅ | ✅ | |
| `rules:needs` | ✅ | ❌ | No planeado |
| `only` / `except` | ✅ | ✅ | |

## Includes

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `include:local`, `remote`, `project`, `template`, `inputs` | ✅ | ✅ | |
| `include:component` | ✅ | ❌ | No planeado. Requiere el catálogo de componentes CI/CD de GitLab |

## Artifacts

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `artifacts:paths`, `exclude`, `name`, `untracked`, `when`, `expire_in` | ✅ | ✅ | |
| `artifacts:expose_as` | ✅ | ❌ | No planeado. Requiere integración con la UI de MR de cada forge |
| `artifacts:reports:junit` | ✅ | ⚠️ | Almacenado como artifact; sin render en la UI. Planeado (ver [#35](https://github.com/cl8dep/gciwog/issues/35)) |
| `artifacts:reports:coverage_report` | ✅ | ⚠️ | Almacenado; sin render. Planeado (ver [#39](https://github.com/cl8dep/gciwog/issues/39)) |
| `artifacts:reports:sast`, `secret_detection`, `dependency_scanning` y otros | ✅ | ⚠️ | Almacenados; sin render. Planeado (ver [#37](https://github.com/cl8dep/gciwog/issues/37)) |
| `artifacts:reports:dotenv`, `terraform`, `cyclonedx` | ✅ | ⚠️ | Almacenados; sin render. No planeado a corto plazo |
| `artifacts:access` | ✅ | ❌ | No planeado. Requiere branches protegidas y roles por proyecto |

## Cache

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `cache:key`, `key:files`, `paths`, `policy`, `when`, `fallback_keys` | ✅ | ✅ | |

## Environments

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `environment:name`, `url`, `action` | ✅ | ⚠️ | Solo inyecta las variables `CI_ENVIRONMENT_*`; los deployments no se registran ni se muestran en la UI |
| `environment:on_stop`, `auto_stop_in`, `deployment_tier`, `kubernetes` | ✅ | ❌ | No planeado |

## Release

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `release:tag_name`, `name`, `ref`, `tag_message` | ✅ | ✅ | |
| `release:description` (archivo en el repo) | ✅ | ✅ | |
| `release:description` (archivo escrito por el job) | ✅ | ⚠️ | El archivo debe existir en el repo al SHA del pipeline; los archivos generados durante el job no son visibles |
| `release:assets:links` | ✅ | ⚠️ | Se añaden a las release notes como texto; no como GitHub release assets |
| `release:milestones`, `released_at` | ✅ | ❌ | No planeado |

## Parallel

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `parallel` (count), `parallel:matrix` | ✅ | ✅ | |

## Triggers y eventos

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Push a rama / tag | ✅ | ✅ | |
| Pull request / merge request | ✅ | ✅ | |
| `trigger:project`, `include`, `strategy`, `forward` (child pipelines) | ✅ | ✅ | |
| Scheduled pipelines | ✅ | ❌ | Planeado (ver [#25](https://github.com/cl8dep/gciwog/issues/25)) |
| API trigger | ✅ | ❌ | No planeado aún. Sin esto no podrás disparar pipelines desde scripts externos o webhooks de terceros |
| Manual pipeline desde UI | ✅ | ❌ | No planeado aún |
| Fork PR | ✅ | ❌ | Planeado (ver [#24](https://github.com/cl8dep/gciwog/issues/24)). Requiere política de aprobación para no ejecutar código no confiado en runners privilegiados |
| Merge result pipeline | ✅ | ❌ | No planeado aún |
| Merge train | ✅ | ❌ | No planeado. Complejidad arquitectural muy alta; requiere coordinación secuencial entre pipelines |

## Variables y secrets

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Variables predefinidas `CI_*` | ✅ | ✅ | |
| Variables de proyecto y grupo | ✅ | ❌ | Planeado (ver [#22](https://github.com/cl8dep/gciwog/issues/22)). Sin esto los secrets deben ir en `config.toml` del runner |
| Variables de instancia | ✅ | ❌ | No planeado |
| Variables masked | ✅ | ❌ | Planeado como parte de [#22](https://github.com/cl8dep/gciwog/issues/22) |
| Variables protected | ✅ | ❌ | Planeado como parte de [#38](https://github.com/cl8dep/gciwog/issues/38) (branches protegidas) |
| `secrets:` (Vault, GCP, AWS) | ✅ | ❌ | No planeado a corto plazo (ver [discusión #28](https://github.com/cl8dep/gciwog/discussions/28)) |
| `id_tokens` (OIDC JWT) | ✅ | ❌ | No planeado a corto plazo (ver [discusión #28](https://github.com/cl8dep/gciwog/discussions/28)) |

## Runners

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Tag matching | ✅ | ✅ | |
| Runners de instancia | ✅ | ✅ | Todos los runners funcionan como de instancia |
| Runners de grupo / proyecto | ✅ | ❌ | No planeado. Sin distinción de scope; todos los runners pueden tomar jobs de cualquier repo |
| Pausa de runner y límite de jobs por runner desde la UI | ✅ | ❌ | Planeado (ver [#41](https://github.com/cl8dep/gciwog/issues/41)). Por ahora usa `concurrent` y `limit` en `config.toml` del runner |
| Política de aprobación para fork PR | ✅ | ❌ | Planeado (ver [#24](https://github.com/cl8dep/gciwog/issues/24)) |

## Forges

| Forge | GitLab CI | gciwog | Notes |
|---|---|---|---|
| GitHub | ✅ | ✅ | |
| Forgejo / Gogs | — | ✅ | |
| Bitbucket Cloud | — | ✅ | |
| GitLab (como forge) | ✅ | ❌ | No planeado. gciwog usa la sintaxis de GitLab CI pero GitLab no puede ser el forge |

## Servidor y plataforma

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Paginación de pipelines, jobs y logs | ✅ | ✅ | |
| Virtual scroll para logs grandes | ✅ | ✅ | Fetch en ventanas de 2 MB; solo los nodos visibles en el DOM |
| Retención de logs | ✅ | ✅ | |
| Log streaming en tiempo real (WebSocket) | ✅ | ❌ | Planeado (ver [#40](https://github.com/cl8dep/gciwog/issues/40)). Por ahora la UI hace polling cada 2 s |
| Render de reportes (JUnit, cobertura, seguridad) | ✅ | ❌ | Planeado (ver [#35](https://github.com/cl8dep/gciwog/issues/35), [#37](https://github.com/cl8dep/gciwog/issues/37), [#39](https://github.com/cl8dep/gciwog/issues/39)) |
| UI de ambientes y deployments | ✅ | ❌ | No planeado |
| Registry de contenedores / paquetes | ✅ | ❌ | No planeado. Los jobs que suben imágenes necesitan un registry propio |
| Branches protegidas | ✅ | ❌ | Planeado (ver [#38](https://github.com/cl8dep/gciwog/issues/38)) |
| Scaling horizontal (múltiples réplicas) | ✅ | ❌ | Planeado (ver [#36](https://github.com/cl8dep/gciwog/issues/36)). Requiere migrar de SQLite a una base de datos multi-writer |

## Acceso y administración

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Sesiones de 8 horas; permisos del forge en caché | ✅ | ⚠️ | Un permiso revocado en el forge sigue vigente en gciwog hasta que expire la sesión |
| Admins configurados en el archivo de settings | ✅ | ⚠️ | No hay UI para gestionarlos |
| Local mode (sin sign in) | — | ⚠️ | Solo acepta requests desde la misma máquina; no funciona desde la imagen Docker |
