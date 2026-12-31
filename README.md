OIDC url : repo:akash-patil-16@216741034/AgentInfra@1404001833:ref:refs/heads/main

mkdir -p ~/Downloads && cd ~/Downloads && curl -fL https://download.agent.dev.azure.com/agent/5.280.0/vsts-agent-linux-x64-5.280.0.tar.gz -o vsts-agent-linux-x64-5.280.0.tar.gz

mkdir -p ~/myagent && cd ~/myagent
tar xzf ~/Downloads/vsts-agent-linux-x64-5.280.0.tar.gz
./config.sh

~/myagent$ ./config.sh

~/myagent$ ./run.sh

Enter server URL > https://dev.azure.com/aakashpatil302ap0789
Enter authentication type > PAT
Enter personal access token > 1FH1uBT41RwRlO4BYCt8ucKfA3VX9HyBWOc4fYAbHUwR7NnZT1fNJQQJ99CKACAAAAAnWSw0AAASAZDO2yLx
Enter agent pool > apatil-pool
Enter agent name > apatil

cd ~/myagent
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status


sudo apt-get update && sudo apt-get install -y gnupg curl software-properties-common && curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg && echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list >/dev/null && sudo apt-get update && sudo apt-get install -y terraform && curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash && curl -sSfL https://raw.githubusercontent.com/aquasecurity/tfsec/master/scripts/install_linux.sh | bash && terraform --version && tflint --version && tfsec --version


tflint : curl -fL https://github.com/terraform-linters/tflint/releases/latest/download/tflint_linux_amd64.zip -o /tmp/tflint.zip && sudo apt-get install -y unzip && unzip -o /tmp/tflint.zip -d /tmp/tflint && sudo install -m 0755 /tmp/tflint/tflint /usr/local/bin/tflint && rm -rf /tmp/tflint /tmp/tflint.zip && tflint --version

tfsec : curl -fL https://github.com/aquasecurity/tfsec/releases/download/v1.28.1/tfsec-linux-amd64 -o /tmp/tfsec && sudo install -m 0755 /tmp/tfsec /usr/local/bin/tfsec && rm -f /tmp/tfsec && tfsec --version

terraform : curl -fL https://releases.hashicorp.com/terraform/1.13.3/terraform_1.13.3_linux_amd64.zip -o /tmp/terraform.zip && sudo apt-get install -y unzip && unzip -o /tmp/terraform.zip -d /tmp/terraform && sudo install -m 0755 /tmp/terraform/terraform /usr/local/bin/terraform && rm -rf /tmp/terraform /tmp/terraform.zip && terraform --version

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

After the `Terraform Azure` workflow completes successfully on `main`, the separate [Ansible Deploy workflow](.github/workflows/ansible-deploy.yml) checks out the same commit and copies the repository's `ansible/` directory to `/opt/ansible` on the VM using Azure VM Run Command. This transfers the playbook and inventory; it does not run the Ansible playbook on the VM. The workflow currently uses resource group `rg-apatil` and VM `apatil-agent-vm`, so update those values in `.github/workflows/ansible-deploy.yml` if the Terraform names change. The Azure identity used by the workflow needs permission to invoke VM Run Command on that VM.


check connection:

    -- ansible webservers -i invertory -m ping -k


    vi ansible.cfg
    [defaults]
    inventory = ./inventory.ini
    host_key_checking = False