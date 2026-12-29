<div align="center">

# 🚀 Golden AMI Pipeline with HashiCorp Packer

**Build a hardened, ready-to-launch Ubuntu 22.04 image on AWS with code. Test it. Clean it up. Track it in Jira.**

![Packer](https://img.shields.io/badge/HashiCorp-Packer_1.16.1-blue?logo=packer&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2_AMI-orange?logo=amazonaws&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04_LTS-E95420?logo=ubuntu&logoColor=white)
![Git](https://img.shields.io/badge/Git-GitHub-black?logo=github)
![Jira](https://img.shields.io/badge/Jira-Epic_MDP--9-0052CC?logo=jira&logoColor=white)
![Status](https://img.shields.io/badge/Build-Done_%E2%9C%85-success)

</div>

<p align="center"><img src="docs/animations/00-overview.svg" alt="Animated picture of the whole Golden AMI pipeline" width="100%"></p>


## 📌 Overview

A **Golden AMI** is a ready-made server image. It already has the updates, the software and the security settings you want. When you need a server, you launch it from the image. Every server starts the same way.

In this project I wrote one **Packer** template. Packer starts a temporary EC2 server in AWS, logs in with SSH, installs updates and **nginx**, **hardens SSH**, and saves the result as an **AMI**. Then I launched a test server from the AMI and proved the hardening was inside it.

This was a hands-on practice project. I did it on my own AWS account and tracked each part in Jira. I kept a screenshot for every step, so you can see what really happened.

## ✅ What I built

- 🔹 One Packer template (`aws-ubuntu.pkr.hcl`) that builds an Ubuntu 22.04 golden AMI in `ap-south-1` (Mumbai)
- 🔹 Three labs first: **Lab 1** (first template), **Lab 2** (nginx, tags, copy to Singapore), **Lab 3** (manifest file)
- 🔹 **Variable files**: the same template builds a **Dev** AMI and a **QA** AMI
- 🔹 **SSH hardening** inside the image: `PermitRootLogin no`, `PasswordAuthentication no`
- 🔹 **Proof**: a test server launched from the AMI shows the hardening and `nginx/1.18.0`
- 🔹 **Clean up**: AMIs deregistered, snapshots deleted, all instances terminated
- 🔹 **Safe Git**: `.gitignore` keeps keys, the manifest and logs out of GitHub
- 🔹 **Jira**: Epic MDP-9 with 12 tasks, a comment on each

## 🧰 Tools

| Tool | Use in this project |
|---|---|
| HashiCorp Packer 1.16.1 | Builds the AMI from code (HCL) |
| AWS EC2, AMI, EBS snapshots | Where the image is built and stored |
| AWS IAM + AWS CLI 2.37.10 | A CLI user (`packer-user`) and its login |
| Ubuntu 22.04 on WSL + VS Code | My Linux terminal on a Windows laptop |
| Git + GitHub | Save the code, branch and pull request |
| Jira | Epic, tasks, comments |
| nginx 1.18.0 | The software baked into the image |

## 🗂️ Repository structure

```text
golden-ami-pipeline-packer/
├── README.md                  <- this file
├── .gitignore                 <- keeps *.pem, packer-manifest.json, crash.log out of Git
├── ami-Creation/              <- the final project (Dev + QA)
│   ├── aws-ubuntu.pkr.hcl         template: plugin, source, build, SSH hardening
│   ├── variables.pkr.hcl          declares the 4 variables
│   ├── variables.pkrvars.hcl      Dev values
│   └── qavariables.pkrvars.hcl    QA values
├── packer_templates/          <- Lab 1
├── packer_templates_lab2/     <- Lab 2
├── packer_templates_lab3/     <- Lab 3
└── docs/
    ├── images/                <- my real screenshots (account IDs and keys blurred)
    └── animations/            <- animated flow pictures
```

## 🗓️ Timeline

The times come from the AMI names. Packer puts a Unix timestamp in each name, so the time is the real build time (IST).

| When (IST) | What | AMI name |
|---|---|---|
| 7 Oct 2026, 23:56 | Lab 1, first run | `packer-ubuntu-aws-1791397580` |
| 8 Oct 2026, 01:07 | Lab 2, first run (nginx, 2 regions) | `packer-ubuntu-nginx-1791401822` |
| 9 Oct 2026, 00:14 | Lab 2, re-run with final names | `golden-ubuntu-aws-1791485036` |
| 9 Oct 2026, 00:57 | Lab 1, re-run with final names | `golden-ubuntu-aws-1791487646` |
| 9 Oct 2026, 01:35 | Lab 3 (manifest) | `golden-ubuntu-aws-1791489910` |
| 9 Oct 2026, 04:45 | Final project: **Dev** AMI | `dev-golden-packer-ubuntu-aws-1791501310` |
| 9 Oct 2026, 05:50 | Final project: **QA** AMI | `qa-golden-packer-ubuntu-aws-1791505229` |

> 📝 The time on a screenshot is when I took the screenshot. It can be later than the build. Use the table above for the real build time.
> I ran Lab 1 and Lab 2 twice. The first runs used the names `packer-ubuntu-aws` and `packer-ubuntu-nginx`. I renamed the folders and the AMI name, then re-ran them on 9 Oct. Both runs are shown below.

---

## 🧭 The 18 steps

### Step 1 — Create the GitHub repository and a token

<p align="center"><img src="docs/animations/01-github-repo.svg" alt="Animated flow: GitHub repo and token" width="100%"></p>

**Why:** the code needs a home. GitHub does not accept your account password for `git push`. It wants a **token**.

1. GitHub → **New repository** → name `golden-ami-pipeline-packer` → Create.
2. GitHub → **Settings → Developer settings → Personal access tokens (classic)** → generate a token. Scope: **repo**. Expiry: 30 days.
3. Keep the token private. Use it as the password when `git push` asks.

<p align="center"><img src="docs/images/01-github-new-repo.jpg" alt="New repository on GitHub" width="820"><br><sub><i>New repository on GitHub</i></sub></p>

<p align="center"><img src="docs/images/01-github-token-form.jpg" alt="Token form: note, 30 days, repo scope (the token value is never shown)" width="820"><br><sub><i>Token form: note, 30 days, repo scope (the token value is never shown)</i></sub></p>


### Step 2 — WSL Ubuntu and VS Code

<p align="center"><img src="docs/animations/02-wsl-vscode.svg" alt="Animated flow: WSL and VS Code" width="100%"></p>

**Why:** Packer, the AWS CLI and Git all work best in Linux. WSL gives me Ubuntu inside Windows.

In Windows PowerShell:

```bash
wsl --install -d Ubuntu
```

Then in VS Code, install the **WSL** extension and choose **Connect to WSL**. The bottom-left corner shows **WSL: Ubuntu**. Open a terminal with **Terminal → New Terminal**.

<p align="center"><img src="docs/images/02-vscode-wsl-get-started.jpg" alt="VS Code connected to WSL Ubuntu" width="820"><br><sub><i>VS Code connected to WSL Ubuntu</i></sub></p>


### Step 3 — First project folder and first push

<p align="center"><img src="docs/animations/03-first-push.svg" alt="Animated flow: first project and push" width="100%"></p>

**Why:** this proves Git, the token and GitHub all work before I build anything.

```bash
mkdir ~/golden-ami-pipeline-packer
cd ~/golden-ami-pipeline-packer
git init -b main
# create README.md, then:
git add README.md
git commit -m "Initial commit: project README"
git remote add origin https://github.com/Jhansi-112/golden-ami-pipeline-packer.git
git push -u origin main
```

<p align="center"><img src="docs/images/03-first-push-terminal.jpg" alt="git push from the WSL terminal" width="820"><br><sub><i>git push from the WSL terminal</i></sub></p>

<p align="center"><img src="docs/images/03-github-repo-first-commit.jpg" alt="The first commit on GitHub" width="820"><br><sub><i>The first commit on GitHub</i></sub></p>


### Step 4 — Install Packer and the AWS CLI

<p align="center"><img src="docs/animations/04-install-tools.svg" alt="Animated flow: install tools" width="100%"></p>

**Why:** Packer builds the image. The AWS CLI lets my terminal talk to AWS.

Install Packer (zip from HashiCorp) and the AWS CLI v2 (zip from AWS), then check the versions:

```bash
packer version      # Packer v1.16.1
aws --version       # aws-cli/2.37.10
```

In VS Code I also installed the **HashiCorp HCL** extension. It colours `.pkr.hcl` files and helps find mistakes.

<p align="center"><img src="docs/images/04-packer-version.jpg" alt="Packer v1.16.1 installed" width="820"><br><sub><i>Packer v1.16.1 installed</i></sub></p>

<p align="center"><img src="docs/images/04-awscli-install-hcl-extension.jpg" alt="AWS CLI installed and the HCL extension in VS Code" width="820"><br><sub><i>AWS CLI installed and the HCL extension in VS Code</i></sub></p>


### Step 5 — AWS IAM user and access key

<p align="center"><img src="docs/animations/05-iam-user.svg" alt="Animated flow: IAM user and keys" width="100%"></p>

**Why:** Packer needs an AWS login. I made a separate user for it, `packer-user`, and did not use the root account.

1. AWS Console → **IAM → Users → Create user** → name `packer-user` (no console access).
2. **Attach policies directly** → **AdministratorAccess**.
3. Open the user → **Create access key** → use case **Command Line Interface (CLI)**.
4. In the terminal, set the keys for **this terminal only** (replace the placeholders with your own values):

```bash
export AWS_ACCESS_KEY_ID="<your-access-key-id>"
export AWS_SECRET_ACCESS_KEY="<your-secret-access-key>"
export AWS_DEFAULT_REGION="ap-south-1"

aws sts get-caller-identity
```

The answer shows my user. Its `Arn` ends with `user/packer-user`. That means the login works.

> 🔐 **Never put keys in GitHub, in the README or in a screenshot.** I set them with `export`, so they live only in that terminal. In my screenshots the account number and key IDs are blurred.
>
> AdministratorAccess is fine for a short practice lab. For real work, give the user only the permissions Packer needs, and delete the key when you finish.

<p align="center"><img src="docs/images/05-iam-create-user-name.jpg" alt="Create user: packer-user" width="820"><br><sub><i>Create user: packer-user</i></sub></p>

<p align="center"><img src="docs/images/05-iam-attach-policies.jpg" alt="Attach policies directly" width="820"><br><sub><i>Attach policies directly</i></sub></p>

<p align="center"><img src="docs/images/05-iam-administrator-access.jpg" alt="AdministratorAccess selected" width="820"><br><sub><i>AdministratorAccess selected</i></sub></p>

<p align="center"><img src="docs/images/05-iam-user-created.jpg" alt="User created" width="820"><br><sub><i>User created</i></sub></p>

<p align="center"><img src="docs/images/05-iam-access-key-usecase.jpg" alt="Access key use case: CLI" width="820"><br><sub><i>Access key use case: CLI</i></sub></p>

<p align="center"><img src="docs/images/05-iam-access-key-created.jpg" alt="Access key created (values are not shown)" width="820"><br><sub><i>Access key created (values are not shown)</i></sub></p>


---

## 🔄 How one `packer build` works

Read this once. Every lab below follows the same path.

<p align="center"><img src="docs/animations/06-packer-lifecycle.svg" alt="Animated flow: what Packer does in AWS" width="100%"></p>

| # | What Packer does | What you see in the log |
|---|---|---|
| 1 | Reads the template | `amazon-ebs.ubuntu: output will be in this color` |
| 2 | Checks the VPC and the AMI name | `Prevalidating any provided VPC information` |
| 3 | Finds the newest Ubuntu 22.04 image | `Found Image ID: ami-0fa52f1a01deb1658` |
| 4 | Makes a temporary key pair and security group | `Creating temporary keypair` · `Creating temporary security group` |
| 5 | Opens port 22 for the build only | `Authorizing access to port 22 from [0.0.0.0/0]` |
| 6 | Launches a temporary EC2 server | `Launching a source AWS instance` |
| 7 | Waits for SSH, then runs the provisioners | `Waiting for SSH to become available` · `Connected to SSH!` |
| 8 | Stops the server and creates the AMI | `Stopping the source instance` · `Creating AMI` |
| 9 | Tags the AMI and snapshot, copies to other regions | `Adding tags to AMI` · `Copying AMI` |
| 10 | Deletes the temporary server, key and group | `Terminating the source AWS instance` · `Deleting temporary keypair` |

> 💡 The red `debconf` lines in the provisioning part are warnings. They are normal and do not mean the build failed.
>
> 🔒 Port 22 is open to `0.0.0.0/0` only for the few minutes of the build, on a temporary security group that Packer deletes. The hardening that stays is inside the AMI.

---

## 🧪 The labs

### Step 6 — Lab 1: the first template (first run, 7 Oct)

<p align="center"><img src="docs/animations/07-lab1-flow.svg" alt="Animated flow: Lab 1" width="100%"></p>

**Goal:** build a plain Ubuntu 22.04 AMI with the smallest template.

The template has three parts. A **plugin** (Amazon), a **source** (which image to start from) and a **build** that uses the source.

```hcl
packer {
  required_plugins {
    amazon = {
      source  = "github.com/hashicorp/amazon"
      version = "~> 1"
    }
  }
}

source "amazon-ebs" "ubuntu" {
  ami_name      = "golden-ubuntu-aws-{{timestamp}}"
  instance_type = "t3.micro"
  region        = "ap-south-1"
  source_ami_filter {
    filters = {
      name                = "ubuntu/images/*ubuntu-jammy-22.04-amd64-server-*"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }
    most_recent = true
    owners      = ["099720109477"]
  }
  ssh_username = "ubuntu"
}

build {
  sources = [
    "source.amazon-ebs.ubuntu"
  ]
}
```

`099720109477` is Canonical, the company that makes Ubuntu. `most_recent = true` picks the newest image. `{{timestamp}}` makes every AMI name different. (The code above is the final version. The first run used the name `packer-ubuntu-aws-{{timestamp}}`.)

I also made a `.gitignore` so keys and build files never reach GitHub:

```text
*.pem
packer-manifest.json
crash.log
.packer.d/
```

Commands (run inside the lab folder):

```bash
packer init .
packer fmt .
packer validate .
packer build .
```

`init` downloads the Amazon plugin. `fmt` tidies the file. `validate` checks it. `build` makes the AMI.

**Result of the first run:** AMI `ami-013d16609bccb175a`, build time **5 min 8 s**, temporary server `i-0d83935752d58022b`. Commit `36d6b4e` was pushed (`bdb5683..36d6b4e`).

<p align="center"><img src="docs/images/06-lab1-mkdir-ls.jpg" alt="Lab 1 folder and files" width="820"><br><sub><i>Lab 1 folder and files</i></sub></p>

<p align="center"><img src="docs/images/06-lab1-gitignore.jpg" alt=".gitignore" width="820"><br><sub><i>.gitignore</i></sub></p>

<p align="center"><img src="docs/images/06-lab1-folder-caller-identity.jpg" alt="AWS login check in the lab folder" width="820"><br><sub><i>AWS login check in the lab folder</i></sub></p>

<p align="center"><img src="docs/images/06-lab1-init-validate.jpg" alt="packer init and validate: The configuration is valid" width="820"><br><sub><i>packer init and validate: The configuration is valid</i></sub></p>

<p align="center"><img src="docs/images/06-lab1-build-start.jpg" alt="Build starts" width="820"><br><sub><i>Build starts</i></sub></p>

<p align="center"><img src="docs/images/06-lab1-build-done.jpg" alt="Build done: AMI ID printed" width="820"><br><sub><i>Build done: AMI ID printed</i></sub></p>

<p align="center"><img src="docs/images/06-lab1-instance-terminated.jpg" alt="Temporary server terminated by Packer" width="820"><br><sub><i>Temporary server terminated by Packer</i></sub></p>

<p align="center"><img src="docs/images/06-lab1-ami-created.jpg" alt="AMI in EC2 → AMIs" width="820"><br><sub><i>AMI in EC2 → AMIs</i></sub></p>

<p align="center"><img src="docs/images/06-lab1-ami-details.jpg" alt="AMI details" width="820"><br><sub><i>AMI details</i></sub></p>

<p align="center"><img src="docs/images/06-lab1-commit-push.jpg" alt="Commit and push" width="820"><br><sub><i>Commit and push</i></sub></p>


### Step 7 — Lab 1 again with the final names (9 Oct)

I renamed the folder to `packer_templates` and the AMI name to `golden-ubuntu-aws-{{timestamp}}`, then ran it again and cleaned up.

**Result:** AMI `ami-0a88248ca893d1b95`, build time **5 min 28 s**, temporary server `i-0bb8496098d8b4d6a`, snapshot `snap-084a84922ff308625`. Commit `e203bf6` — *Lab 1: Use golden-ubuntu-aws as the AMI name* (`b717ba4..e203bf6`). GitHub then showed 9 commits.

<p align="center"><img src="docs/images/07-lab1b-init-validate-build.jpg" alt="init, validate and build in one terminal" width="820"><br><sub><i>init, validate and build in one terminal</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-instance-running.jpg" alt="The temporary server is running in EC2" width="820"><br><sub><i>The temporary server is running in EC2</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-build-stopping.jpg" alt="Packer stops the server" width="820"><br><sub><i>Packer stops the server</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-build-done.jpg" alt="Build done" width="820"><br><sub><i>Build done</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-ami.jpg" alt="New AMI in the console" width="820"><br><sub><i>New AMI in the console</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-snapshot.jpg" alt="Its snapshot" width="820"><br><sub><i>Its snapshot</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-deregister.jpg" alt="Deregister AMI" width="820"><br><sub><i>Deregister AMI</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-snapshot-delete.jpg" alt="Delete the snapshot" width="820"><br><sub><i>Delete the snapshot</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-instances-terminated.jpg" alt="All instances Terminated" width="820"><br><sub><i>All instances Terminated</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-git-status.jpg" alt="git status" width="820"><br><sub><i>git status</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-commit-push.jpg" alt="Commit and push" width="820"><br><sub><i>Commit and push</i></sub></p>

<p align="center"><img src="docs/images/07-lab1b-github-9-commits.jpg" alt="GitHub shows 9 commits" width="820"><br><sub><i>GitHub shows 9 commits</i></sub></p>


### Step 8 — Lab 2: nginx, tags and two regions (first run, 8 Oct)

<p align="center"><img src="docs/animations/08-lab2-flow.svg" alt="Animated flow: Lab 2" width="100%"></p>

**Goal:** install software, add tags and copy the AMI to a second region.

Lab 2 adds these lines to the Lab 1 template:

```hcl
# inside source "amazon-ebs" "ubuntu"
  ami_regions = ["ap-south-1", "ap-southeast-1"]

  tags = {
    Name        = "GoldenUbuntuImage"
    Environment = "Production"
    OS_Version  = "Ubuntu 22.04"
    Release     = "Latest"
    Created-by  = "Packer"
  }

# inside build { ... }
  provisioner "shell" {
    inline = [
      "echo Installing Updates",
      "sudo apt-get update",
      "sudo apt-get upgrade -y",
      "sudo apt-get install -y nginx"
    ]
  }
```

`ami_regions` copies the AMI to Singapore (`ap-southeast-1`). The **shell provisioner** runs the commands on the temporary server.

**Mistake and fix:** my first `packer validate` said **Missing build block**. I had left the `build { ... }` part out. I added it and validate passed. I also typed `cd lab02` in the wrong place once, and fixed the path.

**Result of the first run:** temporary server `i-0c8915880b1ebf2e1`, build time **10 min 15 s**, `nginx/1.18.0` in the log.

| Region | AMI | Snapshot |
|---|---|---|
| Mumbai | `ami-027f8aeb563231381` | `snap-05c3fd87075021094` |
| Singapore | `ami-0423ccd001cd0e7f7` | `snap-00431fc6e33b33b16` |

Commit `ca74f4f` (`36d6b4e..ca74f4f`).

<p align="center"><img src="docs/images/08-lab2a-validate-missing-build-block.jpg" alt="Error: Missing build block" width="820"><br><sub><i>Error: Missing build block</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-fixed-validate-caller.jpg" alt="Fixed: validate passes, login check" width="820"><br><sub><i>Fixed: validate passes, login check</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-build-start.jpg" alt="Lab 2 build starts" width="820"><br><sub><i>Lab 2 build starts</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-instance-running.jpg" alt="Temporary server running" width="820"><br><sub><i>Temporary server running</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-nginx-in-log.jpg" alt="nginx in the build log" width="820"><br><sub><i>nginx in the build log</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-build-done.jpg" alt="Build done: AMI in both regions" width="820"><br><sub><i>Build done: AMI in both regions</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-instance-stopped.jpg" alt="Server stopped, then terminated" width="820"><br><sub><i>Server stopped, then terminated</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-ami-mumbai.jpg" alt="Mumbai AMI" width="820"><br><sub><i>Mumbai AMI</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-ami-singapore.jpg" alt="Singapore AMI" width="820"><br><sub><i>Singapore AMI</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-snapshot-mumbai.jpg" alt="Mumbai snapshot" width="820"><br><sub><i>Mumbai snapshot</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-snapshot-singapore.jpg" alt="Singapore snapshot" width="820"><br><sub><i>Singapore snapshot</i></sub></p>

<p align="center"><img src="docs/images/08-lab2a-commit-push.jpg" alt="Commit and push" width="820"><br><sub><i>Commit and push</i></sub></p>


### Step 9 — Lab 2 again with the final names (9 Oct)

**Result:** temporary server `i-09a258f3fb0d978ce`, build time **12 min 10 s**.

| Region | AMI | Snapshot |
|---|---|---|
| Mumbai | `ami-0f5e4f2419a6c1567` | `snap-0381cad39a019ff7b` |
| Singapore | `ami-0b0271a007e1cfd19` | `snap-0ac3895b69ed8fbd2` |

Commit `b717ba4` — *Lab 2: Add multi-region AMI, tags and shell provisioner (nginx)* (`65cda1b..b717ba4`). GitHub then showed 8 commits.

<p align="center"><img src="docs/images/09-lab2b-template-build-start.jpg" alt="Template and build start" width="820"><br><sub><i>Template and build start</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-instance-running.jpg" alt="Temporary server running" width="820"><br><sub><i>Temporary server running</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-ssh-connected.jpg" alt="Connected to SSH" width="820"><br><sub><i>Connected to SSH</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-apt-update.jpg" alt="apt-get update in the log" width="820"><br><sub><i>apt-get update in the log</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-apt-upgrade.jpg" alt="apt-get upgrade in the log" width="820"><br><sub><i>apt-get upgrade in the log</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-nginx-install.jpg" alt="nginx install in the log" width="820"><br><sub><i>nginx install in the log</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-build-done.jpg" alt="Build done" width="820"><br><sub><i>Build done</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-ami-mumbai.jpg" alt="Mumbai AMI" width="820"><br><sub><i>Mumbai AMI</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-ami-singapore.jpg" alt="Singapore AMI" width="820"><br><sub><i>Singapore AMI</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-snapshot-mumbai.jpg" alt="Mumbai snapshot" width="820"><br><sub><i>Mumbai snapshot</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-snapshot-singapore.jpg" alt="Singapore snapshot" width="820"><br><sub><i>Singapore snapshot</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-ami-deregistered.jpg" alt="AMI deregistered" width="820"><br><sub><i>AMI deregistered</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-snapshot-delete.jpg" alt="Snapshot deleted" width="820"><br><sub><i>Snapshot deleted</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-instances-terminated.jpg" alt="Instances Terminated" width="820"><br><sub><i>Instances Terminated</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-commit-push.jpg" alt="Commit and push" width="820"><br><sub><i>Commit and push</i></sub></p>

<p align="center"><img src="docs/images/09-lab2b-github-8-commits.jpg" alt="GitHub shows 8 commits" width="820"><br><sub><i>GitHub shows 8 commits</i></sub></p>


### Step 10 — Lab 3: the manifest post-processor (9 Oct)

<p align="center"><img src="docs/animations/09-lab3-manifest.svg" alt="Animated flow: Lab 3 manifest" width="100%"></p>

**Goal:** make Packer write down the AMI IDs it created.

Lab 3 is Lab 2 plus one block inside `build { ... }`:

```hcl
post-processor "manifest" {}
```

After the build, Packer writes `packer-manifest.json`. It lists the build time and an `artifact_id` for **both** regions. This file is generated, so `.gitignore` keeps it out of GitHub.

**Result:** temporary server `i-0080aaae4525b3ef3`, build time **9 min 25 s**, manifest `build_time` 1791490475.

| Region | AMI | Snapshot |
|---|---|---|
| Mumbai | `ami-094e58848194cba1a` | `snap-0f9e67f6c1386062c` |
| Singapore | `ami-0ed6f5d265386c337` | `snap-00198e0bb1a60bba0` |

Commit `826ceca` — *Lab 3: Add manifest post-processor* (1 file, 50 insertions, `e203bf6..826ceca`). GitHub then showed 10 commits.

> 🔎 In the console the AMI can look like it appears twice in the log. That is the manifest post-processor printing the same artifact again. There is only one AMI per region.

<p align="center"><img src="docs/images/10-lab3-setup-validate.jpg" alt="Lab 3 folder and validate" width="820"><br><sub><i>Lab 3 folder and validate</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-tags-manifest-processor.jpg" alt="Template with tags and the manifest post-processor" width="820"><br><sub><i>Template with tags and the manifest post-processor</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-instance-running.jpg" alt="Temporary server running" width="820"><br><sub><i>Temporary server running</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-build-log.jpg" alt="Build log" width="820"><br><sub><i>Build log</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-copy-to-singapore.jpg" alt="Copy to Singapore" width="820"><br><sub><i>Copy to Singapore</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-build-done.jpg" alt="Build done" width="820"><br><sub><i>Build done</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-manifest-json.jpg" alt="packer-manifest.json" width="820"><br><sub><i>packer-manifest.json</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-ami-mumbai.jpg" alt="Mumbai AMI" width="820"><br><sub><i>Mumbai AMI</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-ami-singapore.jpg" alt="Singapore AMI" width="820"><br><sub><i>Singapore AMI</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-snapshot-mumbai.jpg" alt="Mumbai snapshot" width="820"><br><sub><i>Mumbai snapshot</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-snapshot-singapore.jpg" alt="Singapore snapshot" width="820"><br><sub><i>Singapore snapshot</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-deregister.jpg" alt="Deregister" width="820"><br><sub><i>Deregister</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-instances-terminated.jpg" alt="Instances Terminated" width="820"><br><sub><i>Instances Terminated</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-commit-push.jpg" alt="Commit and push" width="820"><br><sub><i>Commit and push</i></sub></p>

<p align="center"><img src="docs/images/10-lab3-github-10-commits.jpg" alt="GitHub shows 10 commits" width="820"><br><sub><i>GitHub shows 10 commits</i></sub></p>



---

## 🏁 The final project (`ami-Creation/`)

### Step 11 — One template, two variable files

<p align="center"><img src="docs/animations/10-variable-files.svg" alt="Animated flow: variables" width="100%"></p>

**Why:** I do not want to copy the template for every environment. I keep **one** template and change only the inputs.

`variables.pkr.hcl` declares the 4 variables:

```hcl
variable "ami_name" {
  description = "Name of the AMI to be created"
  type        = string
}

variable "instance_type" {
  description = "Instance type to use for building the AMI"
  type        = string
}

variable "region" {
  description = "AWS region to use"
  type        = string
}

variable "ssh_username" {
  description = "SSH username for the instance"
  type        = string
}
```

Dev values (`variables.pkrvars.hcl`) and QA values (`qavariables.pkrvars.hcl`):

| Variable | Dev | QA |
|---|---|---|
| `ami_name` | `dev-golden-packer-ubuntu-aws-{{timestamp}}` | `qa-golden-packer-ubuntu-aws-{{timestamp}}` |
| `instance_type` | `t3.micro` | `t3.micro` |
| `region` | `ap-south-1` | `ap-south-1` |
| `ssh_username` | `ubuntu` | `ubuntu` |

The final template `aws-ubuntu.pkr.hcl`:

```hcl
packer {
  required_plugins {
    amazon = {
      version = ">= 1.2.8"
      source  = "github.com/hashicorp/amazon"
    }
  }
}

source "amazon-ebs" "ubuntu" {
  ami_name      = var.ami_name
  instance_type = var.instance_type
  region        = var.region
  source_ami_filter {
    filters = {
      name                = "ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }
    most_recent = true
    owners      = ["099720109477"]
  }
  ssh_username = var.ssh_username
  tags = {
    "Name"       = "GoldenUbuntuImage"
    "Created-by" = "Packer"
  }
}

build {
  name    = "golden-ami-packer"
  sources = ["source.amazon-ebs.ubuntu"]

  provisioner "shell" {
    inline = [
      "echo Installing Updates",
      "sudo apt-get update -y",
      "sudo apt-get install -y nginx",
      "echo Hardening SSH",
      "sudo sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config",
      "sudo sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config",
      "sudo sshd -t",
      "sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication'"
    ]
  }

  post-processor "manifest" {}
}
```

<p align="center"><img src="docs/images/11-final-create-files.jpg" alt="The four files in ami-Creation" width="820"><br><sub><i>The four files in ami-Creation</i></sub></p>

<p align="center"><img src="docs/images/11-final-init-fmt-validate.jpg" alt="init, fmt and validate on the final project" width="820"><br><sub><i>init, fmt and validate on the final project</i></sub></p>


### Step 12 — SSH hardening inside the AMI

<p align="center"><img src="docs/animations/11-ssh-hardening.svg" alt="Animated flow: SSH hardening" width="100%"></p>

**Why:** a golden image should be safe from the first boot. Two SSH settings matter most:

| Setting | Value | Why |
|---|---|---|
| `PermitRootLogin` | `no` | Nobody can log in directly as root |
| `PasswordAuthentication` | `no` | Only key login works, so password guessing fails |

The provisioner does it in four moves:

1. `sed -i` changes the two lines in `/etc/ssh/sshd_config`.
2. `sshd -t` tests the file. No output means no errors.
3. `sshd -T | grep -E 'permitrootlogin|passwordauthentication'` prints the final values.
4. The values appear in the build log. That is the proof.

<p align="center"><img src="docs/images/12-dev-ssh-hardening-log.jpg" alt="Build log: permitrootlogin no, passwordauthentication no" width="820"><br><sub><i>Build log: permitrootlogin no, passwordauthentication no</i></sub></p>


### Step 13 — Build the Dev AMI

<p align="center"><img src="docs/animations/12-dev-build.svg" alt="Animated flow: Dev build" width="100%"></p>

```bash
cd ami-Creation
packer init .
packer fmt .
packer validate -var-file=variables.pkrvars.hcl .
packer build -var-file=variables.pkrvars.hcl .
```

**Result:** builder `i-02b8fca9b80f9a76c`, AMI **`ami-0e2fce75b7a56781f`** named `dev-golden-packer-ubuntu-aws-1791501310`, build time **4 min 34 s**, snapshot `snap-0f73a400052ca9ff0` (8 GiB), tags `Name=GoldenUbuntuImage` and `Created-by=Packer`. Created 9 Oct 2026, about 04:47 IST.

<p align="center"><img src="docs/images/12-dev-build-start.jpg" alt="Dev build starts" width="820"><br><sub><i>Dev build starts</i></sub></p>

<p align="center"><img src="docs/images/12-dev-instance-running.jpg" alt="Packer Builder running" width="820"><br><sub><i>Packer Builder running</i></sub></p>

<p align="center"><img src="docs/images/12-dev-build-provisioning.jpg" alt="Provisioning: nginx and hardening" width="820"><br><sub><i>Provisioning: nginx and hardening</i></sub></p>

<p align="center"><img src="docs/images/12-dev-build-done.jpg" alt="Build done" width="820"><br><sub><i>Build done</i></sub></p>

<p align="center"><img src="docs/images/12-dev-instance-stopped.jpg" alt="Builder stopped" width="820"><br><sub><i>Builder stopped</i></sub></p>

<p align="center"><img src="docs/images/12-dev-builder-terminated.jpg" alt="Builder Terminated" width="820"><br><sub><i>Builder Terminated</i></sub></p>

<p align="center"><img src="docs/images/12-dev-ami-console.jpg" alt="Dev AMI in the console" width="820"><br><sub><i>Dev AMI in the console</i></sub></p>

<p align="center"><img src="docs/images/12-dev-ami-details.jpg" alt="AMI details" width="820"><br><sub><i>AMI details</i></sub></p>

<p align="center"><img src="docs/images/12-dev-ami-creation-date.jpg" alt="Creation date" width="820"><br><sub><i>Creation date</i></sub></p>

<p align="center"><img src="docs/images/12-dev-snapshot.jpg" alt="Snapshot list" width="820"><br><sub><i>Snapshot list</i></sub></p>

<p align="center"><img src="docs/images/12-dev-snapshot-details.jpg" alt="Snapshot details" width="820"><br><sub><i>Snapshot details</i></sub></p>

<p align="center"><img src="docs/images/12-dev-manifest.jpg" alt="packer-manifest.json (Dev)" width="820"><br><sub><i>packer-manifest.json (Dev)</i></sub></p>


### Step 14 — Test the Dev AMI on a real server

<p align="center"><img src="docs/animations/13-test-server.svg" alt="Animated flow: test server" width="100%"></p>

**Why:** a log is not enough. I launched a real server from the AMI and checked it myself.

1. EC2 → **AMIs** → select the Dev AMI → **Launch instance from AMI**.
2. Type `t3.micro`, allow SSH from my IP, launch. Wait for **3/3 checks passed**.
3. **Connect → EC2 Instance Connect** (a terminal in the browser).
4. Run:

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication'
nginx -v
```

**Result:** server `i-016de90af690caa44`, Ubuntu 22.04.5 LTS, `permitrootlogin no`, `passwordauthentication no`, `nginx/1.18.0`. The hardening and nginx are **inside the AMI**.

<p align="center"><img src="docs/images/13-instance-ami-id.jpg" alt="Launched from the Dev AMI" width="820"><br><sub><i>Launched from the Dev AMI</i></sub></p>

<p align="center"><img src="docs/images/13-test-instance-running.jpg" alt="Test server running" width="820"><br><sub><i>Test server running</i></sub></p>

<p align="center"><img src="docs/images/13-instance-details.jpg" alt="Instance details" width="820"><br><sub><i>Instance details</i></sub></p>

<p align="center"><img src="docs/images/13-ec2-instance-connect.jpg" alt="EC2 Instance Connect" width="820"><br><sub><i>EC2 Instance Connect</i></sub></p>

<p align="center"><img src="docs/images/13-hardening-proof.jpg" alt="Proof: hardening and nginx" width="820"><br><sub><i>Proof: hardening and nginx</i></sub></p>


### Step 15 — Build the QA AMI

<p align="center"><img src="docs/animations/14-qa-build.svg" alt="Animated flow: QA build" width="100%"></p>

```bash
packer validate -var-file=qavariables.pkrvars.hcl .
packer build -var-file=qavariables.pkrvars.hcl .
```

Same template, other variable file. **Result:** builder `i-07aafce99b51b4421`, AMI **`ami-03d760f4927a1826a`** named `qa-golden-packer-ubuntu-aws-1791505229`, build time **4 min 39 s**, snapshot `snap-0d6593fa2cbc929d3`. The manifest now shows both builds, Dev and QA.

<p align="center"><img src="docs/images/14-qa-validate-build-start.jpg" alt="Validate and QA build start" width="820"><br><sub><i>Validate and QA build start</i></sub></p>

<p align="center"><img src="docs/images/14-qa-instance-running.jpg" alt="QA builder running" width="820"><br><sub><i>QA builder running</i></sub></p>

<p align="center"><img src="docs/images/14-qa-build-provisioning.jpg" alt="Provisioning" width="820"><br><sub><i>Provisioning</i></sub></p>

<p align="center"><img src="docs/images/14-qa-ssh-hardening-log.jpg" alt="Hardening proof in the QA log" width="820"><br><sub><i>Hardening proof in the QA log</i></sub></p>

<p align="center"><img src="docs/images/14-qa-build-done.jpg" alt="Build done" width="820"><br><sub><i>Build done</i></sub></p>

<p align="center"><img src="docs/images/14-qa-instance-stopped.jpg" alt="Builder stopped" width="820"><br><sub><i>Builder stopped</i></sub></p>

<p align="center"><img src="docs/images/14-qa-ami.jpg" alt="QA AMI" width="820"><br><sub><i>QA AMI</i></sub></p>

<p align="center"><img src="docs/images/14-qa-snapshot.jpg" alt="QA snapshot" width="820"><br><sub><i>QA snapshot</i></sub></p>

<p align="center"><img src="docs/images/14-manifest-dev-and-qa.jpg" alt="Manifest with Dev and QA" width="820"><br><sub><i>Manifest with Dev and QA</i></sub></p>


### Step 16 — Clean up AWS

<p align="center"><img src="docs/animations/15-cleanup.svg" alt="Animated flow: clean up" width="100%"></p>

**Why:** AMIs, snapshots and servers can cost money. Remove what you do not need.

1. EC2 → **AMIs** → select the AMI → **Actions → Deregister AMI** → keep **Delete associated snapshots** ticked.
2. EC2 → **Instances** → confirm the builders and the test server are **Terminated** (instances `i-025d510a04dfd2578`, `i-016de90af690caa44`, `i-07aafce99b51b4421`).

<p align="center"><img src="docs/images/13-dev-ami-deregister.jpg" alt="Deregister the Dev AMI with its snapshot" width="820"><br><sub><i>Deregister the Dev AMI with its snapshot</i></sub></p>

<p align="center"><img src="docs/images/15-qa-deregister.jpg" alt="Deregister the QA AMI with its snapshot" width="820"><br><sub><i>Deregister the QA AMI with its snapshot</i></sub></p>

<p align="center"><img src="docs/images/15-instances-terminated.jpg" alt="All instances Terminated" width="820"><br><sub><i>All instances Terminated</i></sub></p>


### Step 17 — Push the final project to GitHub

<p align="center"><img src="docs/animations/16-push-github.svg" alt="Animated flow: push to GitHub" width="100%"></p>

```bash
git status
git add ami-Creation
git status
git commit -m "Final project: Golden AMI pipeline with dev/qa variables and SSH hardening"
git push
```

`git status` shows only `ami-Creation/` as new. No `.pem` and no `packer-manifest.json` appear, because `.gitignore` hides them.

Commit **`8470800`** — 4 files, 75 insertions. Push: `826ceca..8470800  main -> main`.

<p align="center"><img src="docs/images/16-git-status-untracked.jpg" alt="git status: only ami-Creation is new" width="820"><br><sub><i>git status: only ami-Creation is new</i></sub></p>

<p align="center"><img src="docs/images/16-git-add.jpg" alt="git add" width="820"><br><sub><i>git add</i></sub></p>

<p align="center"><img src="docs/images/16-commit-push.jpg" alt="Commit and push" width="820"><br><sub><i>Commit and push</i></sub></p>


### Step 18 — Track the work in Jira

<p align="center"><img src="docs/animations/17-jira.svg" alt="Animated flow: Jira" width="100%"></p>

I used Jira to plan and report each part. Epic **MDP-9** *Golden AMI pipeline with HashiCorp Packer* (label `Golden-Ami`) has 12 child tasks. For every task I wrote a comment: what I did, the result, the date. I moved 11 to **Done**. The epic shows **91 % Done**.

**MDP-25** *Add GitHub Actions pipeline* is still **To Do**. It is the next step.

> 📝 My Jira comments say "Work done: 9 Oct 2026" for every task. The setup and the first runs of Lab 1 and Lab 2 were on 7–8 Oct, as the timeline above shows.

<p align="center"><img src="docs/images/17-jira-epic.jpg" alt="Epic MDP-9" width="820"><br><sub><i>Epic MDP-9</i></sub></p>

<p align="center"><img src="docs/images/17-jira-children-done.jpg" alt="Child tasks Done" width="820"><br><sub><i>Child tasks Done</i></sub></p>

<p align="center"><img src="docs/images/17-jira-mdp25-todo.jpg" alt="MDP-25 still To Do" width="820"><br><sub><i>MDP-25 still To Do</i></sub></p>


---

## ⏭️ Next: GitHub Actions (planned, MDP-25)

**This is not built yet.** The plan is a workflow that runs on every push or pull request:

1. `packer init` and `packer validate` (no AWS keys needed).
2. `packer build` only when I start it by hand.
3. AWS keys stored in **GitHub Secrets**, never in the repo.

<p align="center"><img src="docs/animations/18-github-actions-next.svg" alt="Animated flow: planned GitHub Actions pipeline" width="100%"></p>


## 🧯 Errors and fixes

| What I saw | Why | Fix |
|---|---|---|
| `Missing build block` on `packer validate` | The template had a source but no `build` block | Add `build { sources = [...] }` |
| `cd lab02` said no such directory | Wrong folder name | Check with `ls`, then `cd` into the real name |
| Red `debconf` lines during provisioning | Ubuntu has no terminal in a build, so it warns | Ignore. They are only warnings |
| AMI ID looks printed twice | The manifest post-processor prints it again | Normal. Only one AMI per region exists |
| `git push` asks for a password | GitHub needs a token, not the account password | Paste the personal access token |

## 🔐 Security notes

- Keys were set with `export` in the terminal and are **not** in any file here.
- In the screenshots I blurred the AWS account number, the user ID and the access key ID.
- `.gitignore` blocks `*.pem`, `packer-manifest.json`, `crash.log` and `.packer.d/`.
- Port 22 was open to `0.0.0.0/0` only on Packer's temporary security group, which Packer deleted after each build.
- The public IPs in screenshots belong to servers that are now terminated.
- For real projects: a least-privilege IAM policy, short-lived credentials, delete old keys and tokens, and rebuild the golden AMI about every 90 days.

## 🎓 What I learned

- A golden AMI means **rebuild, do not patch**. Every server starts from the same trusted image.
- Packer turns the build into code. I can read it, review it, and run it again.
- One template plus variable files gives Dev and QA without copy and paste.
- Hardening should be **proved**, not assumed: the build log shows it and the test server shows it.
- Clean up after a lab. Deregister the AMI **and** delete its snapshot.
- Keep keys out of Git from the first commit.

## ▶️ Run it yourself

```bash
git clone https://github.com/Jhansi-112/golden-ami-pipeline-packer.git
cd golden-ami-pipeline-packer/ami-Creation

# use your own AWS keys, in this terminal only
export AWS_ACCESS_KEY_ID="<your-access-key-id>"
export AWS_SECRET_ACCESS_KEY="<your-secret-access-key>"
export AWS_DEFAULT_REGION="ap-south-1"

packer init .
packer validate -var-file=variables.pkrvars.hcl .
packer build -var-file=variables.pkrvars.hcl .     # Dev
packer build -var-file=qavariables.pkrvars.hcl .   # QA
```

> 💸 A build creates a temporary server and an AMI with a snapshot. Clean up when you finish (Step 16).

## 🙏 Credit

Learned in a hands-on DevOps training course. The practice labs are based on public HashiCorp Packer tutorials. The implementation and changes in this repo are my own. The README layout follows the style of [NotHarshhaa/DevOps-Projects](https://github.com/NotHarshhaa/DevOps-Projects).

## 👩‍💻 Author

**Jhansi Bukke** — DevOps / SRE, Hyderabad, India
GitHub: [@Jhansi-112](https://github.com/Jhansi-112)

⭐ If this helped you, give the repo a star.
