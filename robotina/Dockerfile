# syntax=docker/dockerfile:1
# =============================================================================
# Imagen de robotina: un unico contenedor de agentes.
#
# Por que existe: la imagen vendor de Hermes (Debian trixie, glibc, s6-overlay)
# ya trae node, npm, uv, git, curl, python3, bash, tar, xz, procps y las
# librerias base — no hay que reinstalar nada de eso. La imagen pelada de
# opencode (Alpine/musl) queda superada. Este Dockerfile NO rearma la base:
# DERIVA de la vendor de Hermes y le agrega la toolchain que tenia la imagen de
# opencode (opencode serve, los LSP, gh, codegraph, engram, gentle-ai, R, go).
#
# Direccion de la fusion: opencode SOBRE Hermes, nunca al reves. La razon es
# dura y no negociable: el arbol de Hermes es glibc y s6-overlay esta compilado
# para Debian; el binario de opencode se elige glibc a proposito (ver la
# asercion de abajo). Invertirla significaria arrastrar musl por todos lados.
#
# Que NO hace este build, a proposito:
#   - No pisa ENTRYPOINT ni setea CMD: el entrypoint vendor tiene que seguir
#     siendo PID 1 y el Cmd vacio deja que compose mande `gateway run`.
#   - No escribe nada dentro de /opt/hermes/** (la clave de opencode viaja por
#     entorno, jamas parcheando un archivo del vendor).
#   - No crea /usr/local/bin/python3: el venv de Hermes no se ensombrece (ver UV
#     mas abajo).
#
# Nota: el build corre en el host, FUERA del proxy de egreso. Es lo mismo que
# cualquier build de imagen; el trafico medido por Squid no incluye esto.
# =============================================================================
# La base va con TAG CON FECHA mas digest, nunca con `latest` pelado.
#
#   - El digest es lo que hace reproducible el build: un tag se mueve solo, y un
#     build que lo sigue deja de poder contestar "que codigo corre".
#   - El tag con fecha es lo que hace REVISABLE el bump. Upstream publica
#     `v2026.9.24`, `v2026.9.21`, `v2026.9.14`, ... con cadencia semanal:
#     `latest` -> `latest` no dice que version entro, `v2026.9.24` -> `v2026.9.27`
#     si. Y deja explicita la version de Hermes, que es la defensa contra un
#     cambio de comportamiento del vendor entrando con un rebuild — que es
#     exactamente lo que paso con el modo multiplex.
#
# Para mover el pin a mano (no esta verificado que Dependabot sepa comparar tags
# con formato de fecha; si no los propone, este es el camino):
#
#   curl -sS 'https://hub.docker.com/v2/repositories/nousresearch/hermes-agent/tags?page_size=30&ordering=last_updated' \
#     | jq -r '.results[] | select(.name|test("^v[0-9]{4}\\.[0-9]+\\.[0-9]+$")) | "\(.name)\t\(.last_updated)\t\(.digest)"' | head -5
#
# Verificado antes de escribirlo: el tag+digest resuelve a un indice OCI con
# linux/amd64. El build corre ademas las aserciones de asset (glibc/musl),
# checksums e inventario, asi que una base incompatible falla al construir y no
# al arrancar.
FROM nousresearch/hermes-agent:v2026.9.24@sha256:fca358f12efd65bfaaca05884166f15c0e2788375ca30d77061ac1ebc96452b7

# --- versiones fijadas --------------------------------------------------------
# Las versiones de abajo NO son visibles para Dependabot: su parser de `docker`
# resuelve tags de `FROM` e `image:`, no valores de `ARG`, y ningun ecosistema lee
# un pin escrito en un `ARG` (ni el de un tarball de releases de GitHub ni el de
# un paquete de PyPI). Para todas ellas esta `scripts/bump-tools.sh`, que resuelve
# la ultima version y reescribe el pin (ver #52).
ARG ENGRAM_VERSION=3.7.2
ARG GENTLE_AI_VERSION=5.1.0
ARG MARKSMAN_RELEASE=2026-02-08
# marksman no publica checksums.txt: el pin es este sha256, medido sobre
# marksman-linux-x64 de la version de arriba (2026-12-05).
ARG MARKSMAN_SHA256=be5098e8213219269c47fc0d916a66fa31ce0602ec967475c722260aabf26087
ARG OPENCODE_VERSION=1.19.6
ARG GH_VERSION=2.106.1
ARG TAPLO_VERSION=0.10.0
# taplo no publica checksums.txt en su release: el pin es este sha256, medido
# sobre taplo-linux-x86_64.gz de la version de arriba.
ARG TAPLO_SHA256=8fe196b894ccf9072f98d4e1013a180306e17d244830b03986ee5e8eabeb6156
ARG CODEGRAPH_VERSION=1.6.7
ARG VSCODE_LANGSERVERS_VERSION=4.10.0
ARG DOCKERFILE_LS_VERSION=0.15.0
ARG BASEDPYRIGHT_VERSION=1.40.2

