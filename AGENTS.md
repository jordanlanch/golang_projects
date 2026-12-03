# AGENTS.md — golang_projects

## Dónde vive ahora, y cómo se trabaja acá

### El remoto canónico es el Gitea del homelab

- **Remote canónico**: `http://100.109.222.14:3005/jordan/golang_projects.git` — la instancia de Gitea self-hosted que corre en el nodo `homelab-dell`. Es **público** y se alcanza **solo por la tailnet** (Tailscale). La UI está en `http://100.109.222.14:3005/jordan/golang_projects`.
- **GitHub es el origen histórico, ya no la fuente de verdad**: `github.com/jordanlanch/golang_projects` es la copia original de la que salió todo. La migración fue una **copia**: en GitHub no se borró, no se archivó y no se deshabilitó nada.
- **La migración fue un espejo** (`git clone --mirror` + `git push --mirror`): la historia, las ramas y los tags son idénticos a los de GitHub. Lo que se escriba desde ahora es historia nueva, encima de esa historia compartida.

### Autenticarse: el token nunca toca esta máquina

El token de acceso de Gitea vive **solo en el nodo** (`~/lab/gitea/migration-token.txt`, permisos `600`) y no se copia a ningún repo, log ni línea de comandos. El patrón que ya usa este proyecto:

`scripts/migrate-to-gitea.sh` y `scripts/migrate-secrets-to-gitea.sh` leen el token **por SSH desde el nodo** en el momento de usarlo. Para `git`, un *credential helper* responde solo para el host de Gitea; para la API, el header `Authorization` va por el `--config` de `curl` (stdin), nunca en el `argv`.

Un agente **nunca necesita el token en la mano**: si necesita la API, que use el mismo patrón (leer el token por SSH del nodo).


### API y CI/CD

- **API REST**: base `http://100.109.222.14:3005/api/v1`. El contrato de esta instancia (Gitea 28.4.0) está en `http://100.109.222.14:3005/swagger.v1.json`: leé ese archivo, no la documentación de otra versión.
- **CI/CD**: **Gitea Actions** (reemplaza a GitHub Actions). Los workflows de `.github/workflows/` **corren tal cual**: Gitea 28.4.0 lee `.gitea/workflows/` **o** `.github/workflows/`, nunca los dos, y este repo es un espejo que no trae `.gitea/`. El runner es el `act_runner` del nodo (`gitea-runner`), con las labels `default`, `ubuntu-latest` y `ubuntu-22.04`.
- **Credenciales del repo**: Gitea → *Settings → Actions → Secrets*. Por API: `PUT http://100.109.222.14:3005/api/v1/repos/jordan/golang_projects/actions/secrets/<CLAVE>` con cuerpo `{"data": "<valor>"}` (el campo es `data`, no `value`). GitHub nunca expone los valores de sus secrets: los de Gitea son nuevos y hay que crearlos a mano.

### Este repo: workflows, credenciales y despliegue

Este repo **no tiene workflows**: no hay CI que ejecutar ni credenciales que mantener. Lo que sí corre es el resto del stack del homelab.

**Credenciales**: ninguna (los workflows no referencian ninguna).

### El nodo del homelab (acceso por SSH)

- **Nodo**: `homelab-dell`, alcanzable con el alias `homelab`: `ssh homelab "<comando>"`. Es **accesible solo por la tailnet** (Tailscale): desde internet no se entra.
- **Qué corre ahí**: los stacks del homelab (n8n, OmniRoute, Twenty, Memos, Vikunja, Gitea, Docmost, Paperless-ngx, Uptime Kuma, ntfy, Actual Budget y los agentes) y **esta misma instancia de Gitea**.
- **Salud del nodo**: `~/lab/backup/backup-homelab.sh` (backup diario, 03:17) y `~/lab/watchdog/homelab-watchdog.sh` (cada 5 minutos) lo vigilan y avisan al topic `homelab` de ntfy cuando algo se degrada.
- **Datos de Gitea**: `~/lab/gitea/` en el nodo.
- Este nodo es **la infraestructura self-hosted** que corre la CI de este repo (el runner vive acá) y donde vive la instancia de Gitea: es el origen y el destino de todo el trabajo con este repo.
