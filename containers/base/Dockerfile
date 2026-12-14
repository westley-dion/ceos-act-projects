# syntax=docker/dockerfile:1.4
# Local wdion repo
# ARG ACLABS_VERSION="python3.12-avd-v5.7.2-clab0.73.0-rev2.100.4"
# FROM ghcr.io/wdion-arista/aclabs/lab-base:${ACLABS_VERSION}

# FROM aclabs direct
ARG ACLABS_VERSION="python3.12-avd-v5.7.3-clab0.77.0-rev2.6.8"
FROM ghcr.io/aristanetworks/aclabs/lab-base:${ACLABS_VERSION}
ENV ACLABS_VERSION=${ACLABS_VERSION}

ARG GH_USERNAME
ENV GH_USERNAME=$GH_USERNAME
SHELL ["/bin/bash", "-c"]

USER root
ARG TARGETARCH
# lab-base ships the docker-in-docker devcontainer feature, whose entrypoint
# runs `pkill dockerd` when its inner daemon fails to start. With --pid=host
# that kills the HOST dockerd. This image is docker-outside-of-docker only,
# so replace the DinD entrypoint with a passthrough.
RUN printf '#!/bin/sh\nexec "$@"\n' > /usr/local/share/docker-init.sh \
    && chmod 755 /usr/local/share/docker-init.sh
# Debian 11 (bullseye) is end-of-life: its packages have been removed from
# deb.debian.org, so point apt at archive.debian.org when the base image is bullseye.
RUN if grep -q 'VERSION_CODENAME=bullseye' /etc/os-release; then \
        find /etc/apt -name '*.list' -o -name '*.sources' | xargs -r sed -i \
            -e 's#deb.debian.org/debian-security#archive.debian.org/debian-security#g' \
            -e 's#security.debian.org/debian-security#archive.debian.org/debian-security#g' \
            -e 's#deb.debian.org/debian#archive.debian.org/debian#g' \
            -e '/bullseye-updates/d' ; \
    fi
RUN apt update \
    && apt autoremove -y \
    && wget https://github.com/mikefarah/yq/releases/latest/download/yq_linux_${TARGETARCH:-amd64} -O /usr/bin/yq \
    && chmod +x /usr/bin/yq

RUN apt install sshpass iputils-ping -y
# Install dependencies
RUN apt-get update && \
    apt-get install -y curl ca-certificates gnupg && \
    mkdir -p -m 755 /etc/apt/keyrings

# Add the GitHub CLI GPG key
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | \
    tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null && \
    chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg

# Add the GitHub CLI repository
RUN echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | \
    tee /etc/apt/sources.list.d/github-cli.list > /dev/null

# Install gh and clean up
RUN apt-get update && \
    apt-get install -y gh && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Optional: AI coding tools — pass --build-arg INSTALL_AI_TOOLS=true to enable
# Installs Node.js, Claude Code, OpenAI Codex CLI, and Google Gemini CLI
ARG INSTALL_AI_TOOLS=false
ARG INSTALL_CLAUDE_CODE=false
ARG NODE_VERSION=v22.23.2
RUN if [ "$INSTALL_AI_TOOLS" = "true" ] || [ "$INSTALL_CLAUDE_CODE" = "true" ]; then \
    ARCH=$(dpkg --print-architecture) && \
    if [ "$ARCH" = "amd64" ]; then NODE_ARCH="x64"; else NODE_ARCH="$ARCH"; fi && \
    curl -fsSL "https://nodejs.org/dist/${NODE_VERSION}/node-${NODE_VERSION}-linux-${NODE_ARCH}.tar.xz" | tar -xJ -C /usr/local --strip-components=1 && \
    mkdir -p /home/avd/.npm-global && \
    chown avd:avd /home/avd/.npm-global && \
    npm install -g @anthropic-ai/claude-code @openai/codex @google/gemini-cli; \
    fi
ENV PATH="/home/avd/.npm-global/bin:${PATH}"

RUN groupadd -f clab_admins && usermod -aG clab_admins,docker avd

RUN echo -e "\nexport PATH=\$PATH:/home/avd/.local/bin" >> /home/avd/.bashrc
RUN echo -e "\n\
ceoscli() {\n\
  local name=\$1\n\
  local cid=\$(docker ps --filter \"name=\$name\" --format \"{{.ID}}\")\n\
  if [ -z \"\$cid\" ]; then\n\
    echo \"Container with name containing '\$name' not found.\"\n\
    return 1\n\
  fi\n\
  docker exec -it \"\$cid\" /bin/bash -c \"Cli\"\n\
}\n\
remove_non_vsc_containers() {\n\
  ids=\$(docker ps -a --format \"{{.ID}} {{.Image}}\" | awk '!/vsc-/{print \$1}' | grep -v '^\s*\$')\n\
  if [ -z \"\$ids\" ]; then\n\
    echo \"No containers to remove.\"\n\
  else\n\
    echo \"\$ids\" | xargs docker rm -f\n\
  fi\n\
}\n\
remove_dangling_images() {\n\
  ids=\$(docker images -f \"dangling=true\" -q | grep -v '^\s*\$')\n\
  if [ -n \"\$ids\" ]; then\n\
    echo \"\$ids\" | xargs docker rmi\n\
  fi\n\
}" >> /home/avd/.bashrc

USER avd
RUN npm config set prefix '/home/avd/.npm-global' 2>/dev/null || true
RUN pip install --upgrade pip
ENV PATH="/home/avd/.local/bin:${PATH}"

RUN --mount=type=bind,source=/,target=/app/ pip install -r /app/requirements.txt
RUN --mount=type=bind,source=/,target=/app/ ansible-galaxy install -g -f -r /app/requirements.yml

# ce_act_cli (ACT API CLI) is not installed: it depends on Arista-internal libraries.

RUN activate-global-python-argcomplete
