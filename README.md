# AWS DevOps & CI/CD – Automated Static Website Deployment to Amazon S3

An automated Continuous Integration and Continuous Deployment (CI/CD) pipeline that builds and deploys a static website directly from **GitHub** to **Amazon S3** whenever changes are pushed to the `main` branch. Authentication between GitHub Actions and AWS is handled securely using **OpenID Connect (OIDC)** and short-lived IAM credentials—eliminating the need to store long-term AWS access keys.

---

## Key Objectives Covered

- **Git & GitHub Fundamentals:** Repository management, branching, commits, and version control workflows.
- **CI/CD Concepts:** Automating code delivery and live deployments on every push to `main`.
- **Keyless AWS Authentication (OIDC):** Configuring an AWS IAM OIDC Identity Provider and IAM Role for GitHub Actions.
- **Least-Privilege Security:** Restricting IAM permissions strictly to the target Amazon S3 bucket.
- **Automated Deployment Pipeline:** Syncing static web assets to Amazon S3 using GitHub Actions and AWS CLI.
- **End-to-End Documentation:** Documenting architecture, pipeline configuration, security policies, and troubleshooting steps.

---

## Architecture & Deployment Workflow

```text
Developer (Local / GitHub)
        │
        ▼  git push to `main` (or manual workflow_dispatch)
GitHub Repository (harshyadav-alt/aws-devops-cicd-s3)
        │
        ▼  Triggers `.github/workflows/deploy.yml`
GitHub Actions Runner (ubuntu-latest)
        │
        ▼  Requests short-lived OIDC JWT token
AWS IAM OIDC Provider & Role (GitHubActions-S3-Deploy-Role)
        │
        ▼  Assumes role via `sts:AssumeRoleWithWebIdentity`
Amazon S3 Bucket (harsh-yadav-devops-cicd-2026 | ap-south-1)
        │
        ▼  `aws s3 sync --delete`
Live Static Website (S3 Website Endpoint)
```

---

## Tech Stack & AWS Services

| Category | Tools / Services |
| :--- | :--- |
| **Version Control & CI/CD** | Git, GitHub, GitHub Actions (`actions/checkout@v4`, `aws-actions/configure-aws-credentials@v4`) |
| **Cloud Storage & Hosting** | Amazon S3 (Static Website Hosting) |
| **Identity & Security** | AWS IAM, OIDC Identity Provider (`token.actions.githubusercontent.com`), AWS STS |
| **Frontend** | HTML5 (`index.html`), CSS3 (`style.css`) |
| **Region** | Asia Pacific (Mumbai) — `ap-south-1` |

---

## Repository Structure

```text
aws-devops-cicd-s3/
├── .github/
│   └── workflows/
│       └── deploy.yml       # GitHub Actions CI/CD workflow for S3 deployment
├── index.html               # Static website entry page
├── style.css                # Website styling
├── LEARNING_NOTES.md        # Structured DevOps, Git, and AWS CI/CD study notes
└── README.md                # Project documentation
```

---

## Setup & Implementation Details

### 1. Amazon S3 Static Website Hosting
- Created S3 bucket **`harsh-yadav-devops-cicd-2026`** in **`ap-south-1` (Mumbai)**.
- Enabled **Static Website Hosting** with `index.html` configured as the index document.
- Configured public read access (`s3:GetObject`) via bucket policy for website visitors.

### 2. AWS IAM OIDC Provider & Role Configuration
- Created an IAM OpenID Connect (OIDC) provider for `https://token.actions.githubusercontent.com` with audience `sts.amazonaws.com`.
- Created IAM role **`GitHubActions-S3-Deploy-Role`** with a strict trust policy scoped to this repository's `main` branch:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:harshyadav-alt@<OWNER_ID>/aws-devops-cicd-s3@<REPO_ID>:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

- Attached a least-privilege permissions policy (**`GitHubActionsS3DeployPolicy`**) granting access only to the deployment bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::harsh-yadav-devops-cicd-2026"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::harsh-yadav-devops-cicd-2026/*"
    }
  ]
}
```

### 3. GitHub Actions Configuration
Configured under **Repository Settings → Secrets and variables → Actions**:
- **Repository Secret:**
  - `AWS_ROLE_ARN` — ARN of `GitHubActions-S3-Deploy-Role`
- **Repository Variables:**
  - `AWS_REGION` — `ap-south-1`
  - `S3_BUCKET` — `harsh-yadav-devops-cicd-2026`

### 4. Automated Workflow (`.github/workflows/deploy.yml`)
On every push to `main` (or manual trigger via `workflow_dispatch`), GitHub Actions automatically:
1. Checks out the repository code (`actions/checkout@v4`).
2. Authenticates to AWS using OIDC (`id-token: write`) via `aws-actions/configure-aws-credentials@v4`.
3. Verifies the assumed IAM role identity using `aws sts get-caller-identity`.
4. Deploys website files to Amazon S3 using `aws s3 sync . s3://${{ vars.S3_BUCKET }} --delete`, excluding `.git/*`, `.github/*`, `README.md`, and `LEARNING_NOTES.md`.

---

## Troubleshooting & Key Learnings

While building this pipeline, the following real-world cloud engineering issues were diagnosed and resolved:
- **OIDC `Not authorized to perform sts:AssumeRoleWithWebIdentity`:** Inspected the decoded GitHub OIDC JWT claims and discovered that GitHub's **Immutable Subject Claims** embed numeric owner and repository IDs (`@<OWNER_ID>` / `@<REPO_ID>`) into the `sub` claim. Updating the IAM Trust Policy to match the exact immutable `sub` claim resolved authentication.
- **Least-Privilege S3 Permissions:** Verified and corrected IAM policy JSON formatting (`s3:ListBucket`) and updated the bucket ARN to strictly target `harsh-yadav-devops-cicd-2026`.
- **Clean Sync Execution:** Removed a trailing line-continuation backslash in the `aws s3 sync` command so repository metadata and documentation files are cleanly excluded during deployment.

---

## Live Deployment & Verification

- **GitHub Repository:** [https://github.com/harshyadav-alt/aws-devops-cicd-s3](https://github.com/harshyadav-alt/aws-devops-cicd-s3)
- **Live S3 Website Endpoint:** `(http://harsh-yadav-devops-cicd-2026.s3-website.ap-south-1.amazonaws.com/)` 
- **CI/CD Verification:** Confirmed green GitHub Actions workflow runs uploading `index.html` and `style.css` automatically to S3 upon pushing to `main`.

---
## Screenshots & Verification

### 1. GitHub Actions CI/CD Pipeline (Success)
![GitHub Actions Success](GitHub%20Actions%20%28Success%29.png)

### 2. Amazon S3 Bucket Objects
![Amazon S3 Bucket Objects](Amazon%20S3%20Bucket%20Objects.png)

### 3. Live Static Website
![Live Static Website](live%20website.png)

## Author

**Harsh Yadav**
- **GitHub:** [@harshyadav-alt](https://github.com/harshyadav-alt)
- **LinkedIn:** [linkedin.com/in/harsh-yadav-70baaa29b](https://www.linkedin.com/in/harsh-yadav-70baaa29b)
