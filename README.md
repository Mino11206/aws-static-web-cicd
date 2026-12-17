# AWS Static Web CI/CD

A simple static website deployed to Amazon S3 with GitHub Actions.

## Deployment

Add these GitHub Actions repository secrets:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `S3_BUCKET`

Push to the `main` branch to sync the website files to the configured S3 bucket. You can also start the workflow manually from the Actions tab. The AWS credentials need permission to list and update objects in the target bucket.