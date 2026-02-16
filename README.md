# agent-tools-at-arms-length

Keep your agent safe from untrusted tools and prevent credential leaks.

## About

Run Claude Code or another agent in a minimal container to avoid security leaks that can happen when installing untrusted applications and sharing credentials in the same container as the agent.

- Avoid exposing your host system or credentials to the agent.
- Rely on safe tools provided by the coding agent.
- Add tailored agent skills.

What about untrusted third-party tools and credentials?

- Third-party tools and credentials are handled in separate containers and made available to the coding agent via a gateway approach.

## How to Use

Run this like you would any other CLI-based agent:

- in terminal, run `docker compose up --build`
- in terminal, connect to container via `docker compose exec agent /bin/bash`
- launch `claude` in the default `/workspace` folder and then login

Load up your agent with skills and plugins.

## Goals

- Run the coding agent in an agent container with access only to the current working directory, with no access to the rest of the host system.
- Persist the coding agent's credentials inside the container so you stay logged in after the initial setup. Since projects may require different credentials, avoid switching LLM accounts when moving between projects.
- Do not run untrusted third-party applications in the agent container.
- Rely on Agent Skills to provide additional features and knowledge.
- Use a gateway container to expose tools running in other containers, keeping third-party tools and their credentials separate from the agent.
