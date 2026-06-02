ARG CLINKER_VERSION=0.0.32
ARG CLINKER_SOURCE_SHA256=5a64b04fa9c03a49533e48fcdc86e8abcc3f0f7975a5745f2b282c101e81e711

FROM python:3.11-slim-bookworm

ARG CLINKER_VERSION
ARG CLINKER_SOURCE_SHA256

ENV PYTHONNOUSERSITE=1
ENV PIP_NO_CACHE_DIR=1

RUN set -eux; \
    python -m pip install --no-cache-dir --only-binary=:all: "clinker==${CLINKER_VERSION}"

WORKDIR /tmp/build

RUN set -eux; \
    CLINKER_VERSION="${CLINKER_VERSION}" \
    CLINKER_SOURCE_SHA256="${CLINKER_SOURCE_SHA256}" \
    python - <<'PY'
import hashlib
import os
import shutil
import tarfile
import urllib.request
from pathlib import Path

version = os.environ["CLINKER_VERSION"]
expected = os.environ["CLINKER_SOURCE_SHA256"]
url = f"https://github.com/gamcil/clinker/archive/refs/tags/v{version}.tar.gz"
archive = Path("/tmp/build/clinker-source.tar.gz")
data = urllib.request.urlopen(url, timeout=120).read()
digest = hashlib.sha256(data).hexdigest()
if digest != expected:
    raise SystemExit(f"sha256 mismatch for {url}: {digest}")
archive.write_bytes(data)

source = Path("/tmp/build/source")
with tarfile.open(archive) as tf:
    tf.extractall(source)
root = source / f"clinker-{version}"

doc_dir = Path("/opt/clinker/share/doc/clinker")
license_dir = Path("/opt/clinker/share/licenses/clinker")
examples_dir = Path("/opt/clinker/examples")
doc_dir.mkdir(parents=True, exist_ok=True)
license_dir.mkdir(parents=True, exist_ok=True)
examples_dir.mkdir(parents=True, exist_ok=True)

for name in ("README.md", "CITATION.cff"):
    shutil.copy2(root / name, doc_dir / name)
shutil.copy2(root / "LICENSE", license_dir / "LICENSE")
for path in (root / "examples").iterdir():
    shutil.copy2(path, examples_dir / path.name)
PY

RUN set -eux; \
    command -v clinker >/dev/null; \
    test "$(python -c 'import importlib.metadata; print(importlib.metadata.version("clinker"))')" = "${CLINKER_VERSION}"; \
    clinker --version | grep -Fx "clinker v${CLINKER_VERSION}" >/dev/null; \
    clinker --help 2>&1 | grep -F "gene cluster comparison figures" >/dev/null; \
    python -c "import pathlib; import clinker, Bio, numpy, scipy, gffutils, disjoint_set, clinker.plot; d = pathlib.Path(clinker.plot.__file__).parent / 'plot'; assert (d / 'index.html').is_file(); assert (d / 'clustermap.min.js').is_file()"; \
    mkdir -p /tmp/clinker-check; \
    cd /tmp/clinker-check; \
    cp "/opt/clinker/examples/A. alliaceus CBS 536.65.gbk" a.gbk; \
    cp "/opt/clinker/examples/A. versicolor CBS 583.65.gbk" b.gbk; \
    clinker a.gbk b.gbk -o alignments.csv -dl ',' -dc 3 -s session.json -ji 2 -mo matrix.tsv -p plot.html -j 1 -f >/tmp/clinker-check.log 2>&1; \
    test -s alignments.csv; \
    test -s session.json; \
    test -s matrix.tsv; \
    test -s plot.html; \
    grep -F '"clusters"' session.json >/dev/null; \
    grep -F "clustermap" plot.html >/dev/null; \
    rm -rf /tmp/clinker-check /tmp/build

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=clinker
