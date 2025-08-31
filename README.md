Azure VMSS Auto-Healing Web Tier – Jagjeet Kaur Sandhu

Platform Choice
Chosen Platform:** Azure  
**Reason:** Familiarity with Azure VMSS, Terraform integration, and cost-effective scalability.

Goal
Deploy an auto-healing web tier that can withstand the loss of any single VM without downtime.

Must-Haves
Self-healing:** VMSS with health extension auto-replaces unhealthy instances.
Self-provisioning:** Terraform `init`, `plan`, `apply` — second run shows no changes.
N+1 capacity:** Two instances behind Azure Load Balancer.
static web page:** Default NGINX welcome page via cloud-init.

Deliverables
`main.tf` with modules, variables, and tagging
Architecture diagram (see below)
Estimated monthly cost: ~AUD 18
Terraform plan output screenshots
Summary document

How to Run
```bash
terraform init
terraform plan
terraform apply
