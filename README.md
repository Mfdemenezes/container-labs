# Container Labs

Small, self-contained Docker and Terraform labs. Each folder runs on its own and
exists to exercise one idea end to end rather than to be a finished product.

Previously four separate repositories; consolidated here with full commit history
preserved via `git subtree`.

| Lab | Stack | What it covers |
|---|---|---|
| [`nginx-on-ec2-terraform`](nginx-on-ec2-terraform) | Terraform, EC2, Docker, NGINX | Provisions an EC2 instance with Terraform and boots a containerised NGINX through `user_data`. The closest to real infrastructure here. |
| [`nginx-image`](nginx-image) | Dockerfile, NGINX | Builds a custom NGINX image serving a static page. Includes pushing to Amazon ECR. |
| [`wordpress-stack`](wordpress-stack) | Docker Compose, WordPress, MySQL | Two-service stack with a named volume for database persistence, pinned to `linux/amd64` so the MySQL 5.7 image runs on Apple Silicon. |
| [`minio-s3-compatible`](minio-s3-compatible) | Docker Compose, MinIO | S3-compatible object storage running locally, useful for testing S3 code without touching AWS. |

## Credentials

The compose files read every credential from the environment and fail fast if one
is missing — no passwords are committed. Each lab ships an `.env.example`:

```bash
cd wordpress-stack
cp .env.example .env      # then edit it
docker compose up -d
```

These are throwaway local labs, but they follow the same rule as production:
secrets live in the environment, never in version control.
