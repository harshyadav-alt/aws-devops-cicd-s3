# AWS DevOps & CI/CD – GitHub Actions to Amazon S3

## Project objective
Automatically publish a static website to an Amazon S3 bucket whenever code is pushed to the `main` branch.

## Architecture
Developer → GitHub repository → GitHub Actions workflow → AWS IAM role (OIDC) → Amazon S3 static website

## Files
- `index.html`, `style.css` – sample website
- `.github/workflows/deploy.yml` – CI/CD deployment workflow
- `LEARNING_NOTES.md` – concepts and setup notes
- `LINKEDIN_POST.txt` – ready-to-edit LinkedIn post

## Prerequisites
1. An AWS account and an S3 bucket with static website hosting enabled.
2. A GitHub account and an empty repository.
3. An IAM role configured for GitHub Actions OIDC, with permission to upload objects to the target bucket.

## GitHub repository setup
1. Create a new GitHub repository, for example `aws-devops-cicd-s3`.
2. Extract this project folder on your computer.
3. Open Command Prompt/Terminal in this folder and run:

```bash
git init
git add .
git commit -m "Initial AWS CI/CD project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/aws-devops-cicd-s3.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and use your own repository URL.

## Configure GitHub
In the repository:
- Settings → Secrets and variables → Actions → New repository secret
- Add secret `AWS_ROLE_ARN` with the ARN of the IAM role created for GitHub Actions.
- Under Variables, add `AWS_REGION` (for example `ap-south-1`) and `S3_BUCKET` (your exact bucket name).

## AWS IAM OIDC setup
Create an IAM OIDC identity provider for `token.actions.githubusercontent.com` if your account does not already have one. Create an IAM role for web identity with:
- Audience: `sts.amazonaws.com`
- Subject restricted to `repo:YOUR-USERNAME/aws-devops-cicd-s3:ref:refs/heads/main`
- Permissions limited to the target bucket: `s3:ListBucket` on the bucket ARN and `s3:PutObject`, `s3:DeleteObject` on `bucket/*`.

Do not use root-user access keys. Do not put AWS access keys or passwords in the repository.

## Test the pipeline
1. Push the project to the `main` branch.
2. Open the GitHub repository → Actions.
3. Open the latest workflow run and check each step.
4. If the run succeeds, open the S3 static website endpoint shown in the bucket's Properties → Static website hosting.
5. Edit the heading in `index.html`, commit, and push again. Confirm the website updates automatically.

## Evidence screenshots for submission
Capture:
1. GitHub repository showing project files.
2. GitHub Actions workflow run with green success status.
3. S3 bucket showing uploaded `index.html` and `style.css`.
4. Live website opened in a browser.

## Important
This package supplies the project code and instructions. It does not create or publish a GitHub repository, configure your AWS account, or deploy until you complete the setup steps above.
