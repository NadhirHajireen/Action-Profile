# CI Pipeline with GitHub Actions and Amazon ECR

A hands-on DevOps project that uses GitHub Actions to build, test, scan and containerize a **Java web application**, then publish the Docker image to Amazon ECR.

**Orchestration:** GitHub Actions · **Image registry:** Amazon ECR · **Workflow:** [`.github/workflows/main.yml`](.github/workflows/main.yml)

[Overview](#project-overview) · [Technology stack](#technology-stack) · [Architecture](#pipeline-architecture) · [Jobs](#pipeline-jobs) · [Evidence](#evidence) · [Results](#results) · [Setup](#running-the-pipeline)

## Project overview

The goal is a repeatable workflow that checks every change and publishes a versioned container image from the `main` branch.

| Trigger | Build | Testing | Security scan | Publish to ECR |
| --- | --- | --- | --- | --- |
| Push to `main` | Yes | Tests and Checkstyle | Yes | Yes |
| Push to `test` | Yes | Extra steps skipped | Yes | No |
| Pull request to `main` | Yes | Extra steps skipped | Yes | No |

The Build job runs `mvn install`, so unit tests run for every trigger. The Testing job repeats them and adds Checkstyle on `main` only.

## Technology stack

| Technology | Role |
| --- | --- |
| Git & GitHub | Source code management and pull requests |
| GitHub Actions | Pipeline orchestration on GitHub-hosted Ubuntu runners |
| Apache Maven | Build and unit tests |
| Checkstyle | Java code style report |
| Trivy | Filesystem vulnerability scan |
| Docker | Multistage image build |
| Apache Tomcat 10 (JDK 21) | Application runtime inside the image |
| Amazon ECR | Container image registry |

## Pipeline architecture

```mermaid
flowchart LR
    A[Push or pull request] --> B[Build]
    B --> C[Testing]
    B --> D[Security Scan]
    B -.-> W[(WAR artifact)]
    D -.-> R[(Trivy report)]
    C --> E{main branch?}
    D --> E
    E -- Yes --> F[Build and Publish image]
    F --> G[(Amazon ECR)]
    E -- No --> H[Publish skipped]
```

Testing and Security Scan run in parallel after Build. Publishing starts only when all three jobs succeed.

## Pipeline jobs

### 1. Build

- Checks out the repository with full history.
- Builds the application with `mvn install`.
- Uploads the WAR file as a workflow artifact.
- Writes a log message if the job fails.

### 2. Testing

- On `main`, runs `mvn test`.
- On `main`, runs Checkstyle with `failOnViolation=false`, so violations are reported without failing the job.

### 3. Security Scan

- Runs a Trivy filesystem scan of the repository.
- Uploads `trivy-results.json` as the `trivy-scan-results` artifact.
- Uses `exit-code: 0`, so findings are recorded but do not block the pipeline.

### 4. Build and Publish Docker Image

- Runs only on `main`, using the `production` GitHub environment.
- Configures AWS credentials and logs in to Amazon ECR.
- Builds the image with [`Docker-files/app/multistage/Dockerfile`](Docker-files/app/multistage/Dockerfile).
- Pushes it to the repository set in `ECR_REPOSITORY`, tagged with the commit SHA.

The first Docker stage compiles the checked-out source with Maven on JDK 21. The second copies the WAR into a Tomcat 10 image as `ROOT.war`, served on port `8080`.

## Evidence

Captured from a push to `main` at commit `7add9e8`.

### Successful workflow run

![Successful workflow run with all four jobs](docs/screenshots/workflow-run-summary.png)

*All four jobs succeeded in 2m 41s, with Testing and Security Scan running in parallel.*

### Job details

<details>
<summary>Build</summary>

![Build job steps](docs/screenshots/job-build.png)

*The application was built and the WAR uploaded. The failure message step was skipped, as expected.*

</details>

<details>
<summary>Testing</summary>

![Testing job steps](docs/screenshots/job-testing.png)

*Maven tests and Checkstyle ran on main.*

</details>

<details>
<summary>Security Scan</summary>

![Security Scan job steps](docs/screenshots/job-security-scan.png)

*The Trivy scan ran and its report was uploaded. A successful job does not mean there were no findings.*

</details>

<details>
<summary>Build and Publish Docker Image</summary>

![Publish job steps](docs/screenshots/job-publish-image.png)

*The runner authenticated to AWS, then built and pushed the image.*

</details>

### Workflow artifacts

![Trivy report and WAR artifacts](docs/screenshots/workflow-artifacts.png)

*The run produced a 45.2 KB Trivy report and a 79.4 MB build artifact.*

### Amazon ECR

![Image in Amazon ECR tagged with the commit SHA](docs/screenshots/ecr-image.png)

*The published image is tagged with the full commit SHA (346.21 MB).*

## Results

| Job | Result | Duration |
| --- | --- | --- |
| Build | Success | 35s |
| Testing | Success | 43s |
| Security Scan | Success | 21s |
| Build and Publish Docker Image | Success | 1m 2s |

These figures describe one successful run, not long-term performance.

## Running the pipeline

1. Fork or clone this repository.
2. Create a private Amazon ECR repository and set its name as `ECR_REPOSITORY` in the workflow file.
3. Create an IAM identity with permission to push to that repository.
4. In GitHub, add these under **Settings → Secrets and variables → Actions**, or in the `production` environment:

| Name | Type | Value |
| --- | --- | --- |
| `AWS_ACCESS_KEY` | Secret | IAM access key ID |
| `AWS_SECRET_ACCESS_KEY` | Secret | IAM secret access key |
| `AWS_REGION` | Variable | Region of the ECR repository |

5. Push to `main`, then check the **Actions** tab and the image tag in ECR.

Do not commit access keys, tokens or private keys.

## Scope and future improvements

The pipeline ends when the image is published to ECR. It does not deploy the application. Possible next steps:

- Deploy the image to Amazon ECS.
- Replace long-lived AWS keys with GitHub OIDC.
- Fail the pipeline on high or critical Trivy findings, and scan the built image too.
- Set the Java version explicitly with `actions/setup-java`, matching the Docker build.
- Add coverage reporting and a code quality gate.

## Acknowledgements

The Java application is an existing sample project, and credit for it belongs to its original authors. The focus of this repository is the pipeline and containerization.