# hf (el cliente de Hugging Face) viene de PyPI, no de un release ni de npm, pero
# la regla es la misma: el ARG es la unica fuente de version. Va
# `huggingface_hub` y NO el paquete `hf`: desde 2.0.0 el extra `[cli]` ya no
# existe (la CLI se extrajo al proyecto `hf`) y ese proyecto publica sus ruedas
# con `Dynamic: requires-dist`, que uv no resuelve — medido: `uv pip install
# hf==1.32.0`, `==1.33.0` y `==2.0.0` mueren con "no version of hf==<v> ...
# unsatisfiable", mientras `hf==1.31.0` si instala. `huggingface_hub==2.0.0`
# resuelve y ya trae el console script `hf`, asi que un solo pin cubre la
# biblioteca y la CLI, que se versionan juntas.
ARG HUGGINGFACE_HUB_VERSION=2.6.0

# Go se instala desde el tarball upstream y no desde `golang-go` de Debian: la
# 1.24 que trae trixie esta fuera de soporte. sha256 medido sobre
# go1.27.4.linux-amd64.tar.gz (descargado de go.dev/dl).
ARG GO_VERSION=1.27.4
ARG GO_SHA256=7226736c2339719cda28fbf3a54d71aa63bcefe376e98cef00034268dab24840

# El interprete que hornea uv. Se fija el patch exacto para que el build no
# dependa de cual 3.13 este publicada ese dia.
ARG PYTHON_VERSION=3.13.13

# El pin de engram se publica al contenedor para que el healthcheck pueda
# comparar lo que CORRE contra lo que esta imagen fijo. No es decorativo: el
# `PATH` del agente pone /opt/data/.local/bin ANTES de /usr/local/bin, asi que
# una copia en su HOME ensombrece el binario horneado y nada lo delata (medido:
# 2.1.0 corriendo sobre un pin de 1.20.0, ver #42).
ENV ROBOTINA_ENGRAM_VERSION=${ENGRAM_VERSION}

# El pin de gentle-ai se publica igual, para que el healthcheck compare lo que
# CORRE contra lo que esta imagen fijo. Ademas, /usr/local/bin es root:root y
# los servicios corren como `hermes` (uid 10000), asi que la auto-actualizacion
# dentro del contenedor NUNCA puede funcionar: el updater prepara un temporal al
# lado del binario para renombrarlo de forma atomica y muere con EACCES sobre
# ese temporal. La unica actualizacion soportada es subir el ARG y reconstruir
# (ver #74).
ENV ROBOTINA_GENTLE_AI_VERSION=${GENTLE_AI_VERSION}

# Python de uv y Go: los publica el healthcheck para detectar un volumen viejo
# (robotina_uv_python) o un binario de Debian viejo (go 1.24).
ENV ROBOTINA_UV_PYTHON_VERSION=${PYTHON_VERSION}
ENV ROBOTINA_GO_VERSION=${GO_VERSION}

# pipefail: las verificaciones de checksum usan `grep ... | sha256sum -c -`.
# Sin esto, un grep que no matchea no corta el build y la verificacion podria
# pasar con entrada vacia. dash (el /bin/sh de Debian) no tiene pipefail.
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# apt-get upgrade puede tocar tzdata/openssl y el build no tiene TTY.
ENV DEBIAN_FRONTEND=noninteractive

