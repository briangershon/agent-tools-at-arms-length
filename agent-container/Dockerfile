FROM node:24-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    tmux \
    bash \
    ca-certificates \
    curl \
    wget \
    build-essential \
    tini \
    vim \
  && rm -rf /var/lib/apt/lists/*

# Create unprivileged user
RUN useradd -m -s /bin/bash agent

USER agent
WORKDIR /home/agent

# Install Claude Code as agent user
RUN curl -fsSL https://claude.ai/install.sh | bash
ENV PATH="/home/agent/.local/bin:${PATH}"

# Bring in skills
# RUN mkdir -p /home/agent/.claude/skills
# COPY --chown=agent:agent skills /home/agent/.claude/skills

CMD ["tini", "--", "/bin/bash"]
