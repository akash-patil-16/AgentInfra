OIDC url : repo:akash-patil-16@216741034/AgentInfra@1404001833:ref:refs/heads/main

## Terraform Security Tools

Install Terraform, TFLint, and tfsec for infrastructure as code security scanning.

### Install Script

Run this command to install all three tools:

```bash
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg && \
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list >/dev/null && \
sudo apt-get update && sudo apt-get install -y terraform && \
curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash && \
curl -sSfL https://raw.githubusercontent.com/aquasecurity/tfsec/master/scripts/install_linux.sh | bash
```

Verify the installations:

```bash
terraform --version
tflint --version
tfsec --version
```

### Manual Install (if needed)

If the script fails, install each tool manually:

- **TFLint**: 
  ```bash
  curl -fL https://github.com/terraform-linters/tflint/releases/latest/download/tflint_linux_amd64.zip -o /tmp/tflint.zip && \
  sudo apt-get install -y unzip && \
  unzip -o /tmp/tflint.zip -d /tmp/tflint && \
  sudo install -m 0755 /tmp/tflint/tflint /usr/local/bin/tflint && \
  rm -rf /tmp/tflint /tmp/tflint.zip
  ```

- **tfsec**: 
  ```bash
  curl -fL https://github.com/aquasecurity/tfsec/releases/download/v1.28.1/tfsec-linux-amd64 -o /tmp/tfsec && \
  sudo install -m 0755 /tmp/tfsec /usr/local/bin/tfsec && \
  rm -f /tmp/tfsec
  ```

- **Terraform**: 
  ```bash
  curl -fL https://releases.hashicorp.com/terraform/1.13.3/terraform_1.13.3_linux_amd64.zip -o /tmp/terraform.zip && \
  sudo apt-get install -y unzip && \
  unzip -o /tmp/terraform.zip -d /tmp/terraform && \
  sudo install -m 0755 /tmp/terraform/terraform /usr/local/bin/terraform && \
  rm -rf /tmp/terraform /tmp/terraform.zip
  ```

## Ansible

The playbook in [ansible/site.yml](ansible/site.yml) configures Ubuntu/Debian Linux hosts. It installs Nginx, Eclipse Temurin JDK 21, Maven, Terraform, TFLint, and tfsec, then enables and starts the Nginx service. Terraform is installed from HashiCorp's apt repository, TFLint from its latest Linux release, and tfsec v1.28.1.

### Prerequisites

- Run Ansible from Linux or WSL. Native Windows PowerShell is not supported as the Ansible control node for this playbook.
- Install Ansible on the control node. On Ubuntu/WSL, run `sudo apt update && sudo apt install -y ansible`.
- Ensure each target has Python 3 and SSH access. The remote account must be able to use `sudo` because the playbook uses privilege escalation.

### Inventory

Edit [ansible/inventory.ini](ansible/inventory.ini) before running the playbook. Replace the example VM address with the VM's reachable IP address and set the correct SSH username. Configure SSH key access through your SSH agent or local SSH configuration; do not put passwords or private keys in the inventory.

The `local` group runs tasks on the Ansible control host, which must itself be Linux/WSL. The `remote_vms` group contains SSH-managed Linux VMs. Both groups are children of `webservers`, the group targeted by the playbook.

### Run the Playbook

From the repository root in Linux/WSL, verify remote connectivity and check playbook syntax:

```bash
ansible -i ansible/inventory.ini remote_vms -m ping
ansible-playbook --syntax-check -i ansible/inventory.ini ansible/site.yml
```

Run against the remote VM group:

```bash
ansible-playbook -i ansible/inventory.ini ansible/site.yml --limit remote_vms
```

Verify the installed Terraform security tools on the managed hosts:

```bash
ansible webservers -i ansible/inventory.ini -m command -a 'terraform --version'
ansible webservers -i ansible/inventory.ini -m command -a 'tflint --version'
ansible webservers -i ansible/inventory.ini -m command -a 'tfsec --version'
```

Run against the local Linux/WSL host instead:

```bash
ansible-playbook -i ansible/inventory.ini ansible/site.yml --limit local
```

Without `--limit`, Ansible runs the play against both inventory groups. Add `--ask-become-pass` if the target requires a password for `sudo`.

### Copy Ansible to the VM

