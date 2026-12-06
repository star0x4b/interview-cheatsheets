# GitLab CI/CD Interview Cheatsheet (Staff DevOps/SRE — Detailed)

This sheet explains GitLab Continuous Integration and Continuous Delivery (CI/CD) for a Staff DevOps or Site Reliability Engineering (SRE) interview. It covers concepts, syntax, runners, security, release reliability, and common interview questions. Hard terms are explained in the glossary at the end.

**Contents:** [1. What GitLab CI/CD Is](#1-what-gitlab-cicd-is) · [2. Architecture](#2-architecture) · [3. The `.gitlab-ci.yml` File](#3-the-gitlab-ciyml-file) · [4. Stages, Jobs, and the DAG](#4-stages-jobs-and-the-dag) · [5. Conditional Execution](#5-rules-only-when--conditional-execution) · [6. Variables](#6-variables) · [7. Artifacts and Cache](#7-artifacts-and-cache) · [8. Reusing Configuration](#8-reusing-configuration--extends-reference-include-anchors) · [9. Common Patterns](#9-common-patterns) · [10. Environments & Deployments](#10-environments--deployments) · [11. Pipeline Speed](#11-caching-performance-and-pipeline-speed) · [12. Runners — Operations](#12-runners--operations) · [13. Security](#13-security) · [14. Common Failure Modes](#14-common-failure-modes) · [15. Operational Best Practices](#15-operational-best-practices) · [16. Release Reliability and Developer Experience](#16-release-reliability-and-developer-experience) · [17. Interview Questions](#17-interview-questions-staff-level) · [18. Glossary](#18-glossary)

---

## 1. What GitLab CI/CD Is

**GitLab CI/CD is the pipeline engine that is built into GitLab.** You define pipelines in a YAML file (`.gitlab-ci.yml`) in your repository. GitLab reads the file on a push, a merge request (MR), or a schedule. Then it creates a pipeline and sends its jobs to **runners**, which run them.

### The core mental model
A pipeline is a set of stages. Each stage holds jobs. Stages run one after the other, and the jobs in a stage run in parallel.

```
Developer pushes commit
    ↓
GitLab reads .gitlab-ci.yml in the repo
    ↓
Generates a Pipeline (collection of Stages)
    ↓
Each Stage contains Jobs that run in parallel
    ↓
Stages run sequentially (stage 1 finishes → stage 2 starts)
    ↓
Jobs execute on Runners (your machines or shared SaaS)
    ↓
Artifacts/reports/cache flow between jobs
```

### Why it is popular
- **It is part of GitLab.** You do not connect a separate system. Issues, MRs, the registry, packages, security scans and deployments are all in one user interface (UI).
- **It uses only YAML.** YAML is much simpler than the Groovy domain-specific language (DSL) of Jenkins.
- **Auto DevOps.** GitLab can create a working pipeline for common stacks with no configuration.
- **Built-in concepts:** per-MR pipelines, environments, deployment tracking and review apps. You do not need plugins for them.

### Comparison with other tools
| | GitLab CI | GitHub Actions | Jenkins | ArgoCD |
|---|---|---|---|---|
| **Type** | CI/CD inside GitLab | CI/CD inside GitHub | General automation | GitOps CD only |
| **DSL** | YAML | YAML | Groovy | YAML/CRDs |
| **Runners** | Self-hosted or SaaS | Self-hosted or SaaS | Agents | N/A |
| **Strength** | All-in-one DevOps platform | Marketplace, GitHub-native | Plugin flexibility | K8s-native CD |
| **Weakness** | Must be on GitLab | GitHub only | High operations work | CI not in scope |

SaaS means Software as a Service (hosted by the vendor). K8s means Kubernetes. CRDs are Kubernetes Custom Resource Definitions.

---

## 2. Architecture

GitLab stores the pipeline configuration and coordinates the work. Runners do the actual work. You must know this split to route jobs, scale CI and keep secrets safe.

### Components
```
┌──────────────────────────────────────────────────┐
│ GitLab (SaaS gitlab.com or self-hosted)          │
│   - Stores .gitlab-ci.yml                        │
│   - Generates pipelines                          │
│   - Coordinates jobs                             │
│   - Stores artifacts, logs, caches               │
│   - Web UI / API                                 │
└─────────────────┬────────────────────────────────┘
                  │  HTTPS long poll (or webhook)
   ┌──────────────┼──────────────┬──────────────┐
   ▼              ▼              ▼              ▼
┌────────┐    ┌────────┐    ┌──────────┐   ┌──────────┐
│Runner 1│    │Runner 2│    │K8s Runner│   │Shared    │
│Shell   │    │Docker  │    │(spawns   │   │Runners   │
│        │    │        │    │ pods)    │   │(SaaS)    │
└────────┘    └────────┘    └──────────┘   └──────────┘
```

### Runners
A **runner** is a process (the `gitlab-runner` binary). It polls GitLab for jobs and runs them. Each runner has an **executor**. The executor decides how the job runs:

| Executor | What it does |
|---|---|
| **shell** | Runs commands directly on the runner host. Simple, but jobs leave files and changes on the host. |
| **docker** | Runs each job in a new Docker container. This is the most common executor. |
| **docker+machine** | Creates virtual machines (VMs) on demand. Legacy auto-scaling on AWS. GitLab now recommends the newer autoscaler executors (for example `docker-autoscaler`). |
| **kubernetes** | Starts one K8s pod per job. Modern auto-scaling. |
| **ssh** | Connects to a remote machine over SSH and runs commands there. |
| **virtualbox / parallels / custom** | VMs, or your own executor logic. |

### Runner scopes
- **Shared** (instance runners): all projects in the GitLab instance can use them. GitLab.com has shared runners for Linux, macOS and Windows. GitLab measures their use in CI minutes.
- **Group**: projects in one group can use them.
- **Project**: one project uses them.

### Tags
Runners have **tags** (`linux`, `docker`, `gpu`, `prod-deploy`). A job lists the tags it needs with `tags:`. Only a runner with those tags can take the job. **Use tags to send jobs to specific runner pools.**

### Self-hosted vs SaaS
- **gitlab.com** includes shared runners. They are fast for small projects. GitLab measures the minutes you use.
- **Self-hosted GitLab** (on premises or self-managed): you also run your own runners.
- Large companies often use self-hosted runners even with gitlab.com. The reasons are cost, security (no shared infrastructure), special hardware (GPU, ARM), and access to private resources in their Virtual Private Cloud (VPC).

---

## 3. The `.gitlab-ci.yml` File

This file is the center of GitLab CI. It is in the **repository root**. It defines the pipelines in YAML.

### Minimal pipeline
```yaml
stages:
  - build
  - test
  - deploy

build-app:
  stage: build
  script:
    - echo "Building..."
    - make build

run-tests:
  stage: test
  script:
    - make test

deploy-prod:
  stage: deploy
  script:
    - ./deploy.sh
  only:
    - main
```

### How it runs
1. GitLab reads the file and validates it.
2. GitLab creates a **pipeline** with the stages `build`, `test` and `deploy`.
3. `build-app` runs first. It is the only job in `build`.
4. When it succeeds, `run-tests` runs.
5. When that succeeds, `deploy-prod` runs, **but only on the `main` branch**.
6. If a job fails, the later stages do not run (unless you change this).

### Anatomy of a job
A **job** is a named YAML block at the top level, next to `stages:`, `default:` and other reserved keys. GitLab reserves only a small set of top-level keys. It treats all other top-level keys as job names.

```yaml
my-job:
  stage: test                    # Which stage; defaults to 'test'
  image: node:20                 # Container to run in (Docker executor)
  tags: [linux, docker]          # Match runners with these tags
  before_script:
    - npm ci                     # Runs before script
  script:
    - npm test                   # Required — main commands
  after_script:
    - echo "Cleanup"             # Runs after, even on failure (but separate shell context)
  variables:
    NODE_ENV: test
  artifacts:
    paths:
      - coverage/
    reports:
      junit: junit.xml
    expire_in: 1 week
  cache:
    key: $CI_COMMIT_REF_SLUG
    paths:
      - node_modules/
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
    - if: $CI_COMMIT_BRANCH == 'main'
  retry: 2
  timeout: 30 minutes
  needs:
    - build-app                  # DAG dependency (skips stage ordering)
  environment:
    name: staging
    url: https://staging.example.com
```

---

## 4. Stages, Jobs, and the DAG

Stages give a simple order to a pipeline. A Directed Acyclic Graph (DAG) of job dependencies gives a faster order. Use the DAG when stages make jobs wait without a reason.

### Stages — the default model
By default, **stages run one after the other**. All jobs in a stage run in parallel. Then the next stage starts.

```yaml
stages: [build, test, deploy]

# These two run in parallel during the 'test' stage
unit-tests:
  stage: test
  script: [make unit-test]

integration-tests:
  stage: test
  script: [make integration-test]
```

If `unit-tests` fails, `integration-tests` still finishes, because they are in the same stage. But `deploy` does not start.

### `needs:` — DAG pipelines (faster)
Stages are strict gates, so jobs can wait for no reason. `needs:` sets **direct dependencies** between jobs. A job starts as soon as the jobs it needs finish, even before its stage starts.

```yaml
build-frontend:
  stage: build
  script: [npm run build]

build-backend:
  stage: build
  script: [go build]

test-frontend:
  stage: test
  needs: [build-frontend]        # Starts as soon as build-frontend done
  script: [npm test]

test-backend:
  stage: test
  needs: [build-backend]
  script: [go test ./...]

deploy:
  stage: deploy
  needs: [test-frontend, test-backend]
  script: [./deploy.sh]
```

Without `needs:`, `deploy` waits for the full `test` stage. With `needs:`, the dependency graph is exact, so the pipeline is faster.

### `needs:` with artifacts
By default, `needs:` also downloads the artifacts of the job it needs. To stop this, set `artifacts: false`:
```yaml
test-frontend:
  needs:
    - job: build-frontend
      artifacts: true            # default
    - job: lint                  # don't pull lint's artifacts
      artifacts: false
```

---

## 5. `rules:`, `only:`, `when:` — Conditional Execution

These keywords decide if a job runs. Many people configure them incorrectly. Errors here cause missing deploys or duplicate pipelines.

### `rules:` (modern, use this)
GitLab checks the entries from top to bottom. **The first match wins.** The matching entry can set `when:` (default `on_success`).

```yaml
deploy-prod:
  script: [./deploy.sh]
  rules:
    - if: $CI_COMMIT_TAG                            # Run on tags
      when: on_success
    - if: $CI_COMMIT_BRANCH == "main"               # Run on main
      when: manual                                  # But require a click
      allow_failure: false
    - when: never                                   # Otherwise don't run
```

Common conditions:
```yaml
rules:
  - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  - if: $CI_PIPELINE_SOURCE == "schedule"
  - if: $CI_PIPELINE_SOURCE == "push"
  - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/        # Semver tags
  - changes: [src/**/*.go]                          # Only if these files changed
  - exists: [Dockerfile]                            # Only if file exists
```

### `when:` values
- `on_success` (default): run if all earlier stages succeeded.
- `on_failure`: run only if an earlier job failed. Use it for cleanup tasks.
- `always`: run in all cases.
- `manual`: wait until a person clicks a button in the UI.
- `delayed` with `start_in: 30 minutes`: run after a delay.
- `never`: do not run.

### `only:` / `except:` (legacy — do not use in new pipelines)
```yaml
job:
  only: [main, develop]          # branches/tags
  except: [/^wip-.*/]            # regex
```
This syntax still works. But `rules:` can do more, and the GitLab documentation recommends it. Do not use both in the same job.

### Common mistake — workflow rules vs job rules
`workflow:rules:` controls **if the whole pipeline runs**. Job `rules:` control if one job runs in a pipeline.

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - when: never                 # No pipeline at all otherwise
```

Example: you push to a feature branch that has an open MR. Without a workflow rule, GitLab creates **two pipelines**: a branch pipeline and an MR pipeline. Workflow rules prevent these duplicate pipelines.

---

## 6. Variables

Variables pass settings and secrets into jobs. You must know where a value comes from, and which source wins.

### Sources (in order of precedence, highest first)
1. **Trigger / API** variables that you pass to the pipeline.
2. **Project** CI/CD variables (Settings → CI/CD → Variables).
3. **Group** variables.
4. **Instance** variables (admin only).
5. The **`.gitlab-ci.yml`** `variables:` block.
6. **Predefined variables** (GitLab always sets them).

### Common predefined variables
| Variable | Meaning |
|---|---|
| `CI_PROJECT_PATH` | `group/project` |
| `CI_PROJECT_DIR` | Workspace path on the runner |
| `CI_COMMIT_SHA` | Full commit SHA |
| `CI_COMMIT_SHORT_SHA` | First 8 characters |
| `CI_COMMIT_REF_NAME` | Branch or tag name |
| `CI_COMMIT_REF_SLUG` | Lowercase and URL-safe. Good for image tags and K8s names. |
| `CI_COMMIT_BRANCH` | Branch name (empty for tags and MR pipelines) |
| `CI_COMMIT_TAG` | Tag name (empty in other cases) |
| `CI_PIPELINE_SOURCE` | `push`, `merge_request_event`, `schedule`, `api`, `web`, `trigger`, `parent_pipeline` |
| `CI_PIPELINE_ID` / `CI_PIPELINE_IID` | Global / project-internal pipeline IDs |
| `CI_JOB_ID` / `CI_JOB_TOKEN` | Job ID and authentication token |
| `CI_REGISTRY` / `CI_REGISTRY_IMAGE` | Built-in registry of the project |
| `CI_REGISTRY_USER` / `CI_REGISTRY_PASSWORD` | Credentials for the project registry. GitLab adds them automatically. |
| `CI_MERGE_REQUEST_IID` | MR number (in MR pipelines) |
| `CI_DEFAULT_BRANCH` | Default branch of the repository (usually `main`) |
| `GITLAB_USER_LOGIN` / `GITLAB_USER_EMAIL` | The user who started the pipeline |

### Defining variables in `.gitlab-ci.yml`
```yaml
variables:
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
  AWS_REGION: us-east-1

build:
  variables:                     # Job-level overrides
    IMAGE_TAG: $CI_REGISTRY_IMAGE:dev
  script:
    - docker build -t $IMAGE_TAG .
```

### UI-defined variables — important flags
In Settings → CI/CD → Variables:

- **Protected**: GitLab gives the variable only to jobs on **protected branches or tags** (for example `main`, `release/*`). This keeps production credentials away from feature branches.
- **Masked**: GitLab hides the value in job logs. The value must meet length and character rules.
- **File**: the variable holds a path to a file that contains the secret. Use it for kubeconfigs and GCP keys.
- **Expanded** vs **Raw**: this sets if GitLab expands `$X` references inside the value.
- **Environment scope**: the variable is available only in some environments (`production`, `staging/*`).

**Set both "Protected" and "Masked"** for production secrets. Without "Protected", an attacker can push to a feature branch and steal (exfiltrate) the secrets.

---

## 7. Artifacts and Cache

Artifacts and cache look similar, but they solve different problems. Artifacts move results between jobs. Cache makes repeated jobs faster.

### Artifacts — job outputs for later jobs
```yaml
build:
  script: [make build]
  artifacts:
    paths:
      - dist/
      - build.log
    name: "build-$CI_COMMIT_SHORT_SHA"
    expire_in: 1 week
    when: always                 # Even on failure (great for debug logs)
    reports:
      junit: junit.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
      sast: gl-sast-report.json
      dependency_scanning: gl-dependency-scanning-report.json
```

- The runner uploads them to GitLab after the job.
- Jobs in **later stages** download them automatically (or through `needs:`).
- You can see and download them in the GitLab UI.
- **`reports:`** turns files into UI features: test reports, coverage badges, and Static Application Security Testing (SAST) findings.

### Cache — faster dependency installs
```yaml
default:
  cache:
    key:
      files: [package-lock.json] # Cache key invalidates when this file changes
    paths:
      - node_modules/
    policy: pull-push            # pull, push, or pull-push (default)
```

- The runner keeps the cache locally, or in S3 if you configure a distributed cache.
- The job downloads the cache before the script and uploads it after the script.
- **The cache is not guaranteed.** Your script must still work if the cache is missing.
- Use it for `node_modules`, `~/.m2/repository`, `~/.cache/pip`, `.gradle/`, `vendor/`.

### Artifacts vs cache
| | Artifacts | Cache |
|---|---|---|
| **Purpose** | Pass results between jobs / store output | Make repeated runs faster |
| **Reliability** | Guaranteed | Best-effort |
| **Storage** | GitLab object storage | Runner-local or distributed |
| **Versioned** | Per pipeline | Per cache key |
| **Visible to user** | Yes (downloadable) | No |
| **Use for** | Build outputs, test reports, deploy bundles | `node_modules`, package caches |

### Distributed cache for K8s/auto-scaled runners
Ephemeral runners (runners that exist for one job only) lose their local cache between jobs. Store the cache in S3 (or an S3-compatible store) so that all runners share it:
```toml
# config.toml on the runner
[runners.cache]
  Type = "s3"
  Path = "cache"
  Shared = true
  [runners.cache.s3]
    ServerAddress = "s3.amazonaws.com"
    BucketName = "my-runner-cache"
    BucketLocation = "us-east-1"
```

---

## 8. Reusing Configuration — `extends`, `!reference`, `include`, anchors

Large pipelines repeat the same settings many times. GitLab has four ways to remove this duplication.

### `extends:` — inherit from a template job
```yaml
.test-template:
  image: node:20
  before_script:
    - npm ci
  artifacts:
    reports:
      junit: junit.xml

unit-tests:
  extends: .test-template
  script: [npm run test:unit]

integration-tests:
  extends: .test-template
  script: [npm run test:int]
```

The leading `.` makes `.test-template` a **hidden job**. It does not run alone. It is only a base for `extends`.

### `!reference` — reuse fragments
```yaml
.script-fragments:
  setup-aws: &setup
    - aws configure set region us-east-1
    - aws sts get-caller-identity

deploy:
  before_script:
    - !reference [.script-fragments, setup-aws]
  script: [./deploy.sh]
```
It is more flexible than `extends`, because you can combine fragments from different places.

### YAML anchors (`&` and `*`)
Anchors are a standard YAML feature. They work, but they are hard to read in large files. Use `extends` in most cases.
```yaml
.template: &template
  before_script:
    - echo "setup"

job:
  <<: *template
  script: [run]
```

### `include:` — split configuration across files and repositories
This is the most important reuse feature for large organizations.

```yaml
include:
  - local: .gitlab/ci/build.yml             # Same repo
  - project: 'platform/ci-templates'         # Another GitLab project
    ref: v1.4.0
    file: '/templates/python.yml'
  - remote: 'https://example.com/ci.yml'    # Remote URL
  - template: 'Security/SAST.gitlab-ci.yml' # Built-in GitLab templates
  - component: gitlab.com/components/build@1.0  # CI/CD Components (newer)
```

A common pattern is a central **`ci-templates` repo** (repository) with reusable jobs. Every project includes it. It is like Jenkins Shared Libraries, but for YAML.

### CI/CD Components (the modern reusable unit)
GitLab 16.6+ has **CI/CD Components**. A component is a reusable pipeline unit with a version, inputs and a namespace. You publish it to the CI/CD Catalog. (The Catalog became generally available in GitLab 17.0.)
```yaml
include:
  - component: gitlab.com/my-org/build-images/docker-build@1.2.0
    inputs:
      image: my-app
      registry: $CI_REGISTRY
```
Components are better than plain `include`, because they have inputs, versions, and a catalog in the UI.

---

## 9. Common Patterns

These are the pipeline patterns that interviewers ask about most often. Each one solves a common build or deploy task.

### Build and push a Docker image (Kaniko — rootless)
```yaml
build-image:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.21.0-debug
    entrypoint: [""]
  script:
    - mkdir -p /kaniko/.docker
    - echo "{\"auths\":{\"$CI_REGISTRY\":{\"auth\":\"$(echo -n $CI_REGISTRY_USER:$CI_REGISTRY_PASSWORD | base64)\"}}}" > /kaniko/.docker/config.json
    - >
      /kaniko/executor
      --context $CI_PROJECT_DIR
      --dockerfile $CI_PROJECT_DIR/Dockerfile
      --destination $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
      --destination $CI_REGISTRY_IMAGE:latest
```
Kaniko avoids the security problems of Docker-in-Docker (DinD). It needs no privileged container and no host socket mount.

**Note:** Google archived the upstream Kaniko project in June 2025. Community forks (for example, Chainguard) continue it. Also consider Buildah or rootless BuildKit.

### Build and push with DinD (Docker-in-Docker)
```yaml
build-image:
  image: docker:24
  services:
    - docker:24-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
```
This is simpler. But the runner needs `privileged = true`, which is a security risk.

### Multi-environment deploy with manual gates
```yaml
deploy-staging:
  stage: deploy
  script: [./deploy.sh staging]
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

deploy-prod:
  stage: deploy
  script: [./deploy.sh prod]
  environment:
    name: production
    url: https://example.com
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
      when: manual                # Pause for approval click
  needs: [deploy-staging]
```

### Review apps (one environment per MR)
```yaml
review:
  stage: deploy
  script: [./deploy-review.sh $CI_COMMIT_REF_SLUG]
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_COMMIT_REF_SLUG.review.example.com
    on_stop: stop-review          # Job to run when env is stopped
    auto_stop_in: 1 week
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

stop-review:
  stage: deploy
  script: [./deploy-review.sh $CI_COMMIT_REF_SLUG --destroy]
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
  when: manual
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```
Each MR gets its own environment. GitLab removes it after one week, or when the MR closes.

### Parallel matrix
```yaml
test:
  parallel:
    matrix:
      - OS: [ubuntu, alpine]
        NODE: ['18', '20', '22']
  image: node:$NODE-$OS
  script: [npm test]
```
This creates 6 jobs (`ubuntu+18`, `ubuntu+20`, ..., `alpine+22`).

### Multi-project pipelines (start a pipeline in another repository)
```yaml
trigger-deploy:
  stage: deploy
  trigger:
    project: my-group/deployer
    branch: main
    strategy: depend              # Wait for downstream pipeline status
```

### Parent-child pipelines (split a very large pipeline)
```yaml
generate-children:
  stage: build
  script:
    - ./generate-pipeline.sh > generated.yml
  artifacts:
    paths: [generated.yml]

trigger-children:
  stage: test
  needs: [generate-children]
  trigger:
    include:
      - artifact: generated.yml
        job: generate-children
    strategy: depend
```
Use this for **dynamic pipelines**. A script creates jobs based on what changed, for example per-service pipelines in a monorepo.

---

## 10. Environments & Deployments

An **environment** is a named deploy target, such as `staging` or `production`. A deploy job declares which environment it deploys to. GitLab then tracks what runs where.

```yaml
deploy-prod:
  script: [./deploy.sh prod]
  environment:
    name: production
    url: https://example.com
    deployment_tier: production   # production / staging / testing / development / other
```

The Operate → Environments page (older UI: Operations → Environments) shows:
- The last deployed commit for each environment.
- The deploy history.
- A **Rollback** button. It runs the earlier deploy job again.
- A **Stop** button. It runs the `on_stop` job.

**Environment scope** also controls variables. A variable with the `production` scope is not available to a `staging` deploy job. This is important to keep production credentials separate.

### Protected environments
Go to Settings → CI/CD → Protected environments. Restrict who can deploy to an environment. For example, only the SRE group can deploy to `production`.

---

## 11. Caching, Performance, and Pipeline Speed

Slow pipelines waste runner money and developer time. Most delays come from a small set of causes.

### Causes of slow pipelines
- **Stages that run one after the other when a DAG is possible.** Fix: use `needs:`.
- **Large artifacts uploaded between all stages.** Fix: upload only what later jobs need.
- **No cache for dependency installs.** Each job runs `npm ci` from the start.
- **Large base images pulled for each job.** Fix: build a base image with the dependencies and cache it. Or use runners with an image cache.
- **All tests in one job.** Fix: use a `parallel:` matrix.
- **Full git history cloned.** Fix: set `GIT_DEPTH: 1` for shallow clones. The default is already shallow, but check it.

### Pipeline speed settings
```yaml
variables:
  GIT_DEPTH: 10
  GIT_STRATEGY: fetch              # fetch (default), clone, none
  GIT_SUBMODULE_STRATEGY: recursive

default:
  interruptible: true              # Cancel old pipelines when new one starts on same ref
```

`interruptible: true` is very useful on branches with many pushes. GitLab cancels old pipelines that a newer commit replaces, so no compute is wasted.

### `resource_group:` — run jobs one at a time
Many pipelines can deploy to the same environment at the same time. To prevent this, use a resource group:
```yaml
deploy-prod:
  resource_group: production
```
Only one job per `resource_group` runs at a time, across all pipelines. This prevents deploy race conditions.

---

## 12. Runners — Operations

You must install, configure and scale your own runners when you self-host them. These settings control capacity, security and network access.

### Installing a runner (on a Linux host)
```bash
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | bash
apt install gitlab-runner
gitlab-runner register \
  --url https://gitlab.example.com/ \
  --registration-token $TOKEN \
  --executor docker \
  --docker-image alpine:latest \
  --description "linux-docker-1" \
  --tag-list "linux,docker"
```

Modern GitLab uses **runner authentication tokens**. Registration tokens are deprecated. The steps are:
1. Create the runner in the UI.
2. Copy the runner authentication token.
3. Register the runner process with that token.

### Runner config — `/etc/gitlab-runner/config.toml`
```toml
concurrent = 10                   # Max parallel jobs across all runners on this host
check_interval = 0

[[runners]]
  name = "linux-docker-1"
  url = "https://gitlab.example.com/"
  token = "..."
  executor = "docker"
  [runners.docker]
    image = "alpine:latest"
    privileged = false           # true only if DinD is required
    volumes = ["/cache"]
  [runners.cache]
    Type = "s3"
    Shared = true
    [runners.cache.s3]
      BucketName = "ci-cache"
```

### Kubernetes runner — the cloud-native default
This runner runs in Kubernetes with executor = `kubernetes`. Each job starts a pod. The pod runs the job and then stops. Install it with the `gitlab-runner` Helm chart from gitlab.com.

```yaml
# values.yaml
gitlabUrl: https://gitlab.example.com/
runnerRegistrationToken: ""
runnerToken: ""
concurrent: 50
runners:
  config: |
    [[runners]]
      [runners.kubernetes]
        namespace = "gitlab-runners"
        privileged = false
        cpu_request = "200m"
        memory_request = "256Mi"
        service_account = "gitlab-runner"
      [runners.cache]
        Type = "s3"
        Shared = true
```

### Auto-scaling
- The **K8s executor** scales automatically. Each job is a pod, and the Cluster Autoscaler or Karpenter adds nodes.
- The **docker+machine executor** (legacy) creates VMs on demand.
- The **Custom executor** uses your own provisioning logic for special cases.

### Runner location is important
- A runner inside your VPC can reach private resources (Amazon RDS databases, the Amazon EKS API, internal registries).
- Shared runners on gitlab.com cannot reach them. For these workflows, you need a Virtual Private Network (VPN) or self-hosted runners.
- This is a common reason to use self-hosted runners with SaaS GitLab.

---

## 13. Security

A CI system has access to source code, credentials and production. An attacker who controls a pipeline can often control production. These controls limit that risk.

### `CI_JOB_TOKEN` — automatic authentication
GitLab gives every job a `CI_JOB_TOKEN` environment variable. It is valid while the job runs. It can:
- Authenticate to the **project container registry** (read/write).
- Authenticate to the **package registry**.
- Start downstream pipelines (with configuration).
- Call some GitLab API endpoints (with allowlist configuration).

Do not give this token to untrusted scripts. It has real permissions.

### Protected branches and tags
Go to Settings → Repository → Protected branches/tags. Select which branches and tags are protected. Use them with **protected variables**. Then production secrets go only to builds on protected branches.

### Masked variables
GitLab shows a masked value as `[MASKED]` in logs. Rules for the value:
- Minimum 8 characters.
- One line only.
- A limited set of characters (older versions allowed no special characters; newer versions allow more).

**Masking has a limit.** `echo $SECRET | base64` prints an encoded form that GitLab does not mask. Do not change the format of secrets in the shell.

### Secret detection — built-in
GitLab can scan code for secrets at push time and in pipelines:
```yaml
include:
  - template: Security/Secret-Detection.gitlab-ci.yml
```

### Other built-in security templates
- `Security/SAST.gitlab-ci.yml`: static analysis of source code.
- `Security/Dependency-Scanning.gitlab-ci.yml`: dependencies with known vulnerabilities.
- `Security/Container-Scanning.gitlab-ci.yml`: scans images for CVEs (Common Vulnerabilities and Exposures).
- `Security/DAST.gitlab-ci.yml`: Dynamic Application Security Testing (tests the running app).
- `Security/License-Scanning.gitlab-ci.yml`: license compliance. **Note:** GitLab removed legacy License Compliance scanning in 16.3. Current versions do not ship this template. License scanning now runs as part of Dependency Scanning.

These templates create `reports:` artifacts. GitLab shows the results in the MR widget.

### Untrusted MRs from forks
A person can open an MR from a fork with a harmful `.gitlab-ci.yml`. Use these controls:
- "Run pipelines for fork merge requests" in the parent project is **off by default**.
- If a project needs it, remember that protected variables are not given to forks.
- Run untrusted MR pipelines on a **dedicated runner pool** with no production access.
- Do not put production credentials in variables with `protected: false`.

### OIDC for cloud — the modern authentication pattern
Do not keep long-lived AWS keys in CI variables. Use **the OpenID Connect (OIDC) provider of GitLab** (`https://gitlab.com` or your self-hosted instance). Configure it as a federated identity provider in AWS, GCP, Azure or Vault.

```yaml
deploy:
  id_tokens:
    AWS_ID_TOKEN:
      aud: https://gitlab.example.com
  script:
    - >
      aws sts assume-role-with-web-identity
      --role-arn arn:aws:iam::123:role/GitLabDeploy
      --role-session-name gitlab-$CI_JOB_ID
      --web-identity-token "$AWS_ID_TOKEN"
      --duration-seconds 3600 > creds.json
```

GitHub Actions has the same OIDC pattern. It removes static credentials. Interviewers at Staff level often expect this answer to CI security questions.

---

## 14. Common Failure Modes

This table lists frequent pipeline problems. Use it to find the cause quickly in a debugging question.

| Symptom | Likely cause | Fix |
|---|---|---|
| `This job is stuck because there are no active runners` | No runner has the matching tags | Check the tags. Add a runner. Check that the runner is online. |
| Job runs forever | No `timeout`; a missing input makes the job hang | Add `timeout: 30 minutes` |
| Cache is never used (no cache hit) | Cache key changes on each run; runners do not share the cache | Use a stable key. Use an S3 distributed cache. |
| Artifacts missing in next stage | Job is in the same stage; or `artifacts: false` in `needs:` | Move the dependent job to a later stage, or fix `needs:` |
| Pipeline runs twice on MR | Branch pipeline + MR pipeline | Add `workflow:rules:` to remove duplicates |
| `ERROR: Job failed: exit code 1` with no detail | The script fails silently | Add `set -euo pipefail` at the top of the script |
| Variable empty in some jobs | "Protected" flag, environment scope, or fork MR | Check the variable settings. Remove "Protected" only if it is safe. |
| DinD job fails | Runner not privileged; missing certificate config | Set `privileged=true`. Configure `DOCKER_TLS_CERTDIR`. |
| K8s runner pod stuck | RBAC (Role-Based Access Control), image pull, node pressure | Run `kubectl describe pod` |
| Pipeline does not start on push | `workflow:rules:` excludes it; syntax error in `.gitlab-ci.yml` | Use CI Lint or the Validate tab (Build → Pipeline editor) |
| Tests pass locally, fail in CI | Different image, old cache, different environment variables | Use the same image locally. Clear the cache. |

### Debugging tools
- **CI Lint**: checks the `.gitlab-ci.yml` syntax and shows the resolved jobs. It is in the UI.
- **Pipeline Editor**: an editor that checks syntax as you type and shows the jobs it creates.
- **Job retry**: runs one job again, not the full pipeline.
- **Debug logging**: set `CI_DEBUG_TRACE: "true"`. **Warning:** it prints all variables, including secrets. Set `CI_DEBUG_SERVICES: "true"` to debug service containers.

---

## 15. Operational Best Practices

These rules give fast, safe and easy-to-maintain pipelines. Interviewers often ask for a list like this.

1. **Use `rules:`, not `only:`/`except:`.** The documentation recommends it.
2. **Add `workflow:rules:`** to prevent duplicate pipelines on MRs.
3. **Use `needs:` for DAG pipelines.** This makes the total pipeline time much shorter.
4. **Set `interruptible: true`** on dev and feature pipelines. Do not set it for production deploys.
5. **Set `resource_group:`** on deploy jobs to prevent race conditions.
6. **Use a distributed cache (S3)** for ephemeral runners.
7. **Use protected and masked variables** for secrets. **OIDC** is better.
8. **Use CI/CD Components or `include:` from a central template repository.** Do not copy configuration between repositories.
9. **Create one environment per MR** (review apps) for real reviews.
10. **Pin the versions of runner images and CI templates.** Do not use `latest`.
11. **Separate runner pools by trust level.** Use trusted runners with credentials for production deploys. Use untrusted runners for fork MR builds.
12. **Monitor runner health.** Use the Prometheus exporter. Alert on offline runners and long queues.
13. **Let only maintainers create project-level variables.** Developers must not add unmasked variables.

---

## 16. Release Reliability and Developer Experience

Release reliability means that deploys rarely fail, and you recover fast when they do. Developer experience means fast and clear feedback from the pipeline. Measure both, and improve them in small steps.

### Deployment strategies
| Strategy | How it works | Rollback |
|---|---|---|
| **Rolling** | Replace instances in small batches (the K8s Deployment default). | Roll back the batches; old and new versions run together for a short time. |
| **Blue-green** | Run two full environments. Switch all traffic from blue (old) to green (new). | Switch traffic back to blue. Fast, but it doubles capacity. |
| **Canary** | Send a small share of traffic (for example 5%) to the new version. Increase it if metrics stay healthy. | Send all traffic back to the old version. Smallest blast radius. |

### Rollback
- Use the **Rollback** button on the environment page (section 10). It runs the earlier deploy job again.
- Deploy immutable images tagged with `CI_COMMIT_SHORT_SHA`. Then a rollback is a redeploy of a known image.
- Make database migrations backward-compatible (expand, then contract). Otherwise the old code can fail after a rollback.
- Use feature flags to turn off a feature without a redeploy.
- Stop a canary automatically when error rate or latency goes above a threshold.

### DORA metrics
DevOps Research and Assessment (DORA) defined four metrics for delivery performance. GitLab shows them in its analytics pages.

| Metric | What it measures |
|---|---|
| **Deployment frequency** | How often you deploy to production. |
| **Lead time for changes** | Time from commit to running in production. |
| **Change failure rate** | Percentage of deploys that cause a failure in production. |
| **Time to restore service** | Time to recover from a failure in production. |

### Faster pipelines for developers
- Give the first result fast: run lint and unit tests first, and put slow tests later with `needs:`.
- Run only what changed: `rules:changes:` or parent-child pipelines in a monorepo.
- Use cache, small base images, `parallel:` and `interruptible: true` (section 11).
- Remove flaky tests or quarantine them. A flaky test makes developers ignore failed pipelines.
- Track pipeline duration and failure rate, and set a target (for example, MR pipeline under 10 minutes).

---

## 17. Interview Questions (Staff Level)

These are common deep-dive questions with short model answers. Use them to practice clear, structured answers.

### "Walk me through what happens when a developer pushes to a feature branch with an open MR."
1. The developer runs `git push origin feature-x`.
2. GitLab receives the push and reads `.gitlab-ci.yml`.
3. **Without `workflow:rules:`**, GitLab creates two pipelines: a branch pipeline and an MR pipeline. This wastes resources.
4. **With correct `workflow:rules:`**, only the MR pipeline runs (`if: $CI_PIPELINE_SOURCE == "merge_request_event"`).
5. GitLab creates the pipeline, its stages and its jobs.
6. Each job goes into a queue. A runner with matching tags polls GitLab and takes it.
7. The runner gets the project and restores the cache. Then it runs `before_script`, `script` and `after_script` in sequence.
8. The runner uploads artifacts. GitLab reads the reports and updates the MR widget with test results, coverage and security scans.
9. The MR shows the pipeline status (passed or failed). If "Merge when pipeline succeeds" (now called auto-merge) is set, GitLab merges the MR when the pipeline passes.

### "How would you build and push a container image securely in GitLab CI?"
- Do not use Docker-in-Docker if possible. Use a rootless builder that needs no privileged container and no daemon. **Kaniko** was the usual answer, but upstream is archived (see section 9). Buildah and rootless BuildKit are alternatives.
- Use the built-in project registry (`$CI_REGISTRY_IMAGE`). Use the automatic `$CI_REGISTRY_USER`/`$CI_REGISTRY_PASSWORD` (or `$CI_JOB_TOKEN`). You need no long-lived credentials.
- For multi-architecture images, use BuildKit / Buildx with QEMU.
- Sign images with **cosign** (Sigstore). Use GitLab OIDC for keyless signing. This is the modern pattern for Supply-chain Levels for Software Artifacts (SLSA).

### "How do you avoid storing AWS credentials in CI variables?"
- Use **GitLab OIDC with an AWS Identity and Access Management (IAM) role and web identity federation.**
- Steps:
  1. Configure GitLab as an OIDC provider in AWS IAM.
  2. Create a role. Its trust policy checks the `sub` claim of the OIDC token (for example `project_path:my-group/my-app:ref_type:branch:ref:main`).
  3. In the CI job, request an `id_token`. Exchange it for AWS credentials with `sts:AssumeRoleWithWebIdentity`.
- The same pattern works for GCP (Workload Identity Federation) and Azure (federated credentials).
- The trust policy can be very narrow: only the main branch, only one environment, only protected refs.

### "Compare GitLab CI to Jenkins."
- **GitLab CI**: YAML in the repository, and full integration with GitLab (issues, MRs, registry, environments). Runners are simpler than Jenkins agents. There are no plugin conflicts.
- **Jenkins**: Groovy DSL, very flexible, a large plugin ecosystem. It connects to almost anything, but it needs much operations work.
- **GitLab is better** for new projects, an all-in-one DevOps platform, smaller teams, and organizations that already use GitLab.
- **Jenkins is better** for complex custom pipelines, non-GitLab repositories, regulated environments that need full control, and old build farms.
- Many companies have moved off Jenkins. Most moved to GitLab CI or GitHub Actions.

### "How do you scale GitLab CI to thousands of jobs/day?"
- Use **K8s runners** with the Cluster Autoscaler or Karpenter. Pods scale on demand.
- Use many runner pools with tags by purpose: `linux`, `windows`, `gpu`, `prod-deploy`, `fork-mr`.
- Use a **distributed cache (S3)** so the cache survives ephemeral runners.
- **Make pipelines efficient**: use `needs:`, `interruptible:`, a `parallel:` matrix, and parent-child pipelines for monorepos.
- Scaling a **self-hosted GitLab** server is a separate topic (Praefect for Gitaly high availability (HA), Redis HA, many PgBouncers, object storage for all data). For CI, runner pools are the main way to scale.

### "How do you handle a monorepo where you only want to test changed services?"
There are three approaches:

**Approach 1: `rules:changes:`.** It is simple but limited.
```yaml
test-service-a:
  rules:
    - changes: [services/a/**/*]
  script: [cd services/a && make test]
