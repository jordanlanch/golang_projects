# AGENTS.md — golang_projects

## Dónde vive ahora, y cómo se trabaja acá

### El remoto canónico es el Gitea del homelab

- **Repo oficial**: `http://100.109.222.14:3005/jordan/golang_projects.git` — la instancia de Gitea self-hosted que corre en el nodo `homelab-dell`. Es **público** y se alcanza **solo por la tailnet** (Tailscale). La UI está en `http://100.109.222.14:3005/jordan/golang_projects`. **Todo el trabajo vive acá**: ramas, PRs, issues y pushes.
- **GitHub es el origen histórico y ya no se usa**: `github.com/jordanlanch/golang_projects` es la copia original de la que salió todo. La migración fue una **copia**: en GitHub no se borró, no se archivó y no se deshabilitó nada, pero **no se le pushea más** y puede estar desactualizado.
- **La migración fue un espejo** (`git clone --mirror` + `git push --mirror`): la historia, las ramas y los tags son idénticos a los de GitHub. Lo que se escriba desde ahora es historia nueva, encima de esa historia compartida.

### Credenciales: las escribe el script de provisión, no a mano

- **Las credenciales de CI de este repo NO se escriben a mano ni con una llamada cruda a la API.** Las escribe `scripts/migrate-secrets-to-gitea.sh` (el script de provisión de credenciales del proyecto `homelab`), y solo para los repositorios que tienen fila en su propia tabla (hoy 11 de los 88 del owner `jordan`): para un repo sin fila el script se detiene con `no row in the credential table ... nothing was done`, o sea que **no es el camino para ese repo**. Cuando el repo no tiene fila, la credencial la crea el operador —un token de alcance del repo en la configuración de Actions del repo— o se agrega la fila a la tabla del script en el proyecto `homelab`. Cuando el repo sí tiene fila, el script es el único camino con las garantías que importan: el conjunto de repositorios sale de su propia tabla (nada del entorno puede ampliarlo), el valor nunca se imprime ni pasa por la línea de comandos, llega al cuerpo de la API en un archivo temporal `0600`, una credencial de alcance del operador **no** se coloca en un repositorio público, y cada escritura dice si creó o sobrescribió el secreto.
- **Dónde vive la credencial de la API de Gitea**: es un token de agente que vive **solo en el nodo**, en `~/lab/gitea/agents-token.txt` (`600`), y se pide por SSH **en el momento de usarla**. No se copia a un archivo, a un log, a la línea de comandos ni a un commit, y no se imprime nunca.
  - **`git push` / `git fetch`** contra `http://100.109.222.14:3005` (el remoto se llama `origin` o `gitea`): un helper de credenciales **en línea**, sin archivo temporal, que responde solo para ese host y le pide el token al nodo:
  ```bash
  git -c credential.helper='!f() { [ "$1" = get ] || exit 0; host=; while IFS= read -r l; do case "$l" in host=*) host=${l#host=} ;; esac; done; [ "$host" = 100.109.222.14:3005 ] || exit 0; echo username=jordan; echo "password=$(ssh -o BatchMode=yes -o LogLevel=ERROR homelab cat lab/gitea/agents-token.txt)"; }; f' push origin <rama>
  ```
  - **API REST**: el header `Authorization` va por el `--config` de `curl`, por stdin, nunca en el `argv`: `printf 'header = "Authorization: token %s"\n' "$(ssh homelab cat lab/gitea/agents-token.txt)" | curl --config - http://100.109.222.14:3005/api/v1/user`
  - **Alcance de ese token**: `read:repository, write:repository, read:issue, write:issue, read:user`. No crea repositorios (`POST /user/repos` responde 403), no administra la cuenta y no lee los secretos de Actions de los repos. Si un push o una llamada responde 403, el token no tiene ese alcance: avisá al operador en vez de forzarlo.
  - **El nodo tiene que estar accesible** (`ssh homelab`): el token no existe fuera del nodo y no hay forma de autenticarse sin él.
- **Si falta una credencial**: el script la reporta como ausente y dice dónde vive normalmente; nunca la inventa.


### API y CI/CD

- **API REST**: base `http://100.109.222.14:3005/api/v1`. El contrato de esta instancia (Gitea 28.4.0) está en `http://100.109.222.14:3005/swagger.v1.json`: leé ese archivo, no la documentación de otra versión.
- **CI/CD**: **Gitea Actions** (reemplaza a GitHub Actions). Los workflows de `.github/workflows/` **corren tal cual**: Gitea 28.4.0 lee `.gitea/workflows/` **o** `.github/workflows/`, nunca los dos, y este repo es un espejo que no trae `.gitea/`. El runner es el `act_runner` del nodo (`gitea-runner`), con las labels `default`, `ubuntu-latest` y `ubuntu-22.04`.
- **Credenciales del repo**: Gitea → *Settings → Actions → Secrets*. Las crea `scripts/migrate-secrets-to-gitea.sh` para los repos que tienen fila en su tabla, no a mano ni con una escritura cruda a la API (el script aplica la lista de repositorios, la regla de visibilidad y nunca imprime un valor); en un repo sin fila, la crea el operador como un token de alcance del repo en esa misma pantalla. GitHub nunca expone los valores de sus secrets: los de Gitea son nuevos y el script los crea desde las fuentes del operador.

### Este repo: workflows, credenciales y despliegue

Este repo **no tiene workflows**: no hay CI que ejecutar ni credenciales que mantener. Lo que sí corre es el resto del stack del homelab.

**Credenciales**: ninguna (los workflows no referencian ninguna).

### El nodo del homelab (acceso por SSH)

- **Nodo**: `homelab-dell`, alcanzable con el alias `homelab`: `ssh homelab "<comando>"`. Es **accesible solo por la tailnet** (Tailscale): desde internet no se entra.
- **Qué corre ahí**: los stacks del homelab (n8n, OmniRoute, Twenty, Memos, Vikunja, Gitea, Docmost, Paperless-ngx, Uptime Kuma, ntfy, Actual Budget y los agentes) y **esta misma instancia de Gitea**.
- **Salud del nodo**: `~/lab/backup/backup-homelab.sh` (backup diario, 03:17) y `~/lab/watchdog/homelab-watchdog.sh` (cada 5 minutos) lo vigilan y avisan al topic `homelab` de ntfy cuando algo se degrada.
- **Datos de Gitea**: en el nodo, en el directorio de datos del container de Gitea. Ahí viven las credenciales del operador, que no se publican; el token de agente que usa este repo **sí** está publicado más arriba, en `~/lab/gitea/agents-token.txt`.
- Este nodo es **la infraestructura self-hosted** que corre la CI de este repo (el runner vive acá) y donde vive la instancia de Gitea: es el origen y el destino de todo el trabajo con este repo.