Run the separate [Ansible Deploy workflow](.github/workflows/ansible-deploy.yml) manually from the GitHub Actions tab using **Run workflow** and select the branch to deploy. It copies that branch's `ansible/` directory to `/opt/ansible` on the VM using Azure VM Run Command; it does not depend on or trigger the Terraform workflow. The VM must already exist. The workflow currently uses resource group `rg-apatil` and VM `apatil-agent-vm`, so update those values in `.github/workflows/ansible-deploy.yml` if the Terraform names change. The Azure identity used by the workflow needs permission to invoke VM Run Command on that VM.


check connection:

    -- ansible webservers -i invertory -m ping -k


    vi ansible.cfg
    [defaults]
    inventory = ./inventory.ini
    host_key_checking = False

## Azure DevOps Self-Hosted Agent

`ansible/playbook.yml` installs Azure Pipelines Agent 5.280.0 on Ubuntu Linux x64, extracts it under the SSH user's `~/myagent`, configures pool `apatil-pool` and agent `apatil` unattended, and enables the systemd service. The PAT is not stored in the playbook or inventory. The credential-bearing task uses `no_log`; the PAT is supplied by the controller environment or an encrypted Vault file. Configure the target once in `[ado_agents]` in `ansible/inventory.ini` by replacing the example host address and SSH username. The remote account must have passwordless sudo for a fully non-interactive run.

### Requirements

- Ansible on the control node. On Windows, use WSL or another Linux control node; Ansible is not supported as a native Windows control node.
- SSH access and Python 3 on the Ubuntu x64 target.
- Azure DevOps permissions to register agents in `apatil-pool`; the PAT needs Agent Pools (read, manage) scope.

No third-party Ansible collections are required; the playbook uses `ansible.builtin` modules.

### PAT with Ansible Vault

Create a local Vault password file outside source control and restrict its permissions:

```bash
mkdir -p ~/.config/ansible
read -s -p 'Vault password: ' vault_password; printf '\n'; printf '%s' "$vault_password" > ~/.config/ansible/vault-password
unset vault_password
chmod 600 ~/.config/ansible/vault-password
```

Create the parent directory first:

```bash
mkdir -p ansible/group_vars/ado_agents
```

Create `ansible/group_vars/ado_agents/vault.yml` with this YAML content, replacing the placeholder with the newly rotated PAT:

```yaml
ado_agent_pat: "REPLACE_WITH_NEW_PAT"
```

Encrypt it with:

```bash
ansible-vault encrypt --vault-password-file ~/.config/ansible/vault-password ansible/group_vars/ado_agents/vault.yml
```

The plaintext file path and local Vault password path are ignored by Git. Keep the Vault password file outside the repository and back it up securely.

Alternatively, set `ADO_AGENT_PAT` in the control-node environment; the playbook reads it without printing it. Avoid putting the PAT literal in shell history or passing it as a command-line extra variable.

### Run

With the encrypted Vault file and Vault password file prepared, this single command runs unattended (the target must permit passwordless sudo):

```bash
ansible-playbook -i ansible/inventory.ini ansible/playbook.yml --limit ado_agents --extra-vars @ansible/group_vars/ado_agents/vault.yml --vault-password-file ~/.config/ansible/vault-password
```

Or, with `ADO_AGENT_PAT` already exported in the control-node environment:

```bash
ansible-playbook -i ansible/inventory.ini ansible/playbook.yml --limit ado_agents
```

Check syntax before the first run with `ansible-playbook --syntax-check -i ansible/inventory.ini ansible/playbook.yml`.

### Verify

The playbook finishes only when `svc.sh status` reports success. The systemd unit is named from the organization in `ADO_SERVER_URL`; confirm that unit is active and enabled. In Azure DevOps, open **Organization settings > Agent pools > apatil-pool > Agents** and confirm `apatil` is **Online**. A pipeline using that pool should then be able to request the agent.

### Deploy from GitHub Actions

Run the manual [Azure DevOps Agent Deploy workflow](.github/workflows/azure-agent-deploy.yml). It copies `setup-azure-agent.sh` to `apatil-agent-vm` in resource group `rg-apatil` using Azure VM Run Command and executes it as `akashadmin`. Configure repository secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `ADO_AGENT_PAT`, and `ADO_SERVER_URL` (the full Azure DevOps organization URL). The Azure federated identity needs permission to invoke Run Command on the VM. The PAT and URL are passed without being printed and stored on the VM in Ansible Vault.