# Learning Notes – AWS DevOps & CI/CD

## 1. Git and GitHub fundamentals
- Git is a distributed version-control system used to track changes in files.
- GitHub hosts Git repositories and supports collaboration.
- Repository: project folder tracked by Git.
- Commit: saved snapshot of changes.
- Branch: separate line of development.
- `git status`: shows changed files.
- `git add .`: stages changes.
- `git commit -m "message"`: records a commit.
- `git push`: uploads local commits to GitHub.
- `git pull`: downloads and integrates remote changes.

## 2. Version control
Version control records the history of a project. It helps developers review changes, return to earlier versions, work on branches, and collaborate without overwriting each other's work.

## 3. Continuous Integration (CI)
CI is the practice of frequently integrating code changes into a shared repository and automatically running checks. In this demo, a push to `main` triggers a GitHub Actions workflow. The workflow checks out the repository and verifies that AWS credentials can be obtained.

## 4. Continuous Deployment (CD)
CD automates delivery of approved changes to an environment. In this project, the workflow synchronizes website files to Amazon S3 after a push to `main`.

## 5. AWS CI/CD concepts used
- Amazon S3: object storage used to host the static website.
- AWS IAM: controls which AWS actions the deployment role can perform.
- GitHub Actions: automation platform that runs the workflow.
- OIDC: lets GitHub Actions obtain short-lived AWS credentials by assuming an IAM role; long-lived AWS access keys are not stored in GitHub.
- AWS CLI: command-line tool used by the workflow to sync files to S3.

## 6. Deployment pipeline workflow
1. Developer changes website files.
2. Developer commits and pushes changes to GitHub `main`.
3. GitHub Actions starts the workflow.
4. Workflow checks out the code.
5. Workflow requests temporary AWS credentials through OIDC.
6. AWS CLI syncs files to the S3 bucket.
7. The updated website is available through the S3 website endpoint.

## 7. Result and learning outcome
The project demonstrates a basic automated deployment pipeline from GitHub to AWS S3. It practices Git commands, repository management, workflow automation, IAM permissions, OIDC authentication, and S3 deployment.

## 8. Troubleshooting
- `AccessDenied`: check the IAM role policy and bucket ARN.
- `Not authorized to perform sts:AssumeRoleWithWebIdentity`: check the OIDC provider, audience, and exact GitHub subject condition.
- `AWS_REGION` or `S3_BUCKET` empty: check repository Actions variables.
- Workflow does not start: confirm the workflow file is at `.github/workflows/deploy.yml` and the push is to `main`.
- Website shows old content: refresh the browser and confirm the workflow completed successfully.

## 9. Security
Never upload passwords, private keys, AWS access keys, or account secrets to GitHub. Use a restricted IAM role and GitHub OIDC. Keep the role limited to the required S3 bucket.
