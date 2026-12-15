# James Ojo

**DevSecOps Engineer (cybersecurity focus)** based in Colorado Springs, CO. I secure CI/CD pipelines and cloud infrastructure in regulated, federal-adjacent environments — building security gates into delivery instead of bolting them on afterward.

## What I do

- **Pipeline security:** GitLab CI/CD security gates — SAST (Checkmarx), DAST (OWASP ZAP), container scanning — plus GitHub CI/CD workflow experience in an Atlassian environment
- **Compliance engineering:** DISA STIG hardening, ACAS scanning, RMF/ATO support, continuous monitoring against NIST controls
- **Cloud & IaC:** AWS and Azure, Terraform and CloudFormation, Kubernetes/Helm (2 years at Amentum)
- **Automation:** Python tooling for log analysis, vulnerability triage, and recovery verification

## Featured projects

- **[pipeline-security-lab](https://github.com/JamesOjo1/pipeline-security-lab)** — CI/CD pipeline security lab: GitLab CI security gates (SAST, dependency and container scanning, OWASP ZAP DAST) with a policy gate that fails builds on critical findings, hardened Docker/Kubernetes, mapped to NIST 800-53 themes. The gate caught real critical base-image CVEs in CI; the fix was a newer base image, not a weaker gate.
- **[secure-aws-baseline-terraform](https://github.com/JamesOjo1/secure-aws-baseline-terraform)** — Hardened AWS baseline in Terraform: multi-region CloudTrail audit logging, KMS encryption, S3 public-access blocks and access logging, VPC flow logs, least-privilege IAM, mapped to NIST 800-53 control themes. CI runs Terraform fmt/validate and a Checkov scan on every change.
- **[python-security-automation-linux-recovery](https://github.com/JamesOjo1/python-security-automation-linux-recovery)** — Dependency-free Python security automation: SSH brute-force log analysis, vulnerability triage, and Linux recovery verification checks, with a reproducible incident lab and unit tests.

## Background

- DevSecOps Engineer at Amentum Technology Inc since 2023; previously systems engineering and Scrum Master roles
- U.S. Navy Reserve, E-5, since 2018
- M.S. in Cybersecurity (UMGC); AWS Certified Solutions Architect – Associate, CompTIA Security+ / CySA+ / SecAI+, Microsoft Azure Security Engineer Associate, RMF Practitioner
- Active Secret clearance

## Connect

- LinkedIn: [linkedin.com/in/james-ojo-7a793a245](https://www.linkedin.com/in/james-ojo-7a793a245/)
- Interested in remote DevOps, DevSecOps, and cybersecurity roles
