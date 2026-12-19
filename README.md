# Terraform and Ansible: Nginx on EC2

Terraform provisions an EC2 instance on AWS with a generated SSH key pair, and Ansible then installs and configures an Nginx web server on it.

**Stack:** Terraform · AWS (EC2, security groups, key pairs) · Ansible · Nginx · Amazon Linux 2

![Ansible run](evidence/screenshots/ansible_run.png)

## Highlights
- A single `terraform apply` created 8 resources (`evidence/APPLY.txt`), and `terraform destroy` removed them afterwards (`evidence/DESTROY.txt`).
- The Ansible inventory is generated from a Terraform output, so no addresses are typed by hand.
- The playbook ends with a check that fetches the page over port 80 and fails unless it returns HTTP 200 with the expected content.
- SSH is open only to the CIDR passed at apply time; the instance requires IMDSv2 and has an encrypted root disk.
- The playbook is idempotent: the Nginx install is skipped once `/usr/sbin/nginx` exists, and Nginx restarts only when the page changes.

## How it works
1. Terraform creates a key pair from a generated TLS key, writes the private key to `keys/` (git-ignored), and creates a security group (HTTP 80 open, SSH 22 limited to your CIDR) and a `t2.micro` Amazon Linux 2 instance. The AMI comes from the public SSM parameter, so no AMI id is hard-coded.
2. The `ansible_inventory` output is written to `ansible/inventory.ini`.
3. `site.yml` installs Nginx from the Amazon Linux Extras `nginx1` topic, deploys a templated `index.html`, enables and starts the service, restarts it through a handler when the page changed, and then checks the site from the control machine.

Screenshots of the page and a `curl` response are in `evidence/screenshots/`.

## Run it
**Prerequisites:** Terraform 1.5+, Ansible 2.14 to 2.17 (2.18+ needs Python 3.8 on the server; Amazon Linux 2 has 3.7), AWS credentials (`aws sts get-caller-identity` works). The evidence was produced with Terraform v1.17.1 and ansible-core 2.16.3.

1. Provision (SSH is only allowed from the CIDR you pass in):

   ```bash
   cd terraform
   terraform init
   terraform apply -var "ssh_allowed_cidr=$(curl -s https://checkip.amazonaws.com)/32" | tee ../evidence/APPLY.txt
   ```
2. Point Ansible at the new instance:

   ```bash
   terraform output -raw ansible_inventory > ../ansible/inventory.ini
   ```
3. Configure the server (run from `ansible/` so `ansible.cfg` is used):

   ```bash
   cd ../ansible
   ansible-playbook site.yml
   ```
4. Verify:

   ```bash
   curl -i http://$(cd ../terraform && terraform output -raw public_ip)
   ```

   Then open `terraform output -raw web_url` in a browser.
5. Clean up:

   ```bash
   cd ../terraform
   terraform destroy -var "ssh_allowed_cidr=$(curl -s https://checkip.amazonaws.com)/32" | tee ../evidence/DESTROY.txt
   ```

### Useful Ansible commands

Run these from `ansible/` (after steps 1 and 2) so `ansible.cfg` supplies the inventory, `ec2-user` and the private key.

- Check Ansible can reach the instance over SSH (expect `pong`):

  ```bash
  ansible web -m ping
  ```
- Check the playbook for syntax errors:

  ```bash
  ansible-playbook site.yml --syntax-check
  ```
- Dry run, showing what would change without changing anything:

  ```bash
  ansible-playbook site.yml --check --diff
  ```

  The Nginx install task is a `command`, which check mode skips, so on a fresh instance later tasks may report failures.
- Run the playbook a second time to show it is idempotent (expect `changed=0`):

  ```bash
  ansible-playbook site.yml
  ```
- Debug a failing run with verbose output:

  ```bash
  ansible-playbook site.yml -vvv
  ```
- Run a one-off command on the instance, for example checking Nginx:

  ```bash
  ansible web -b -a "systemctl status nginx --no-pager"
  ```

If SSH times out, your public IP has probably changed since `terraform apply`; run the apply in step 1 again to update the security group.

## Design decisions and trade-offs
- Terraform generates the key pair, so no key has to be created or shared by hand. The private key lands in the local state and in `keys/`, so state must be kept private.
- SSH is restricted to a single CIDR given as a variable. This is safer than opening port 22 to the world, but the rule needs re-applying when your public IP changes.
- Nginx comes from Amazon Linux Extras because it is not in the Amazon Linux 2 core repositories. The install task is a `command` guarded by `creates:`, which keeps it idempotent but means check mode skips it.
- IMDSv2 is required and the root disk is encrypted, at no extra setup cost.

## Repository layout
| Path | What |
|---|---|
| `terraform/` | Provider and version pins, security group, key pair, EC2 instance, outputs |
| `ansible/` | `ansible.cfg`, inventory, `site.yml` playbook, `index.html.j2` template |
| `evidence/` | Apply, destroy and Ansible run output, tool versions, screenshots |

The infrastructure has been destroyed; the evidence shows the run as it happened.

---
Built during the AmaliTech DevOps programme.
