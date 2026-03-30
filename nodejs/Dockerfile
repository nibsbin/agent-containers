FROM node:22-bookworm

ARG TZ=UTC
ENV TZ="${TZ}"

ARG CLAUDE_CODE_VERSION=latest
ARG USERNAME=node
ARG GIT_DELTA_VERSION=0.18.2
ARG ZSH_IN_DOCKER_VERSION=1.2.0

ENV DEVCONTAINER=true
ENV NPM_CONFIG_PREFIX=/usr/local/share/npm-global
ENV PATH="${PATH}:/usr/local/share/npm-global/bin"
ENV SHELL=/bin/zsh
ENV EDITOR=nano
ENV VISUAL=nano

# Core utilities used by agent tasks and common Node workflows.
RUN apt-get update && apt-get install -y --no-install-recommends \
  aggregate \
  dnsutils \
  fzf \
  gh \
  git \
  gnupg2 \
  iproute2 \
  ipset \
  iptables \
  jq \
  less \
  man-db \
  nano \
  procps \
  sudo \
  unzip \
  vim \
  wget \
  zsh \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Shared writable prefixes for the non-root user.
RUN mkdir -p /usr/local/share/npm-global /workspace /home/node/.claude /commandhistory \
  && touch /commandhistory/.bash_history \
  && chown -R "${USERNAME}:${USERNAME}" /usr/local/share /workspace /home/node/.claude /commandhistory

WORKDIR /workspace

# Install git-delta for better diffs in terminal workflows.
RUN ARCH="$(dpkg --print-architecture)" \
  && wget "https://github.com/dandavison/delta/releases/download/${GIT_DELTA_VERSION}/git-delta_${GIT_DELTA_VERSION}_${ARCH}.deb" \
  && dpkg -i "git-delta_${GIT_DELTA_VERSION}_${ARCH}.deb" \
  && rm "git-delta_${GIT_DELTA_VERSION}_${ARCH}.deb"

# Symlinks into /usr/local/bin; must run as root.
RUN corepack enable

USER node

# Default shell customizations (powerlevel10k via zsh-in-docker script).
RUN sh -c "$(wget -O- https://github.com/deluan/zsh-in-docker/releases/download/v${ZSH_IN_DOCKER_VERSION}/zsh-in-docker.sh)" -- \
  -p git \
  -p fzf \
  -a "source /usr/share/doc/fzf/examples/key-bindings.zsh" \
  -a "source /usr/share/doc/fzf/examples/completion.zsh" \
  -a "export PROMPT_COMMAND='history -a' && export HISTFILE=/commandhistory/.bash_history" \
  -x

# Install Claude Code for agent execution.
RUN npm install -g "@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}"

COPY init-firewall.sh /usr/local/bin/init-firewall.sh
USER root
RUN chmod +x /usr/local/bin/init-firewall.sh \
  && echo "node ALL=(root) NOPASSWD: /usr/local/bin/init-firewall.sh" > /etc/sudoers.d/node-firewall \
  && chmod 0440 /etc/sudoers.d/node-firewall
USER node

# Dev Containers (and similar) expect a long-running PID 1; the node image default CMD is `node`, which exits when stdin is not a TTY.
CMD ["sleep", "infinity"]
