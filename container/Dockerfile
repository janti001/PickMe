# Dockerfile — local Docker/Podman build of PickMe-EM.
#
# This mirrors container/PickMe.def as closely as Docker's syntax allows.
# Keep the two in step: same base image tag, same apt package list, same
# "build the env from PickMe.yml" step. If you change one, change the other.
#
# HPC clusters generally do NOT allow Docker (it needs a root-owned daemon).
# This file exists for:
#   1. Local use on your own Linux/WSL/macOS machine via Docker Desktop or
#      Podman, where Apptainer may not be installed.
#   2. Producing an image that Apptainer/Singularity can convert on a
#      machine where you DO have Apptainer, without needing root:
#        apptainer build PickMe.sif docker-daemon://pickme-em:local
#      (build the Docker image first, then run that from the repo root).
#
# Build from the REPO ROOT, not from inside container/, because COPY paths
# below are resolved relative to the Docker build context:
#   docker build -f container/Dockerfile -t pickme-em:local .
#
# Qt5 variant, for clusters whose sysadmin requires PyQt5 (builds from
# PickMe-pyqt5.yml instead of PickMe.yml; everything else is identical):
#   docker build -f container/Dockerfile --build-arg QT=5 -t pickme-em:local-qt5 .

# Always linux/amd64, even when building on an Apple Silicon Mac. napari's
# compiled dependency `bermuda` has no linux-aarch64 build on conda-forge, so
# a native-arch build on an ARM machine dies much later, at `conda env create`,
# with an error that doesn't mention the architecture. The targets (WSL, HPC)
# are x86-64 anyway. On a Mac, enable Docker Desktop's Rosetta emulation.
#
# Pinned instead of ":latest" so a rebuild reproduces the same base OS and
# conda. 26.9.4-2 is Ubuntu 24.04 "noble" (checked with
# `cat /etc/os-release` inside the image) — the apt names below are for noble.
FROM --platform=linux/amd64 condaforge/miniforge3:26.9.4-2

# Which Qt major version to build: 6 (default, PickMe.yml) or 5
# (PickMe-pyqt5.yml). Declared after FROM so it is usable in the steps below.
ARG QT=6

LABEL org.opencontainers.image.title="PickMe-EM" \
      org.opencontainers.image.description="Membrane segmentation and particle picking CLI for cryo-EM/cryo-ET, with napari GUI object selection" \
      org.opencontainers.image.source="https://github.com/janti001/PickMe" \
      org.opencontainers.image.licenses="GPL-3.0-or-later" \
      org.opencontainers.image.base.name="condaforge/miniforge3:26.9.4-2" \
      pickme.qt="${QT}"

ENV DEBIAN_FRONTEND=noninteractive

# --- X11 / OpenGL libraries for the napari + Qt GUI (choose_objects) -------
# Same list as container/PickMe.def, verified against packages.ubuntu.com
# for noble (24.04). Qt5 and Qt6 both load their xcb platform plugin against
# these same system libraries, so one list serves both variants.
# See docs/gui-setup.md for what breaks without these.
RUN apt-get update && \
    apt-get install --no-install-recommends --yes \
        libgl1 \
        libegl1 \
        libopengl0 \
        libglx0 \
        libxkbcommon0 \
        libxkbcommon-x11-0 \
        libxcb1 \
        libxcb-cursor0 \
        libxcb-icccm4 \
        libxcb-image0 \
        libxcb-keysyms1 \
        libxcb-randr0 \
        libxcb-render0 \
        libxcb-render-util0 \
        libxcb-shape0 \
        libxcb-shm0 \
        libxcb-sync1 \
        libxcb-util1 \
        libxcb-xfixes0 \
        libxcb-xinerama0 \
        libxcb-xkb1 \
        libx11-xcb1 \
        libdbus-1-3 \
        libfontconfig1 \
        libfreetype6 \
        libnss3 \
        libxcomposite1 \
        libxdamage1 \
        libxrandr2 \
        libxi6 \
        libsm6 \
        libice6 \
        mesa-utils \
        ca-certificates && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /opt/PickMe

# Copy the environment files on their own first. Docker caches each step, so
# the slow `conda env create` below is only re-run when one of these changes,
# not on every edit to the Python source.
COPY PickMe.yml PickMe-pyqt5.yml ./

# Only what `pip install -e .` needs — see container/PickMe.def's %files
# comment for why this list, not the whole repo.
COPY pyproject.toml README.md LICENSE ./
COPY src/PickMe ./src/PickMe

# Single source of truth for dependencies: build the env straight from the
# yml. This also runs the yml's "pip: -e ." line, which resolves
# "." against WORKDIR (/opt/PickMe) — correct, since that's where the COPY
# above put pyproject.toml and src/.
#
# `-n PickMe` overrides the yml's own `name:`. PickMe-pyqt5.yml names its env
# "PickMe-pyqt5" (so both can coexist on a laptop); forcing one name here
# keeps the env path, and therefore PATH below, the same in both variants.
RUN case "${QT}" in \
        6) ENV_FILE=PickMe.yml ;; \
        5) ENV_FILE=PickMe-pyqt5.yml ;; \
        *) echo "QT must be 5 or 6, got '${QT}'" >&2; exit 1 ;; \
    esac && \
    conda env create -n PickMe -f "${ENV_FILE}" && \
    conda clean --all --yes

ENV CONDA_ENV=PickMe
ENV PATH=/opt/conda/envs/PickMe/bin:${PATH}
# See container/PickMe.def %environment for why xcb, Agg and QT_API.
ENV QT_QPA_PLATFORM=xcb
ENV MPLBACKEND=Agg
ENV QT_API=pyqt${QT}

# Build-time smoke test — fail the image build here, not in a user's hands.
# The last line imports the GUI stack: `PickMe -h` alone never does (napari is
# imported lazily), so without it a broken Qt install would only show up when
# someone tried to pick objects. Importing needs no display.
RUN python -m compileall -q /opt/PickMe/src/PickMe && \
    PickMe -h && \
    PickMe filter_objects -h && \
    PickMe choose_objects -h && \
    PickMe particle_extraction -h && \
    PickMe decompress -h && \
    PickMe convert -h && \
    python -c "import importlib.metadata as m, napari, qtpy, qtpy.QtWidgets, vispy; print('PickMe-EM', m.version('PickMe-EM'), '| napari', napari.__version__, '| Qt binding:', qtpy.API_NAME, qtpy.QT_VERSION)"

ENTRYPOINT ["PickMe"]
CMD ["-h"]
