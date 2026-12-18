ARG WORKSHOP_BASE
FROM ${WORKSHOP_BASE}

USER root

# Go, matching go.mod (go 1.24.0); latest 1.24 patch release.
ARG GO_VERSION=1.24.13
ARG GO_SHA256_AMD64=1fc94b57134d51669c72173ad5d49fd62afb0f1db9bf3f798fd98ee423f8d730
ARG GO_SHA256_ARM64=74d97be1cc3a474129590c67ebf748a96e72d9f3a2b6fef3ed3275de591d49b3

# Hugo, matching .github/workflows/deploy.yaml.
ARG HUGO_VERSION=0.123.0
ARG HUGO_SHA256_AMD64=4fe30bc28c6b38a9a62a9220287da3ddd9acaf32233f5ef8f683cb0c01a370d6
ARG HUGO_SHA256_ARM64=5c07f226d3c5f958df14b34d293eecc485f764a14286f94fe61fc733bde0a346

RUN set -eux; \
    arch="$(dpkg --print-architecture)"; \
    case "$arch" in \
      amd64) go_sha="$GO_SHA256_AMD64"; hugo_sha="$HUGO_SHA256_AMD64" ;; \
      arm64) go_sha="$GO_SHA256_ARM64"; hugo_sha="$HUGO_SHA256_ARM64" ;; \
      *) echo "unsupported architecture: $arch" >&2; exit 1 ;; \
    esac; \
    tmp="$(mktemp -d)"; \
    curl -fsSL -o "$tmp/go.tar.gz" "https://go.dev/dl/go${GO_VERSION}.linux-${arch}.tar.gz"; \
    echo "$go_sha  $tmp/go.tar.gz" | sha256sum -c -; \
    tar -C /opt -xzf "$tmp/go.tar.gz"; \
    curl -fsSL -o "$tmp/hugo.tar.gz" "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_${HUGO_VERSION}_linux-${arch}.tar.gz"; \
    echo "$hugo_sha  $tmp/hugo.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/hugo; \
    tar -C /opt/hugo -xzf "$tmp/hugo.tar.gz" hugo; \
    rm -rf "$tmp"

# Python packages from python/requirements.txt, plus Pillow for
# site/themes/devhouse-theme/tools. Debian's python3 needs a venv for pip.
RUN set -eux; \
    python3 -m venv /opt/venv; \
    /opt/venv/bin/pip install --no-cache-dir \
      google-cloud-translate flask flask-cors requests pyyaml packaging Pillow; \
    chown -R agent:agent /opt/go /opt/hugo /opt/venv

ENV VIRTUAL_ENV=/opt/venv \
    PATH=/opt/venv/bin:/opt/go/bin:/opt/hugo:$PATH

USER agent

LABEL workshop.environment="Adds Go 1.24 (/opt/go), Hugo 0.123.0 (/opt/hugo) and a Python venv on PATH (/opt/venv) with python/requirements.txt and Pillow. Check Go with 'go build ./... && go vet ./...' from the repo root and the site with 'cd site && hugo --destination /tmp/hugo-out'; there are no test suites."
