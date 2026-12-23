# Self-contained toolchain pins for the SDK devcontainer:
#   arm-none-eabi-gcc 13.2.Rel1, the Arm GNU Toolchain fetched from arm.com
#   CMake 3.31 and Python 3.13 from Debian trixie
#   a host C++20 compiler for the tests
#   the packager's Python requirements, in a virtual environment at /opt/venv
#
# The build context is the SDK root, for tools/requirements.txt:
#   docker build -t operator-sdk -f .devcontainer/Dockerfile .
FROM debian:trixie-slim

# bash runs every RUN step, for the lowercase expansion in the toolchain URL.
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ARG ARM_GCC_VERSION=13.2.Rel1
# The machine the toolchain runs can be x86_64 or aarch64.
# When empty, it follows the architecture the container runs on.
ARG ARM_GCC_HOST=

RUN apt-get update && apt-get install -y --no-install-recommends \
        cmake \
        ninja-build \
        python3 \
        python3-venv \
        git \
        ca-certificates \
        curl \
        xz-utils \
        build-essential \
    && rm -rf /var/lib/apt/lists/*

# Fetched from arm.com, since the distribution package is an older release than
# the SDK's pinned version.
RUN host="${ARM_GCC_HOST:-$(uname -m)}" \
    && curl -fsSL -o /tmp/arm-gcc.tar.xz \
      "https://developer.arm.com/-/media/Files/downloads/gnu/${ARM_GCC_VERSION}/binrel/arm-gnu-toolchain-${ARM_GCC_VERSION,,}-${host}-arm-none-eabi.tar.xz" \
    && mkdir -p /opt/arm-gcc \
    && tar -xJf /tmp/arm-gcc.tar.xz -C /opt/arm-gcc --strip-components=1 \
    && rm /tmp/arm-gcc.tar.xz

# The virtual environment keeps the packager's requirements apart from Debian's
# own Python, and VIRTUAL_ENV makes CMake pick this interpreter.
COPY tools/requirements.txt /tmp/requirements.txt
RUN python3 -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir -r /tmp/requirements.txt \
    && rm /tmp/requirements.txt
ENV VIRTUAL_ENV=/opt/venv
ENV PATH=/opt/venv/bin:/opt/arm-gcc/bin:$PATH

# Files the container writes into a mounted checkout belong to UID 1000, the
# first user account on most hosts.
RUN useradd -ms /bin/bash -u 1000 dev
USER dev
WORKDIR /home/dev

CMD ["/bin/bash"]