```
It works for small monorepos. But it does not follow transitive dependencies (services that depend on the changed service).

**Approach 2: Parent-child dynamic pipelines.** A job creates the child pipeline from the list of changes.
```yaml
generate:
  script: ./generate-pipeline.sh > child-pipeline.yml
  artifacts: { paths: [child-pipeline.yml] }

run-services:
  trigger:
    include:
      - artifact: child-pipeline.yml
        job: generate
    strategy: depend
```
The generation script uses `git diff` to find the changed services and the services that depend on them. Then it creates jobs only for those services.

**Approach 3: External tools** such as Bazel, Turborepo or Nx. They calculate the change graph. GitLab CI only runs the jobs that they select.

### "Tell me about a CI security issue you would worry about."
The main risks:
- **Fork MRs with production credentials.** Protected variables solve this if you use them correctly. Without them, anyone can fork the repository and push a harmful `.gitlab-ci.yml` to steal secrets.
- **Template supply chain.** An `include: remote:` from a URL that an attacker controls gives the attacker the full pipeline. Pin to specific refs, or use only reviewed templates.
- **`CI_JOB_TOKEN` permissions.** By default, it can read from the package and container registries of the project. Configure allowlists carefully if jobs call the GitLab API.
- **Runner escape.** A privileged Docker runner lets a job escape the container. Then the attacker controls the full host. Use Kaniko or other rootless builds, and K8s runners with `privileged: false`.
- **Cache poisoning.** A shared cache has no signature or check. Cache content from one branch can go to another branch. Use cache keys per branch to prevent this.

### "When would you NOT use GitLab CI?"
- The repository is on GitHub. Use GitHub Actions; moving code into GitLab is not worth the extra work.
- The pipeline needs are very small. A cron job with a script on a server is simpler.
- The toolchain is mostly outside GitLab. Jenkins can connect better to legacy systems.
- The company requires more than one vendor, so it does not want to depend fully on GitLab.

### "How do you make releases more reliable?"
- Deploy small changes often. Use canary or blue-green deploys, with an automatic stop on bad metrics.
- Make every rollback a redeploy of a known image, and keep migrations backward-compatible.
- Use `resource_group:`, protected environments and manual gates for production.
- Measure the four DORA metrics. Use change failure rate and time to restore service to find the next fix.

---

## 18. Glossary

- **Pipeline**: one run of the job graph from a `.gitlab-ci.yml`.
- **Stage**: a phase of a pipeline. Stages run one after the other.
- **Job**: one unit of work in a stage.
- **Runner**: an agent process that runs jobs.
- **Executor**: how a runner runs the job (shell, docker, k8s, and others).
- **Tag**: a label on a runner. GitLab uses it to send jobs to that runner.
- **Artifact**: a file that a job creates and uploads to GitLab.
- **Cache**: a best-effort store of dependencies that makes jobs faster.
- **Environment**: a named deploy target that GitLab tracks.
- **Review app**: a temporary environment for one MR.
- **Workflow rules**: control if GitLab creates a pipeline.
- **Job rules**: control if a job runs in a pipeline.
- **`needs:`**: a DAG dependency between jobs.
- **`extends:`**: inherit job configuration from a hidden template job.
- **`include:`**: add YAML from another file, project or URL.
- **CI/CD Components**: reusable pipeline units with versions and inputs.
- **Auto DevOps**: a default pipeline that GitLab creates for common stacks.
- **CI Lint**: the built-in validator for `.gitlab-ci.yml`.
- **`CI_JOB_TOKEN`**: a short-lived authentication token that GitLab gives to every job.
- **OIDC / `id_tokens:`**: OpenID Connect. Federated identity for cloud access without long-lived credentials.
- **Resource group**: makes jobs run one at a time across pipelines (for example, one production deploy at a time).
- **Interruptible**: GitLab cancels old pipelines when a new commit arrives.
- **DAG**: Directed Acyclic Graph. Jobs depend on other jobs, with no loops.
- **DinD**: Docker-in-Docker. A Docker daemon that runs inside a job container. It needs privileged mode.
- **Ephemeral runner**: a runner that exists for one job only, then is deleted.
- **Exfiltrate**: to copy secret data out of a system without permission.
- **Blast radius**: how many users or systems a failure affects.
- **Blue-green deploy**: two full environments; you switch traffic from the old one to the new one.
- **Canary deploy**: a new version gets a small share of traffic first.
- **DORA metrics**: four delivery metrics from DevOps Research and Assessment.
- **Flaky test**: a test that passes and fails on the same code.
- **Feature flag**: a setting that turns a feature on or off without a redeploy.
- **Monorepo**: one repository that holds the code of many services.
- **Rootless build**: a container image build that does not need root or privileged mode.