# --- 1. toolchain que la vendor NO trae ---------------------------------------
# Lo que YA esta y no se reinstala: bash, tar, xz, tzdata, ca-certificates,
# node, npm, uv, git, curl, python3, procps (ps/pgrep/pkill), ripgrep.
# Lo que falta de verdad: jq (merge del overlay), iproute2 (ss, la sonda de bind
# de EP1), R + toolchain de compilacion (el LSP de R) y las libs de desarrollo
# que languageserver compila en su cadena (fs/stringi/xml2): sin libuv-dev la
# cadena entera cae con "uv.h not found". Go NO se instala aca: va upstream en el
# paso 1b porque la 1.24 de trixie esta fuera de soporte.
# ripgrep y procps quedan en la lista a proposito: reinstalarlos es un no-op de
# apt y garantiza el inventario aunque la base cambie.
# `apt-get upgrade` consume los parches de Debian 13.8/security que la base
# vendor no trae: sin esto, glibc/OpenSSL/curl/nghttp2 quedan en la foto del dia
# en que se construyo la base (medido 2026-12-05: 91 paquetes atrasados).
RUN apt-get update \
 && apt-get upgrade -y \
 && apt-get install -y --no-install-recommends \
      jq ripgrep procps iproute2 \
      r-base r-base-dev \
      gcc g++ gfortran make pkg-config \
      libxml2-dev libssl-dev zlib1g-dev libuv1-dev libicu-dev libcurl4-openssl-dev \
  && rm -rf /var/lib/apt/lists/* \
  && command -v jq rg ss R gcc g++ gfortran make

# --- 1b. Go upstream ---------------------------------------------------------
# Debian trixie trae golang-go 1.24, que upstream ya no soporta. El tarball
# upstream va fijado por version + sha256 y se instala en /usr/local/go; los
# symlinks en /usr/local/bin ganan sobre /usr/bin/go.
RUN set -eux; \
    curl -fsSL -o /tmp/go.tar.gz "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz"; \
    echo "${GO_SHA256}  /tmp/go.tar.gz" | sha256sum -c -; \
    tar -C /usr/local -xzf /tmp/go.tar.gz; \
    ln -sf /usr/local/go/bin/go /usr/local/bin/go; \
    ln -sf /usr/local/go/bin/gofmt /usr/local/bin/gofmt; \
    rm -f /tmp/go.tar.gz; \
    go version | grep -F "go${GO_VERSION}"

# --- 2. opencode (asset glibc) + asercion de asset ---------------------------
# Este es el item que decide la fusion. opencode-ai publica assets por
# plataforma y libc (opencode-linux-x64 y opencode-linux-x64-musl): sobre esta
# base glibc tiene que quedar el asset x64 y NINGUNO musl. Un loader equivocado
# muere en la primera ejecucion, asi que la asercion corre en el build, no en un
# probe posterior.
#
# Desvio medido respecto del design §2.6 paso 3: aquel chequeo
# (`! grep -qs 'ld-musl' "$bin"`) no sirve por dos motivos independientes.
# (a) El binario es un ELF de Bun que EMBEBE los nombres de los loaders musl
#     (ld-musl-x86_64.so.1 / ld-musl-aarch64.so.1) como strings: el grep siempre
#     matchea aunque el binario sea glibc. (b) Bajo `set -e`, un `! cmd` que
#     falla NO corta el build (errexit se suprime en comandos negados), asi que
#     la asercion era un no-op que nunca podia fallar.
# Se assertea en positivo, que es lo que el design queria probar: el binario
# resuelto de `opencode` es EL MISMO archivo (mismo inode) que el asset x64, y su
# interprete real es el loader de glibc.
# `opencode-ai` SI necesita su `postinstall` (selecciona el asset de la
# plataforma): no lleva `--ignore-scripts`. Se quita `--no-audit` para que el
# build deje visible el reporte de vulnerabilidades del arbol global.
RUN npm install -g --no-fund --loglevel=error \
      "opencode-ai@${OPENCODE_VERSION}" \
 && npm cache clean --force
RUN set -eux; \
    opencode --version | grep -F "${OPENCODE_VERSION}"; \
    g="$(npm root -g)"; \
    test -z "$(find "$g" -maxdepth 3 -path '*opencode-linux-musl*' -print)"; \
    x64="$(find "$g" -maxdepth 5 -path '*opencode-linux-x64/bin/opencode' -print -quit)"; \
    test -n "$x64"; \
    bin="$(readlink -f "$(command -v opencode)")"; \
    test "$bin" -ef "$x64"; \
    ldd "$bin" | grep -q 'ld-linux-x86-64'; \
    echo "robotina: opencode ${OPENCODE_VERSION} es el asset glibc x64 (mismo inode que $x64)"

# --- 3. LSP + taplo + marksman + R languageserver ----------------------------
# Los tres npm con los mismos pins del contenedor anterior (paridad).
# Estos tres no declaran scripts de instalacion: `--ignore-scripts` corta la
# ejecucion automatica de lifecycle scripts sin romper el paquete. Los pins van
# por ARG para que `bump-tools.sh` los cubra.
RUN npm install -g --no-fund --ignore-scripts --loglevel=error \
      "vscode-langservers-extracted@${VSCODE_LANGSERVERS_VERSION}" \
      "dockerfile-language-server-nodejs@${DOCKERFILE_LS_VERSION}" \
      "basedpyright@${BASEDPYRIGHT_VERSION}" \
 && npm cache clean --force \
 && command -v vscode-json-language-server docker-langserver basedpyright-langserver

# taplo: release de upstream verificado por el sha256 fijado arriba.
RUN set -eux; \
    curl -fsSL -o /tmp/taplo.gz \
      "https://github.com/tamasfe/taplo/releases/download/${TAPLO_VERSION}/taplo-linux-x86_64.gz"; \
    echo "${TAPLO_SHA256}  /tmp/taplo.gz" | sha256sum -c -; \
    gunzip -c /tmp/taplo.gz > /usr/local/bin/taplo; \
    chmod 0755 /usr/local/bin/taplo; \
    taplo --version

# marksman: se mantiene el pin que ya tenia la imagen de opencode, pero se usa
# el asset GLIBC, no el musl. Medido en este build: marksman-linux-musl-x64 es
# dinamico contra el loader musl y sobre la base glibc muere con "cannot
# execute: required file not found"; el design lo daba por estatico y no lo es.
# El asset glibc es un binario .NET self-contained y necesita libicu, que ya
# instala el paso 1 (libicu-dev) — sin esa lib falla con "Couldn't find a valid
# ICU package".
RUN set -eux; \
    curl -fsSL -o /tmp/marksman \
      "https://github.com/artempyanykh/marksman/releases/download/${MARKSMAN_RELEASE}/marksman-linux-x64"; \
    echo "${MARKSMAN_SHA256}  /tmp/marksman" | sha256sum -c -; \
    install -m 0755 /tmp/marksman /usr/local/bin/marksman; \
    test -x /usr/local/bin/marksman; \
    marksman --version

# R languageserver se compila en el build (no hay paquete). El arbol de
# dependencias (fs, stringi, xml2, lintr, styler, roxygen2...) compila C/C++
# contra libuv, ICU, curl y libxml2 — de ahi las libs-*-dev del paso 1.
RUN mkdir -p /usr/share/doc/R/html \
 && R -q -e 'install.packages("languageserver", repos="https://cloud.r-project.org", Ncpus=4)' \
 && R -q -e 'stopifnot(requireNamespace("languageserver", quietly=TRUE))'

# --- 4. gh (CLI + credential helper de git), release + checksum --------------
RUN set -eux; \
    f="gh_${GH_VERSION}_linux_amd64.tar.gz"; \
    base="https://github.com/cli/cli/releases/download/v${GH_VERSION}"; \
    curl -fsSL -o "/tmp/${f}" "${base}/${f}"; \
    curl -fsSL -o /tmp/gh-checksums.txt "${base}/gh_${GH_VERSION}_checksums.txt"; \
    cd /tmp; grep " ${f}\$" gh-checksums.txt | sha256sum -c -; \
    tar -xzf "${f}"; \
    install -m 0755 "/tmp/gh_${GH_VERSION}_linux_amd64/bin/gh" /usr/local/bin/gh; \
    gh --version

# --- 5. codegraph (MCP) ------------------------------------------------------
# codegraph-linux-x64 empaqueta su PROPIO runtime `node` compilado contra glibc.
# Sobre la base Debian ese runtime es el correcto, asi que NO se borra ni se
# reemplaza por un shim (eso era el arreglo para musl, y hacerlo aca rompe el
# MCP: el wrapper resuelve `node` al lado suyo). Consecuencia aceptada: ~123 MB
# de runtime duplicado que se quedan en la imagen.
# codegraph no declara scripts de instalacion; `--ignore-scripts` evita ejecutar
# lifecycle scripts de sus dependencias transitivas.
RUN npm install -g --no-fund --ignore-scripts --loglevel=error \
      "@colbymchenry/codegraph@${CODEGRAPH_VERSION}" \
 && npm cache clean --force \
 && codegraph --version

# --- 6. uv + CPython 3.13 fuera de toda montura ------------------------------
# Tres cosas distintas con necesidades distintas, y confundirlas es exactamente
# el bug de #44:
#
#   UV_PYTHON_INSTALL_DIR: el INTERPRETE que hornea la imagen. Va en /opt/uv,
#     una ruta de imagen que ninguna montura tapa (la alternativa,
#     /opt/data/.local/share/uv, queda ensombrecida por el bind de Hermes en
#     runtime y perderia el interprete horneado, forzando una descarga que la
#     allowlist de egreso no admite). Se persiste con un volumen propio
#     (`robotina_uv_python`) para no re-descargarlo en cada recreate. Ese volumen
#     nace `root:root` y `uv` escribe su staging `.temp` adentro, asi que el
#     cont-init 10-robotina-state re-owna su raiz al uid de la app en cada
#     arranque (#70): sin eso, `uv python install` / `uv sync` responden
#     `permission denied writing /opt/uv/python/.temp`.
#
#   UV_TOOL_DIR: donde aterrizan las HERRAMIENTAS que el agente instala en
#     runtime con `uv tool install`, cada una con su venv. Va DENTRO del bind
#     (/opt/data/...), porque es estado del agente y tiene que sobrevivir a los
#     recreates: en /opt/uv/tools vivia en la capa del contenedor y se perdia
#     entero. Medido (#44): el agente habia instalado kaggle en
#     /opt/data/cache/uv-tools, que no era el directorio declarado.
#
#   UV_TOOL_BIN_DIR: los symlinks con los que esas herramientas se invocan por
#     nombre. Va a /opt/data/.local/bin, que YA esta en el PATH del stack (antes
#     de /usr/local/bin) y ya es donde vive el tooling del agente (rtk). En
#     /opt/uv/bin los symlinks morian con el contenedor, y ademas /opt/uv/bin es
#     la ULTIMA entrada del PATH. `/opt/uv/bin` sigue quedando para los
#     symlinks de python3/python, que arma el RUN de abajo.
ENV UV_PYTHON_INSTALL_DIR=/opt/uv/python \
    UV_TOOL_DIR=/opt/data/.local/share/uv-tools \
    UV_TOOL_BIN_DIR=/opt/data/.local/bin \
    UV_LINK_MODE=copy \
    UV_PYTHON_PREFERENCE=only-managed
RUN uv python install ${PYTHON_VERSION} \
 && p="$(uv python find ${PYTHON_VERSION})" \
 && install -d /opt/uv/bin \
 && ln -sf "$p" /opt/uv/bin/python3 \
 && ln -sf "$p" /opt/uv/bin/python \
 && /opt/uv/bin/python3 --version \
 && uv python list --only-installed

# PATH se appendea: /opt/uv/bin va DESPUES de /opt/hermes/.venv/bin.
ENV PATH=$PATH:/opt/uv/bin

# --- 7. hf (CLI de Hugging Face): PyPI, pin por ARG --------------------------
# El cliente que baja pesos y datasets del Hub. Tres decisiones, ninguna cosmetica:
#
#   `huggingface_hub` y no el paquete `hf`: ver el ARG de arriba. Un solo pin
#     cubre la biblioteca y la CLI.
#
#   Venv propio en /opt/hf y NO `uv tool install`: UV_TOOL_DIR y UV_TOOL_BIN_DIR
#     apuntan DENTRO del bind de /opt/data (son estado del agente), asi que todo
#     lo que se hornee ahi lo tapa la montura en runtime y se pierde. /opt/hf es
#     una ruta de imagen que ninguna montura tapa. El interprete que enlaza es el
#     CPython administrado por uv que hornea el paso 6; su volumen nativo se
#     siembra desde la imagen, asi que el enlace sigue valido en runtime.
#
#   El grep de la asercion lee stdout a proposito: ahi imprime `hf --version` la
#     version, y nada de stderr puede satisfacerla. (El aviso de la skill
#     `hf-cli` que se midio una vez en stderr NO se reproduce en la imagen
#     horneada: no se depende de el.)
RUN set -eux; \
    uv venv --python 3.13 /opt/hf; \
    uv pip install --python /opt/hf/bin/python "huggingface_hub==${HUGGINGFACE_HUB_VERSION}"; \
    ln -sf /opt/hf/bin/hf /usr/local/bin/hf; \
    hf --version | grep -F "${HUGGINGFACE_HUB_VERSION}"

# --- 8. engram (memoria del agente): release + checksum ----------------------
RUN set -eux; \
    f="engram_${ENGRAM_VERSION}_linux_amd64.tar.gz"; \
    base="https://github.com/Gentleman-Programming/engram/releases/download/v${ENGRAM_VERSION}"; \
    curl -fsSL -o "/tmp/${f}" "${base}/${f}"; \
    curl -fsSL -o /tmp/engram-checksums.txt "${base}/checksums.txt"; \
    cd /tmp; grep " ${f}\$" engram-checksums.txt | sha256sum -c -; \
    tar -xzf "${f}"; \
    install -m 0755 /tmp/engram /usr/local/bin/engram; \
    engram --version

# --- 9. gentle-ai (el instalador, no una copia de sus archivos) --------------
# Los artefactos de gentle-ai NO se copian a mano: los genera su propio
# instalador en un staging durante el build, y el oneshot opencode-init los
# aplica al arrancar. Actualizar gentle-ai = subir la version y reconstruir;
# el healthcheck es el detector: falla si lo que corre no es la version que la
# imagen fijo, o si una copia en el HOME ensombrece el binario.
RUN set -eux; \
    f="gentle-ai_${GENTLE_AI_VERSION}_linux_amd64.tar.gz"; \
    base="https://github.com/Gentleman-Programming/gentle-ai/releases/download/v${GENTLE_AI_VERSION}"; \
    curl -fsSL -o "/tmp/${f}" "${base}/${f}"; \
    curl -fsSL -o /tmp/ga-checksums.txt "${base}/checksums.txt"; \
    cd /tmp; grep " ${f}\$" ga-checksums.txt | sha256sum -c -; \
    mkdir -p /tmp/ga; tar -xzf "${f}" -C /tmp/ga; \
    bin="$(find /tmp/ga -maxdepth 3 -type f -name gentle-ai -print -quit)"; \
    test -n "$bin"; install -m 0755 "$bin" /usr/local/bin/gentle-ai; \
    gentle-ai --version
# gentle-ai 5.x crea `commands`, `themes`, `plugins`, `skills` y `tui-plugins`
# con modo 0700 root:root. El oneshot `opencode-init` corre como `hermes` (uid
# 10000) y no puede leerlos, asi que el arranque queda degradado (medido:
# `cp: cannot access '.../commands': Permission denied`). Se normaliza el staging
# a a+rX; los archivos no tienen secretos y el runtime los copia al bind.
RUN mkdir -p /opt/gentle-ai-stage \
 && timeout 900 env HOME=/opt/gentle-ai-stage CI=1 \
      gentle-ai install --scope global --channel stable --agents opencode \
 && chmod -R a+rX /opt/gentle-ai-stage \
 && echo "--- artefactos generados ---" \
 && find /opt/gentle-ai-stage -maxdepth 4 -mindepth 1 -print \
 && echo "--- fin de artefactos ---"

# --- 10. /etc/gitconfig: preservar y despues mergear --------------------------
# El config de SISTEMA de git es programa, no estado: el helper de credenciales
# lee el token del entorno via gh, y las URLs SSH se reescriben a HTTPS porque
# el proxy de egreso solo permite CONNECT al 443. El config GLOBAL (identidad,
# preferencias) vive en el host via GIT_CONFIG_GLOBAL.
#
# Nunca se pisa el archivo: si la base vendor trae /etc/gitconfig, se copia a
# /etc/gitconfig.vendor (una sola vez) y despues se escriben SOLO nuestras
# claves con `git config --system`, asi ninguna clave del vendor se pierde. Al
# final se verifica que toda clave del vendor siga presente y se registra su
# sha256 en el log del build.
RUN set -eux; \
    if [ -f /etc/gitconfig ]; then cp -a /etc/gitconfig /etc/gitconfig.vendor; fi; \
    git config --system credential.https://github.com.helper '!gh auth git-credential'; \
    git config --system url.https://github.com/.insteadOf 'git@github.com:'; \
    git config --system init.defaultBranch main; \
    git config --system --list; \
    if [ -f /etc/gitconfig.vendor ]; then \
      git config --system --name-only --list | sort -u > /tmp/gitconfig.after.keys; \
      git config --file /etc/gitconfig.vendor --name-only --list | sort -u > /tmp/gitconfig.vendor.keys; \
      test -z "$(comm -23 /tmp/gitconfig.vendor.keys /tmp/gitconfig.after.keys)"; \
      echo "robotina: claves vendor preservadas ($(wc -l < /tmp/gitconfig.vendor.keys))"; \
      sha256sum /etc/gitconfig.vendor; \
    else \
      echo "robotina: la base vendor no trae /etc/gitconfig; no hay nada que preservar"; \
    fi

# --- 11 y 12. archivos propios: overlay, oneshot, healthcheck y arbol s6 ----
# Todo el contexto de build entra en un unico COPY y un RUN lo instala en sus
# rutas definitivas. Se hace asi (y no con un `COPY s6/` literal) porque el
# arbol s6 lo entrega el slice de supervision: con COPY por directorio el build
# se acoplaria al layout del contexto.
#
# Desde el slice 04 el arbol EXISTE, asi que la validacion dejo de ser
# condicional: un arbol s6 ausente o mal formado ahora falla el build, en vez de
# hornear una imagen que arrancaria sin opencode ni engram supervisados. Se
# assertea lo que el design §5.5 exige: `type` con el valor esperado, el script
# del servicio (`run` para longrun, `up` para oneshot) presente, ejecutable y
# con `sh -n` limpio, el `finish` de ambos longruns, las aristas de
# `dependencies.d` de §5.1 y las cuatro entradas del bundle `user2`.
#
# El `up` de un oneshot NO es un script de shell: s6-rc lo ejecuta con execline
# y toma el primer token como el programa a ejecutar. Un shebang o un `set -eu`
# inicial mueren con `unable to exec set` y el servicio sale 127 (defecto real
# de slice 04: `opencode-init` fallaba, y `opencode`/`engram` no arrancaban por
# depender de el). Por eso el bloque exige para cada oneshot UNA linea de
# comando, sin shebang, sin `set` inicial, con programa de ruta absoluta que
# exista en la imagen, y guarda la logica de shell en un script propio de la
# imagen (`opencode-ready.sh`).
#
# `bin/opencode` es el wrapper del CLI: `opencode` no tiene almacen de
# credenciales y lee la clave del entorno, asi que un CLI lanzado desde el
# agente se autenticaria con la clave de Hermes. El wrapper reexporta
# OPENCODE_GO_API_KEY desde ROBOTINA_OPENCODE_GO_API_KEY (ver el comentario del
# propio script); se instala junto al resto de los archivos de /opt/robotina y
# se valida con `sh -n` en el mismo bloque.
#
# `profile.d/robotina-path.sh` existe por el reset duro de PATH que el
# /etc/profile de Debian aplica a los LOGIN shells (bash -l, sh -l, su -). Ese
# reset (linea 9) corre ANTES de sourcear /etc/profile.d/*.sh (27-28), asi que
# sin este archivo un login shell pierde `hermes` (/opt/hermes/bin, los
# binarios del venv y /opt/data/.local/bin) y resuelve `opencode` a
# /usr/local/bin/opencode: ese binario se autentica con la clave de Hermes en
# vez de con la propia de OpenCode, deshaciendo la separacion de credenciales
# (ver robotina/bin/opencode). Reponerlo en /etc/profile.d alcanza porque el
# sourceo va despues del reset; se instala junto al resto de los archivos de
# /opt/robotina y se valida con `sh -n` en el mismo bloque.
COPY . /opt/robotina-src/
RUN set -eux; \
    install -d /opt/robotina /opt/robotina/bin; \
    install -m 0644 /opt/robotina-src/overlay.json /opt/robotina/overlay.json; \
    install -m 0755 /opt/robotina-src/opencode-init.sh /opt/robotina/opencode-init.sh; \
    install -m 0755 /opt/robotina-src/opencode-ready.sh /opt/robotina/opencode-ready.sh; \
    install -m 0755 /opt/robotina-src/healthcheck.sh /opt/robotina/healthcheck.sh; \
    install -m 0755 /opt/robotina-src/bin/opencode /opt/robotina/bin/opencode; \
    install -m 0755 /opt/robotina-src/bin/opencode-delegate /opt/robotina/bin/opencode-delegate; \
    install -m 0755 /opt/robotina-src/bin/pre-commit-repair /opt/robotina/bin/pre-commit-repair; \
    install -m 0755 /opt/robotina-src/profile.d/robotina-path.sh /etc/profile.d/robotina-path.sh; \
    sh -n /opt/robotina/opencode-init.sh; \
    sh -n /opt/robotina/opencode-ready.sh; \
    sh -n /opt/robotina/healthcheck.sh; \
    sh -n /opt/robotina/bin/opencode; \
    sh -n /opt/robotina/bin/opencode-delegate; \
    sh -n /opt/robotina/bin/pre-commit-repair; \
    sh -n /etc/profile.d/robotina-path.sh; \
    test -d /opt/robotina-src/s6/cont-init.d; \
    for f in /opt/robotina-src/s6/cont-init.d/*; do \
      [ -f "$f" ] || continue; \
      sh -n "$f"; \
      install -m 0755 "$f" "/etc/cont-init.d/$(basename "$f")"; \
    done; \
    echo "robotina: cont-init.d propio instalado"; \
    src=/opt/robotina-src/s6/s6-rc.d; \
    test -d "$src"; \
    cp -a "$src/." /etc/s6-overlay/s6-rc.d/; \
    for edge in \
      opencode-init/dependencies.d/base \
      engram/dependencies.d/base engram/dependencies.d/opencode-init \
      opencode/dependencies.d/base opencode/dependencies.d/opencode-init opencode/dependencies.d/engram \
      opencode-ready/dependencies.d/opencode; do \
      test -f "$src/$edge" || { echo "robotina: falta la dependencia $edge" >&2; exit 1; }; \
    done; \
    for c in opencode-init engram opencode opencode-ready; do \
      test -f "$src/user2/contents.d/$c" || { echo "robotina: falta la entrada user2/$c" >&2; exit 1; }; \
    done; \
    dst=/etc/s6-overlay/s6-rc.d; \
    for d in "$src"/*/; do \
      n="$(basename "$d")"; \
      if [ "$n" = "user2" ]; then continue; fi; \
      t="$(cat "$dst/$n/type")"; \
      case "$t" in \
        longrun) s="$n/run"; f="$n/finish" ;; \
        oneshot) s="$n/up"; f="" ;; \
        *) echo "robotina: type invalido en $n: $t" >&2; exit 1 ;; \
      esac; \
      test -f "$dst/$s"; chmod 0755 "$dst/$s"; test -x "$dst/$s"; \
      if [ "$t" = "oneshot" ]; then \
        cmds="$(grep -vE '^[[:space:]]*(#|$)' "$dst/$s" | wc -l)"; \
        test "$cmds" -eq 1; \
        case "$(head -n1 "$dst/$s")" in \
          '#!'*) echo "robotina: $dst/$s tiene shebang; un oneshot up debe ser execline" >&2; exit 1 ;; \
        esac; \
        first="$(grep -vE '^[[:space:]]*(#|$)' "$dst/$s" | head -n1)"; \
        case "$first" in \
          set|set\ *) echo "robotina: $dst/$s empieza con 'set'; debe ser execline" >&2; exit 1 ;; \
          /*) ;; \
          *) echo "robotina: $dst/$s no empieza con una ruta absoluta" >&2; exit 1 ;; \
        esac; \
        test -x "${first%% *}"; \
      else \
        sh -n "$dst/$s"; \
      fi; \
      if [ -n "$f" ]; then test -f "$dst/$f"; chmod 0755 "$dst/$f"; test -x "$dst/$f"; sh -n "$dst/$f"; fi; \
      echo "robotina: servicio $n ($t) validado"; \
    done; \
    echo "robotina: arbol s6 propio instalado y validado"

# PATH se PREPENDEA con /opt/robotina/bin para que el wrapper `opencode` gane
# sobre /usr/local/bin/opencode (el binario real) y sobre /opt/data/.local/bin,
# que precede al binario real en el PATH de la base y ademas es ESCRIBIBLE por
# el agente. /opt/robotina es root-owned: el agente no puede reescribir el
# wrapper ni su directorio. El append de /opt/uv/bin de mas arriba queda
# intacto (el venv de Hermes conserva prioridad); aca solo se antepone.
ENV PATH=/opt/robotina/bin:$PATH

# --- 13. aserciones finales ---------------------------------------------------
# La suite de verificacion del cambio (39 requisitos) asume TODO este
# inventario. Una herramienta faltante tiene que fallar el BUILD, no un probe.
RUN set -eux; \
    command -v gh jq rg go opencode taplo marksman codegraph engram gentle-ai \
                uv node npm python3 R hf pgrep pkill ss curl git; \
    gh --version; \
    jq --version; \
    rg --version | head -1; \
    go version | grep -F "go${GO_VERSION}"; \
    opencode --version; \
    taplo --version; \
    marksman --version; \
    codegraph --version; \
    engram --version; \
    gentle-ai --version; \
    hf --version; \
    uv --version; \
    node --version; \
    npm --version; \
    python3 --version; \
    /opt/uv/bin/python3 --version | grep -F "Python ${PYTHON_VERSION}"; \
    R --version | head -1; \
    ss -V; \
    git --version; \
    echo "robotina: inventario de herramientas OK"

# Sin ENTRYPOINT y sin CMD a proposito: el entrypoint vendor tiene que seguir
# siendo PID 1 y el Cmd vacio deja que compose mande ["gateway", "run"].
