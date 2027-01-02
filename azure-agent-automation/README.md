# Azure DevOps Self-Hosted Agent

This project installs Azure Pipelines Agent 5.280.0 on Ubuntu Linux x86_64. The inventory targets localhost because the bootstrap runs directly on the Ubuntu server. The playbook configures agent `apatil` in pool `apatil-pool`, installs and enables the systemd service, and verifies that Azure DevOps reports the agent online.

The standalone `setup-azure-agent.sh` generates this project, installs Ansible, securely prompts for a PAT only when no encrypted PAT is available, stores the PAT and Azure DevOps URL with Ansible Vault, and runs the playbook. The Vault password is generated locally and stored at `~/.config/ansible/azure-agent-vault-password` with mode 0600. Neither value is written in plaintext to the project and secret-bearing Ansible tasks use `no_log`.

Run the bootstrap as a non-root Ubuntu x86_64 login user with sudo access. It may prompt for the sudo password and for a hidden PAT on first setup. Subsequent runs reuse the encrypted Vault value and are idempotent.