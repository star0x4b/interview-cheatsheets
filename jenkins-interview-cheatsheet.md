# Jenkins Interview Cheatsheet (Staff DevOps/SRE — Detailed)

This sheet explains Jenkins for interview preparation. It gives more explanation than the other sheets, because it assumes less hands-on Jenkins experience. It starts with concepts, then gives details, then lists the questions that interviewers like. Terms are explained in the glossary at the end.

**Contents:** [1. What Jenkins is](#1-what-jenkins-is-and-why-it-exists) · [2. Architecture](#2-architecture) · [3. Job types](#3-job-types--the-hierarchy) · [4. The Jenkinsfile](#4-the-jenkinsfile--declarative-pipeline) · [5. Pipeline patterns](#5-common-pipeline-patterns) · [6. Shared Libraries](#6-shared-libraries-the-right-way-to-keep-pipelines-dry) · [7. Triggers](#7-triggers--when-pipelines-run) · [8. Credentials](#8-credentials--secrets) · [9. Plugins](#9-plugins--the-best-and-worst-part-of-jenkins) · [10. JCasC](#10-jcasc--configuration-as-code) · [11. Jenkins on Kubernetes](#11-jenkins-on-kubernetes-the-modern-deployment) · [12. Backup, DR, upgrades](#12-backup-dr-and-upgrades) · [13. Security](#13-security-essentials) · [14. Failure modes](#14-common-failure-modes--debugging) · [15. Best practices](#15-operational-best-practices) · [16. Interview questions](#16-interview-questions-staff-level) · [17. Glossary](#17-glossary)

---

## 1. What Jenkins Is and Why It Exists

**Jenkins is an automation server.** It runs tasks for you when an event occurs, for example a commit or a scheduled time.

- First, people used it to run software builds (compile code, run tests, package binaries) on a schedule or on each commit.
- Today it is a general-purpose pipeline tool. Use it for Continuous Integration (CI), Continuous Delivery (CD), scheduled jobs and infrastructure automation.
- It can do any task of the type "run a script when X happens".

**The core idea:** **job** (or **pipeline**) → runs on an **agent** → makes **artifacts** and **logs** → can start downstream jobs.
An agent is a machine with a workspace. A downstream job is a job that starts after this one.

### Why it is still used in 2026
- **Very large plugin ecosystem** (~1,800+ plugins). Almost every integration already has a plugin.
- **Self-hosted, free and open source.** You control your data and your security boundary.
- **Mature.** Many companies have pipelines that are ten years old and still work. A rewrite in GitHub Actions or GitLab CI is a project of several quarters.

### Why teams move away from it
- Plugin problems: security vulnerabilities, version conflicts, and plugins that nobody maintains.
- The controller keeps state, so it is a single point of failure.
- The Groovy Domain-Specific Language (DSL) is difficult to use and has poor documentation.
- Newer Software-as-a-Service (SaaS) competitors (GitHub Actions, GitLab CI, CircleCI, Buildkite) need less operations work.

### Comparison with alternatives
GitOps means that a tool deploys the state that is stored in Git. Kubernetes is also called K8s.

| | Jenkins | GitHub Actions | GitLab CI | ArgoCD/Flux |
|---|---|---|---|---|
| **Type** | General automation server | SaaS CI tied to GitHub | CI tied to GitLab | GitOps CD only |
| **Hosting** | Self-hosted (or CloudBees) | SaaS + self-hosted runners | SaaS or self-hosted | Self-hosted in K8s |
| **Strength** | Flexibility, plugins, on-premises | Simple, GitHub integration | All-in-one DevOps | K8s-native CD |
| **Weakness** | Operations work, plugin risk | Vendor lock-in to GitHub | Less flexible than Jenkins | CI is not in scope |

---

## 2. Architecture

Jenkins has one controller and many agents. The controller decides what to run. The agents do the work.

### Controller / Agent model

```
┌─────────────────────────────┐
│ Jenkins Controller (master) │
│  - Web UI                   │
│  - Schedules jobs           │
│  - Stores config & history  │
│  - $JENKINS_HOME on disk    │
└─────────────┬───────────────┘
              │ JNLP / SSH / Kubernetes API
   ┌──────────┼──────────┬─────────────┐
   ▼          ▼          ▼             ▼
┌──────┐  ┌──────┐   ┌──────────┐  ┌─────────────┐
│Agent1│  │Agent2│   │K8s Pod   │  │Docker Agent │
│Linux │  │Win   │   │(ephemeral│  │(per build)  │
└──────┘  └──────┘   └──────────┘  └─────────────┘
```

### Controller (formerly "master")
- It is the "brain". It runs the web user interface (UI), the REST application programming interface (API), the scheduler and the plugins.
- It keeps all state in **`$JENKINS_HOME`** (usually `/var/jenkins_home`): config, job definitions, build history, plugins and credentials.
- In production, the controller **must not run builds itself**. This gives security and resource isolation. Set it to 0 executors.
- It is a single point of failure. To prevent this, use **CloudBees CI** (commercial High Availability (HA)) or active-passive failover.

### Agents (formerly "slaves")
- Agents are worker machines. They run the build steps.
- **Workspace**: a directory on the agent. Jenkins checks out the code and runs the build there.
- **Executor**: a slot on an agent that runs one build. An agent with 4 executors can run 4 builds in parallel.
- An agent connects to the controller in one of these ways:
  - **JNLP / Inbound agents** (Java Network Launch Protocol): the agent connects to the controller. This works well through firewalls.
  - **SSH** (Secure Shell): the controller connects to the agent.
  - **Kubernetes plugin**: the controller creates one pod per build. The agent runs in the pod. The pod is deleted after the build.
  - **Docker plugin**: the controller creates one container per build.

### `$JENKINS_HOME` — what is in it

```
$JENKINS_HOME/
├── config.xml               # Global Jenkins config
├── credentials.xml          # Encrypted credentials store
├── secrets/                 # Master keys for credentials encryption
├── jobs/                    # One folder per job
│   └── my-job/
│       ├── config.xml       # Job definition
│       ├── builds/          # Build history (#1, #2, ...)
│       │   └── 42/
│       │       ├── log      # Build log
│       │       ├── build.xml
│       │       └── archive/ # Archived artifacts
│       └── workspace/       # Last checkout (only for non-pipeline jobs)
├── plugins/                 # Installed .hpi/.jpi plugins
├── nodes/                   # Agent definitions
├── users/                   # User accounts (if using Jenkins' DB)
└── workflow-libs/           # Shared library cache
```

This tree is all of your Jenkins state. **Back it up often and on a schedule.** If you lose it, you lose build history, credentials and job definitions.

---

## 3. Job Types — The Hierarchy

A job is a configuration that makes builds. Jenkins has several job types. The newer types replace the older ones.

### Freestyle project (legacy)
- You build it by clicking in the UI: Source Control Management (SCM) checkout + build steps + post-build actions.
- It is easy to start. It is **impossible to maintain at scale**, because there is no version control and no review.
- You see them in old setups. **Do not create new ones.**

### Pipeline (the modern way)
Pipeline as code: a Groovy script defines the full build and deploy flow. It is stored in version control as a `Jenkinsfile`.

Two types:
- **Scripted Pipeline**: full Groovy and imperative. It is very flexible but harder to read.
- **Declarative Pipeline**: a structured DSL with `pipeline { ... }` blocks. It is easier to read. This is the recommended type.

### Multibranch Pipeline
- Jenkins scans a repository. It **creates one pipeline for each branch** that has a `Jenkinsfile`.
- Pull request (PR) branches get their own builds. When you delete a branch, Jenkins deletes its pipeline.
- This is the default modern pattern.

### Organization Folder (GitHub Organization / Bitbucket Team)
- This is the same idea at the organization level. Jenkins scans every repository in a GitHub organization.
- It creates a Multibranch Pipeline for each repository that has a `Jenkinsfile`.
- After the setup, it needs almost no more work. This is useful for monorepos and large organizations.

### Folder
A folder is only a namespace to organize jobs. Each folder can have its own credentials and permissions.

---

## 4. The Jenkinsfile — Declarative Pipeline

A `Jenkinsfile` defines a pipeline in code. Interviewers expect you to read this syntax easily. It is the center of modern Jenkins.

### Anatomy

```groovy
pipeline {
    agent any                              // Where to run

    environment {                          // Env vars for all stages
        AWS_REGION = 'us-east-1'
        IMAGE_NAME = 'myapp'
    }

    options {                              // Global options
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        ansiColor('xterm')
        disableConcurrentBuilds()
    }

    parameters {                           // User-supplied at "Build with Parameters"
        string(name: 'VERSION', defaultValue: '1.0.0')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false)
        choice(name: 'ENV', choices: ['dev', 'staging', 'prod'])
    }

    triggers {                             // How builds start
        cron('H 2 * * *')                  // Daily ~2am
        pollSCM('H/5 * * * *')             // Poll SCM every 5 min (avoid; use webhooks)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'make build'
            }
        }

        stage('Test') {
            when { not { expression { params.SKIP_TESTS } } }
            steps {
                sh 'make test'
            }
            post {
                always {
                    junit 'reports/**/*.xml'
                }
            }
        }

        stage('Parallel checks') {
            parallel {
                stage('Lint')   { steps { sh 'make lint' } }
                stage('SAST')   { steps { sh 'make sast' } }
                stage('Vuln')   { steps { sh 'trivy image $IMAGE_NAME' } }
            }
        }

        stage('Deploy to prod') {
            when { branch 'main' }
            input {                        // Pause for human approval
                message "Deploy to production?"
                ok "Yes, deploy"
                submitter "release-team"
            }
            steps {
                sh './deploy.sh prod'
            }
        }
    }

    post {                                 // Run after the whole pipeline
        always   { archiveArtifacts artifacts: 'build/*.tar.gz', allowEmptyArchive: true }
        success  { slackSend color: 'good',  message: "✅ ${env.JOB_NAME} #${env.BUILD_NUMBER}" }
        failure  { slackSend color: 'bad',   message: "❌ ${env.JOB_NAME} #${env.BUILD_NUMBER}" }
        cleanup  { deleteDir() }
    }
}
```

### Key blocks explained

**`agent`** — where the pipeline runs.
- `agent any` — any free agent.
- `agent none` — set the agent in each stage. No global executor is held while the pipeline waits for input.
- `agent { label 'linux && docker' }` — select agents by label.
- `agent { kubernetes { ... } }` — create a pod for this build.
- `agent { docker { image 'node:20' } }` — run inside a container.

**`stages` / `stage`** — logical phases. The UI shows each `stage` as a column, so you can see the progress easily.

**`steps`** — the commands. `sh`, `bat`, `powershell`, and thousands more from plugins (`docker.build()`, `withCredentials`, `httpRequest`, and others).

**`when`** — runs the stage only if a condition is true. Conditions: `branch`, `expression`, `changeRequest`, `not`, `anyOf`, `allOf`.

**`post`** — runs after the stage or the pipeline. Conditions: `always`, `success`, `failure`, `unstable`, `aborted`, `changed`, `cleanup`.

**`input`** — stops the pipeline until a person clicks to approve. Use it only when necessary. It holds an executor unless you use `agent none`.

**`parallel`** — runs stages at the same time. Each parallel branch can have its own agent.

**`environment`** — environment variables. It supports `credentials()` to inject secrets (see Section 8).

**`options`** — settings for the full pipeline, for example timeout, retention and concurrency.

### Scripted vs Declarative — quick comparison

```groovy
// Scripted (older style)
node('linux') {
    stage('Build') {
        sh 'make build'
    }
    stage('Test') {
        try { sh 'make test' }
        catch (e) { currentBuild.result = 'UNSTABLE' }
    }
}
```

Compare this with the declarative example above. Scripted is full Groovy. Declarative is a DSL with a fixed structure.
**Use declarative unless you have a specific reason not to.** The fixed structure helps new team members. It also enables Blue Ocean and other UI features.

### Mixing in scripted blocks
In a declarative pipeline, you can write Groovy code inside `script { ... }`:

```groovy
stage('Dynamic') {
    steps {
        script {
            def services = ['api', 'web', 'worker']
            services.each { svc ->
                sh "deploy.sh ${svc}"
            }
        }
    }
}
```

Use `script` blocks only when necessary. Too many of them remove the benefit of declarative.

---

## 5. Common Pipeline Patterns

These snippets show tasks that you see in many pipelines. Each one solves one common problem.

### Build & push a Docker image
```groovy
stage('Build image') {
    steps {
        script {
            def image = docker.build("myorg/myapp:${env.BUILD_NUMBER}")
            docker.withRegistry('https://1234.dkr.ecr.us-east-1.amazonaws.com', 'ecr:us-east-1:aws-creds') {
                image.push()
                image.push('latest')
            }
        }
    }
}
```

### Run inside a container per stage
```groovy
stage('Test') {
    agent {
        docker {
            image 'node:20'
            args  '-v $HOME/.npm:/root/.npm'
        }
    }
    steps {
        sh 'npm ci && npm test'
    }
}
```

### Kubernetes agent (one pod per build)
```groovy
pipeline {
    agent {
        kubernetes {
            yaml '''
              apiVersion: v1
              kind: Pod
              spec:
                containers:
                - name: maven
                  image: maven:3.9-eclipse-temurin-17
                  command: ['sleep']
                  args: ['infinity']
                - name: docker
                  image: docker:24
                  command: ['sleep']
                  args: ['infinity']
            '''
        }
    }
    stages {
        stage('Build') {
            steps {
                container('maven') { sh 'mvn package' }
            }
        }
        stage('Image') {
            steps {
                container('docker') { sh 'docker build .' }
            }
        }
    }
}
```
Jenkins adds a `jnlp` container to the pod automatically. This container is the Jenkins agent. The other containers hold your tools. Run commands in them with `container('name')`.

### Matrix builds (test across versions)
A matrix runs the same stages for each combination of values. Here, 2 operating systems × 3 Node.js versions give 6 runs.
```groovy
stage('Test matrix') {
    matrix {
        axes {
            axis { name 'OS';     values 'linux', 'windows' }
            axis { name 'NODE';   values '18', '20', '22' }
        }
        stages {
            stage('Test') {
                agent { label "${OS}" }
                steps { sh "node-${NODE} test.js" }
            }
        }
    }
}
```

### Retry & timeout
`retry(3)` runs the command up to 3 times. `timeout` stops it after 5 minutes.
```groovy
steps {
    timeout(time: 5, unit: 'MINUTES') {
        retry(3) {
            sh 'flaky-integration-test.sh'
        }
    }
}
```

---

## 6. Shared Libraries (the right way to keep pipelines DRY)

When 5 or more Jenkinsfiles do similar tasks (build, scan, push, deploy), copy-paste becomes very hard to maintain. **Shared Libraries** keep common pipeline code in a separate Git repository, and pipelines import it. This follows the "Don't Repeat Yourself" (DRY) principle.

### Repo layout
```
my-jenkins-library/
├── vars/
│   ├── buildAndPush.groovy        # Global var: buildAndPush(...)
│   └── deployToK8s.groovy
├── src/
│   └── com/example/
│       └── Deployer.groovy        # Classic Groovy classes
└── resources/
    └── k8s/
        └── deployment.yaml.tpl    # Embedded resources
```

### `vars/buildAndPush.groovy`
```groovy
def call(Map config) {
    pipeline {
        agent { label 'docker' }
        stages {
            stage('Build') {
                steps { sh "docker build -t ${config.image}:${env.BUILD_NUMBER} ." }
            }
            stage('Push') {
                steps {
                    withCredentials([usernamePassword(credentialsId: 'ecr', usernameVariable: 'U', passwordVariable: 'P')]) {
                        sh "echo \$P | docker login -u \$U --password-stdin ${config.registry}"
                        sh "docker push ${config.registry}/${config.image}:${env.BUILD_NUMBER}"
                    }
                }
            }
        }
    }
}
```

### Application's `Jenkinsfile` becomes very short
```groovy
@Library('my-jenkins-library@v1.2.0') _

buildAndPush(
    image: 'myapp',
    registry: '1234.dkr.ecr.us-east-1.amazonaws.com'
)
```

### Configure libraries
- **Global**: set it in the Jenkins UI under "Manage Jenkins" → "Configure System" → Global Pipeline Libraries. Newer versions call this page "System". All pipelines can use a global library.
- **Folder-level**: only jobs in that folder can use it.
- **Implicit loading**: Jenkins loads a pinned version automatically. You do not need the `@Library` annotation.
- **Versioning**: pin to a tag, a branch or a commit SHA. **Always pin in production.**

### Why this is important at scale
- Without shared libraries: 200 microservices × ~150 lines of Jenkinsfile = 30,000 lines of duplicated code.
- With them: 200 × 5 lines + one library repository. This is easy to manage.

---

## 7. Triggers — When Pipelines Run

A trigger starts a pipeline. Webhooks are the best choice, because they start builds quickly and do not waste resources.

| Trigger | How |
|---|---|
| **SCM webhook** (best) | GitHub/GitLab/Bitbucket calls Jenkins on push or PR |
| **SCM polling** | Jenkins asks Git "anything new?" on a cron schedule (wasteful) |
| **Cron** | Time-based: `cron('H 2 * * *')` runs every day near 2am |
| **Upstream job** | Starts when another job succeeds |
| **Manual** | "Build Now" button or "Build with Parameters" |
| **API** | POST to `/job/<name>/build` with an auth token |

### The `H` in cron syntax
- `H` is a Jenkins extension to crontab. `H` means "hash of the job name".
- Jenkins uses the hash to spread the load across the time window.
- `H 2 * * *` runs every day at a fixed minute between 0 and 59. The job name sets the minute.
- This prevents a "thundering herd": all jobs start at exactly 02:00:00 and overload the system.

### Webhook setup (GitHub example)
1. In the GitHub repository, go to Settings → Webhooks. Add `https://jenkins.example.com/github-webhook/`.
2. In the Jenkins job, enable "GitHub hook trigger for GITScm polling".
3. Result: `git push` → GitHub sends the webhook → Jenkins starts the build within seconds. **No polling and no delay.**

For Multibranch Pipelines, you usually set a webhook on the organization or the repository. The **GitHub Branch Source** plugin then finds branches and PRs automatically.

---

## 8. Credentials & Secrets

Pipelines need secrets, for example passwords, tokens and keys. Jenkins stores them and gives them to builds. If you handle them badly, secrets leak into the build logs.

### Where credentials live
Jenkins has a built-in **Credentials Store**. It also connects to external secret managers.

Types that you will see:
- **Username with password** — basic.
- **Secret text** — a single string (API tokens).
- **Secret file** — an uploaded file (kubeconfig, Google Cloud Platform (GCP) service account JSON).
- **SSH username with private key** — Git deploy keys, SSH agents.
- **Certificate** — TLS client certificates.
- **AWS Credentials** (Amazon Web Services; with the AWS plugin) — access key + secret.
- **Kubernetes Service Account** — a token that is mounted automatically for the Kubernetes plugin.

### Scopes
- **Global**: all jobs can use it.
- **System**: only Jenkins itself can use it. Jobs cannot.
- **Folder**: only jobs in one folder can use it. This is the multi-tenant pattern: team A cannot see the secrets of team B.

### Using credentials in a Pipeline

**Option 1: `environment` block with `credentials()`** — the cleanest method for username/password and secret text.
```groovy
environment {
    AWS_CREDS = credentials('aws-prod')   // Provides AWS_CREDS_USR and AWS_CREDS_PSW
    GH_TOKEN  = credentials('gh-token')   // Single secret-text credential
}
```

**Option 2: `withCredentials` block** — explicit. The secret exists only for the steps inside the block.
```groovy
steps {
    withCredentials([
        usernamePassword(credentialsId: 'docker-hub', usernameVariable: 'U', passwordVariable: 'P'),
        string(credentialsId: 'slack-token', variable: 'SLACK_TOKEN'),
        sshUserPrivateKey(credentialsId: 'deploy-key', keyFileVariable: 'KEY')
    ]) {
        sh 'docker login -u $U -p $P'
        sh 'curl -H "Authorization: Bearer $SLACK_TOKEN" ...'
    }
}
```

### Critical security note
Jenkins masks credentials in build logs. It replaces them with `****`. But masking has limits:
- `echo $SECRET` is masked correctly.
- `echo $SECRET | base64` is **not** masked. The encoded value leaks.
- `set -x` in shell scripts can bypass masking.
- Secrets that you pass as command arguments can show in `ps` output.

**Do not transform secrets in shell.** Use `set +x` before sensitive commands.

### External secret stores
In real production, keep secrets in an external store. Get them at build time:
- **HashiCorp Vault** (with the Vault plugin or the command-line interface (CLI)).
- **AWS Secrets Manager** (with the AWS CLI or a plugin).
- **Kubernetes Secrets** (when Jenkins runs on Kubernetes).
- **CyberArk, Conjur, Azure Key Vault** — all have plugins.

Then `JENKINS_HOME` does not hold "the keys to everything". If an attacker gets it, the damage (blast radius) is smaller.

---

## 9. Plugins — The Best and Worst Part of Jenkins

Plugins give Jenkins almost all of its features. They are also the main cause of security and upgrade problems.

### Essentials that you see in almost every installation
- **Pipeline / Pipeline: Multibranch / Pipeline: Stage View** — declarative pipelines and their UI.
- **Git / GitHub Branch Source / Bitbucket / GitLab** — SCM integration.
- **Credentials Binding** — the `withCredentials` step.
- **Kubernetes** — dynamic Kubernetes agents.
- **Docker / Docker Pipeline** — `docker.build()`, `docker.image()`.
- **Blue Ocean** — a modern pipeline UI (deprecated and not maintained, but still common).
- **Configuration as Code (JCasC)** — defines the full Jenkins config in YAML (a text format for configuration).
- **Job DSL** — makes jobs from Groovy code (an older approach; less necessary with Multibranch).
- **Role-based Authorization Strategy** — practical Role-Based Access Control (RBAC).
- **Matrix Authorization Strategy** — an alternative RBAC.
- **AnsiColor / Timestamper** — easier-to-read logs.
- **Slack / Email Extension** — notifications.
- **JUnit / HTML Publisher / Cobertura / JaCoCo** — test reports.
- **SonarQube Scanner** — code quality.
- **Warnings Next Generation** — collects static analysis results.

### Plugin problems (real interview material)
- **Security**: plugins run with full Jenkins privileges. Many CVEs (published security vulnerabilities) come from plugins.
- **Compatibility**: a plugin can break when you upgrade Jenkins core. It can also conflict with another plugin.
- **Abandonment**: the maintainer stops, but you still use the plugin. Migration is difficult.
- **Update lag**: production teams freeze plugin versions. Then unfixed security advisories accumulate.

**Operational rule**: use as few plugins as possible. Each plugin adds future migration work.

---

## 10. JCasC — Configuration as Code

Without JCasC, Jenkins config is in `$JENKINS_HOME/*.xml` files that people cannot easily read. If you configure Jenkins by clicks in the UI, there is no audit trail. Each server becomes a "snowflake": unique and difficult to rebuild.

**Jenkins Configuration as Code (JCasC)** lets you define all configuration in YAML:

```yaml
jenkins:
  systemMessage: "Production Jenkins — managed via JCasC"
  numExecutors: 0
  mode: EXCLUSIVE                          # Don't run jobs on controller
  securityRealm:
    ldap:
      configurations:
        - server: ldap://ldap.example.com
          rootDN: dc=example,dc=com
  authorizationStrategy:
    roleBased:
      roles:
        global:
          - name: admin
            permissions: ["Overall/Administer"]
            assignments: ["devops-team"]
          - name: developer
            permissions: ["Overall/Read", "Job/Build", "Job/Read"]
            assignments: ["authenticated"]

  clouds:
    - kubernetes:
        name: k8s
        serverUrl: https://kubernetes.default
        namespace: jenkins
        jenkinsTunnel: jenkins-agent.jenkins:50000

unclassified:
  location:
    url: https://jenkins.example.com/

credentials:
  system:
    domainCredentials:
      - credentials:
          - string:
              scope: GLOBAL
              id: slack-token
              secret: "${SLACK_TOKEN}"     # From env / file / Vault
```

- Jenkins applies the file at startup. Set `CASC_JENKINS_CONFIG=/var/jenkins_home/casc.yaml`.
- This is the **only acceptable way to operate Jenkins in production at any scale.**
- Use it with a Helm chart to get a fully reproducible setup.

---

## 11. Jenkins on Kubernetes (the Modern Deployment)

Kubernetes is the modern platform for Jenkins. The controller runs as a pod, and each build gets its own agent pod.

### Why run Jenkins on Kubernetes
- **Ephemeral build agents**: each build gets a new, clean pod. No state stays from old builds.
- **Native scaling**: agents start and stop as needed. The controller pod is small when idle.
- **Self-healing**: if the pod crashes, Kubernetes restarts it.
- **GitOps-friendly**: deploy with Helm, configure with JCasC.

### The standard stack
- **Helm chart**: `jenkinsci/jenkins` (official) or `bitnami/jenkins`. Prefer the official chart: in 2025 Bitnami moved most free images to a legacy repository.
- **Storage**: a PersistentVolumeClaim (PVC) for `$JENKINS_HOME`. Use ReadWriteOnce (RWO) storage, such as Amazon Elastic Block Store (EBS) or equivalent. **This is the only state.**
- **Agents**: the Kubernetes plugin creates one pod per build from a pod template (see Section 5).
- **Ingress**: a normal Ingress or AWS Application Load Balancer (ALB) for the UI.

### Sample minimal Helm values

```yaml
controller:
  jenkinsUrl: https://jenkins.example.com
  installPlugins:
    - kubernetes:latest
    - workflow-aggregator:latest
    - configuration-as-code:latest
    - git:latest
    - github-branch-source:latest
  JCasC:
    configScripts:
      welcome-message: |
        jenkins:
          systemMessage: "Managed by Helm + JCasC"
  numExecutors: 0
  resources:
    requests: { cpu: "1",   memory: "2Gi" }
    limits:   { cpu: "2",   memory: "4Gi" }
  serviceAccount:
    create: true
    annotations:
      eks.amazonaws.com/role-arn: arn:aws:iam::123:role/JenkinsRole

persistence:
  enabled: true
  size: 100Gi
  storageClass: gp3

agent:
  enabled: true                    # Configures default pod template
  podName: jenkins-agent
```

### Production checklist
- [ ] PVC on a fast solid-state drive (SSD) storage class (gp3 with provisioned IOPS (input/output operations per second), or premium SSD).
- [ ] **Daily backup** of `$JENKINS_HOME` to Amazon S3 object storage (use Velero, or a CronJob with `tar` + AWS CLI).
- [ ] IAM Roles for Service Accounts (IRSA) / Pod Identity for AWS access. No static credentials.
- [ ] Set resource requests and limits. The controller uses a lot of memory.
- [ ] Add liveness and startup probes. Jenkins starts slowly, and the default startup probe is too short.
- [ ] Add a PodDisruptionBudget (PDB) to protect the controller pod.
- [ ] Add network policies that limit which pods can reach Jenkins on port 50000 (agent JNLP).
- [ ] Do not run the controller on spot nodes. A controller restart loses the builds that are running.

---

## 12. Backup, DR, and Upgrades

All important state is in `$JENKINS_HOME`. A tested backup is your Disaster Recovery (DR) plan. Most upgrade problems come from plugins.

### Backup
There are two approaches.

**Volume snapshots** (easiest):
- Take an EBS or disk snapshot every day. Keep N days.
- To restore, create a PVC from the snapshot.

**File-level backup** (more portable):
- Stop Jenkins, or take a consistent snapshot first.
- `tar czf jenkins-backup-$(date +%F).tgz -C /var/jenkins_home .`
- Upload to S3 with versioning and lifecycle rules.
- The **ThinBackup** plugin can automate this, but it is not always reliable.

Do not back up:
- `workspace/` (you can rebuild it from source).
- Some `caches/` and `tmp/` directories.
- Plugin binaries (you reinstall them from `plugins.txt`).

### Restore drill
Practice a restore to a new Jenkins instance. You will find problems such as these:
- Plugin versions are different, so the restored config breaks.
- Encrypted credentials need the keys from the original `secrets/` directory.
- Agent connection IDs can need repair.

### Upgrades
- Jenkins core: use the Long-Term Support (LTS) line in production (a new release about every 12 weeks). Do not run "weekly" releases in production.
- Test in staging first. Plugin compatibility is the usual cause of breakage.
- Process:
  1. Take a backup.
  2. Update `plugins.txt` to versions that you tested together.
  3. Deploy the new image or Helm release.
  4. Watch the logs for plugin migration errors.
  5. Do a smoke test: run a pipeline that you know works.

---

## 13. Security Essentials

The controller holds credentials and can run code on many machines. This makes it a high-value target. Control who can log in, what they can do, and what pipeline code can run.

### Authentication
- **LDAP / Active Directory** (Lightweight Directory Access Protocol) — the enterprise standard.
- **OIDC / SAML** (OpenID Connect / Security Assertion Markup Language) — modern (Okta, Azure AD, Google).
- **GitHub / GitLab OAuth** — common for smaller teams.
- Do not use the built-in Jenkins user database in production.

### Authorization
- **Matrix-based** or **Project-based Matrix** — fine-grained permissions per user or group.
- **Role-based Strategy** plugin — better at scale.
- **Folder-based isolation** — put the jobs of team A in a folder. Give team A access only to that folder.

### CSRF / script approval
- Jenkins requires a **CSRF crumb** on all POST requests. This is on by default. Cross-Site Request Forgery (CSRF) is an attack that sends requests from another site.
- Pipeline scripts run in the **Groovy sandbox** by default. The sandbox blocks "dangerous" API calls, for example reflection and file I/O outside the workspace.
- An admin must approve these calls manually under "In-process Script Approval".
- This is frustrating but necessary. Without it, any developer who can edit a pipeline gets remote code execution (RCE) on the controller.

### The big risks
1. **Plugin RCE vulnerabilities** — keep plugins updated. Use as few plugins as possible.
2. **Agent → Controller escape** — an attacker who controls an agent can attack the controller. Run the controller with 0 executors. Isolate agents in dedicated namespaces.
3. **Pipeline script injection** — a pipeline can put PR titles or branch names into shell commands. Then an attacker can send a PR from a fork and get RCE on your Jenkins. **Always quote variables, never use `eval`, and use parameterized builds.**
4. **Credentials exfiltration** — a malicious PR `Jenkinsfile` can run `cat ~/.aws/credentials`. This works unless you isolate each build.

### `Jenkinsfile` from forks (PR builds)
By default, Multibranch with GitHub Branch Source builds PRs, **also PRs from forks**. A malicious fork can send a PR with a changed `Jenkinsfile` that steals credentials.
- Set **"Discover pull requests from forks" → "Trusted users"**. Then only trusted contributors can start fork PR builds.
- Or run fork PR builds in an **isolated agent pool** that has no production credentials.

---

## 14. Common Failure Modes & Debugging

This table gives common problems, the usual cause, and how to debug each one.

| Symptom | Likely cause | Debug |
|---|---|---|
| Build hangs forever | It waits on an `input` step, or the agent does not respond | Check the executor. Abort and add `timeout` |
| `Queued: Waiting for next available executor` | All executors are busy, or no agent matches the label | Check the agent pool. Add agents or fix the label |
| Plugin upgrade broke jobs | The new plugin version is not compatible | Disable the plugin with `$JENKINS_HOME/plugins/<plugin>.jpi.disabled`, or downgrade it |
| Pipeline fails: "Scripts not permitted to use method..." | The sandbox blocks a Groovy API | Approve it under "In-process Script Approval", or refactor |
| Credentials are suddenly unavailable | The secrets directory was lost when the volume was attached again | Restore from backup. Check that `secrets/` exists |
| Kubernetes agent pod stays `Pending` | Node resource pressure, image pull, RBAC | `kubectl describe pod jenkins-agent-xxx` |
| Kubernetes agent pod runs but never connects | Wrong `jenkinsTunnel`, or a network policy blocks port 50000 | Check the controller logs. Test the network from the agent namespace |
| GitHub webhook does not start builds | Wrong webhook config, or the branch source is not refreshed | GitHub → Webhook → Recent Deliveries; "Scan repository now" |
| `java.lang.OutOfMemoryError` on the controller | The heap is too small for the number of plugins and jobs | Increase `JAVA_OPTS=-Xmx4g`. Remove plugins |
| Disk full | Build history and workspaces grew without a limit | `buildDiscarder`, clean workspaces, archive to external storage |

### Where to look
1. **Build console output** — `<job>/<build>/consoleText`.
2. **Pipeline step view** — the UI shows the log of each step.
3. **System log** — `Manage Jenkins` → `System Log`.
4. **Controller pod logs** — `kubectl logs -n jenkins jenkins-0`.
5. **Agent pod logs** — `kubectl logs -n jenkins jenkins-agent-xxx -c jnlp`.
6. **`$JENKINS_HOME/jobs/<job>/builds/<n>/log`** — the same as the console output, as a raw file.

---

## 15. Operational Best Practices

These rules are a summary of the sections above. Use them to answer "How do you run Jenkins well?"

1. **Pipeline as code only.** No freestyle jobs. Do not configure builds by clicks in the UI.
2. **Multibranch + Org Folder.** Jenkins finds branches and PRs automatically. It also removes old PR pipelines automatically.
3. **JCasC for the controller.** Keep all system config in YAML, in version control, deployed with GitOps.
4. **Shared Libraries.** Do not repeat pipeline code across services. Pin library versions.
5. **Ephemeral agents.** Use one Kubernetes pod per build. No agent state stays that can become corrupt.
6. **The controller does no build work.** Set zero executors. Run all builds on agents.
7. **External secrets.** Use Vault, Secrets Manager or SSM (AWS Systems Manager Parameter Store). `$JENKINS_HOME` must not hold production credentials.
8. **Back up `$JENKINS_HOME` daily.** Test the restore every quarter.
9. **Use LTS, not weekly.** Pin plugin versions. Upgrade every quarter.
10. **Resource limits and PDBs** on the controller. Also use PDBs to protect the Kubernetes agent namespace.
11. **Isolate fork PR builds.** Agents that build untrusted code must have no production credentials.
12. **Monitor.** Use the Prometheus exporter. Alert on queue depth, controller heap, agent connectivity and build failure rate.

---

## 16. Interview Questions (Staff-level)

These are deeper questions that interviewers ask to test real experience. Each one has a short model answer.

### "Walk me through what happens when a developer pushes to main."
1. The developer runs `git push origin main`.
2. GitHub sends a webhook to `https://jenkins.example.com/github-webhook/`.
3. The **GitHub Branch Source plugin** receives the event. It finds the matching Multibranch Pipeline.
4. It starts a build of the pipeline for the `main` branch.
5. The controller schedules the build. It selects an agent that matches the labels in the `Jenkinsfile`.
6. If configured, the Kubernetes plugin creates a pod in the `jenkins-agents` namespace from the pod template.
7. The `jnlp` container in the pod connects back to the controller on port 50000.
8. `checkout scm` fills the workspace of the pod with the source code.
9. The pipeline runs: build, test, image push, deploy.
10. Post-build: archive artifacts, publish JUnit results, send a Slack message.
11. Kubernetes deletes the pod. The PVC for `$JENKINS_HOME` keeps the build metadata and logs.

### "Your `Jenkinsfile` does docker build. How do you avoid Docker-in-Docker security issues?"
- **Do not run `docker` against the Docker socket of the host** (a mount of `/var/run/docker.sock`). This gives the build root access on the node.
- Safer options:
  - **Kaniko**: builds OCI (Open Container Initiative) images in user space, with no daemon. Google archived the upstream project in June 2025. Use a maintained fork or BuildKit (rootless).
  - **Buildah** / **img**: similar.
  - **BuildKit rootless**: daemon mode without root.
  - **AWS CodeBuild**: Jenkins calls it as a backend to build images.
- For multi-architecture images: use Buildx with QEMU (a CPU emulator). Again, run it rootless, or on a privileged agent that is isolated.

### "How do you scale Jenkins for 1000 builds/day?"
- **One controller, many ephemeral agents.** The controller only does scheduling.
- **Kubernetes plugin** with several pod templates for different workload types.
- **Limit concurrent builds per controller.** About 50–100 active builds is a real limit. Above that, think about sharding: several controllers, for example one per team.
- **Do not store artifacts in `$JENKINS_HOME`.** Push them to S3, Artifactory or Nexus.
- Use **`buildDiscarder`** aggressively (keep the last 20 builds per job).
- **Monitor controller heap and queue depth.** If the heap stays above 70%, scale up or remove plugins.
- For very large organizations: use **CloudBees CI** with HA controllers, or migrate. Some teams move to GitHub Actions or Buildkite.

### "Compare Jenkins to GitHub Actions."
- **Jenkins**: self-hosted, many plugins, flexible, but a lot of operations work. You own everything, including the security boundary, scaling and upgrades.
- **GitHub Actions**: SaaS (or self-hosted runners), tightly integrated with GitHub. It has a marketplace of actions instead of plugins. It is less flexible for work outside GitHub. It gives vendor lock-in.
- **When to keep Jenkins**: on-premises requirements, complex pipelines with much customization, a large existing investment, repositories outside GitHub, regulated environments.
- **When to migrate**: organizations that use only GitHub, small or medium teams, and teams that want native PR checks. Also migrate if you want to stop running infrastructure and free engineers from Jenkins operations.

### "How do you make Jenkins survive the loss of a controller?"
- **This is difficult.** Jenkins is a single-controller system. Open-source (OSS) Jenkins has no HA.
- Options:
  1. **Cold standby**: back up `$JENKINS_HOME` continuously. Keep a passive controller that can mount the same volume. Fail over manually. The Recovery Time Objective (RTO) is minutes to hours.
  2. **CloudBees CI**: a commercial product with HA controllers. Its "operations center" manages organizations with many controllers.
  3. **Multi-controller sharding**: split jobs across N controllers. The loss of one controller stops only 1/N of the system. There is no shared HA, but the blast radius has a limit.
- Write the failover runbook. Practice it.

### "Why is `$JENKINS_HOME` so scary?"
- It is the full state: jobs, history, credentials, plugins, secret keys and agents.
- Jenkins reads and writes it all the time. So a backup can copy files while they change.
- Encrypted credentials need the `secrets/` files. If you lose those files, you lose all credentials.
- Plugin upgrades can change its files in incompatible ways. An older `JENKINS_HOME` can break when you restore it to a newer Jenkins.
- It is usually RWO storage. So you cannot easily run two Jenkins controllers on it for HA.
- It is the most dangerous part of Jenkins operations.

### "A pipeline fails intermittently — how do you debug it?"
1. **Read the console log first.** Find the real error, not only the first error.
2. **Reproduce it locally if possible.** Many "Jenkins" failures are problems in the agent environment. Run the same commands in the same container image.
3. **Check the agent health.** Was the pod OOMKilled (stopped because it was out of memory)? Was the disk full? Was there a short network failure?
4. **Check upstream systems.** Did the image registry apply a rate limit? Was the Git server down? Did the test infrastructure time out?
5. **Run again with `set -x`** in shell scripts to get a detailed trace.
6. **Add `timestamps()` and `ansiColor`** to pipelines to get better logs.
7. **Compare with a known-good build.** What changed: pipeline, source, agent image, plugin or infrastructure?
8. **If integration tests are flaky:** quarantine them. Do not hide the problem with `retry()`.

### "How do you keep secrets out of logs?"
- Always inject secrets with `withCredentials` or `environment { X = credentials(...) }`. This adds them to the list of masked strings.
- **Never echo, transform or print secrets.** Do not use `echo $TOKEN | base64`, because Jenkins does not mask the encoded form.
- Turn off `set -x` before shell commands that use secrets.
- For the best safety, use external secret stores. Get the secret as late as possible in the build, not as a build parameter.
- Audit logs for `****`. An unmasked secret often looks like a random token that should be `****` but is not.

### "Which plugin would you refuse to install in production?"
Some real examples:
- **Any plugin with a recent unfixed CVE on the Jenkins security advisories page.**
- **Script Security with the sandbox disabled.** Without the sandbox, anyone who can edit a pipeline gets remote code execution.
- **Old SCM plugins** that do not validate webhook signatures.
- **Any abandoned plugin** (last release more than 2 years ago, no maintainers).

The general point: **each plugin is a permanent operational and security commitment.** Treat a new plugin like a new third-party library in production code.

---

## 17. Glossary

- **Controller** (formerly "master"): the "brain" that schedules builds and stores state.
- **Agent** (formerly "slave"): a worker machine that runs builds.
- **Executor**: a slot on an agent that runs one build at a time.
- **Workspace**: the directory where the build runs and where the source is checked out.
- **Build**: one run of a job or pipeline.
- **Job / Project**: a configuration that makes builds.
- **Pipeline**: a job that a `Jenkinsfile` (Groovy script) defines.
- **Stage**: a phase of a pipeline (Build, Test, Deploy).
- **Step**: one command or action in a stage.
- **Artifact**: a file that a build makes and keeps, for example a binary or a report.
- **Multibranch Pipeline**: finds `Jenkinsfile`s across branches automatically.
- **Org Folder**: finds repositories across a full GitHub organization automatically.
- **Shared Library**: reusable Groovy code that pipelines import.
- **JCasC**: Jenkins Configuration as Code.
- **Blue Ocean**: a new UI design for pipelines (deprecated, but still common).
- **Job DSL**: a Groovy DSL that makes job configs (an alternative to Multibranch).
- **JNLP / Inbound agent**: an agent that connects to the controller.
- **Sandbox / Script Approval**: the Groovy sandbox limits what pipeline scripts can do. An admin approves blocked calls.
- **Crumb**: the CSRF token that Jenkins requires on POST requests.
- **CI / CD**: Continuous Integration builds and tests every change. Continuous Delivery/Deployment releases changes automatically.
- **SCM**: Source Control Management, for example Git.
- **DSL**: Domain-Specific Language, a small language for one task.
- **Webhook**: an HTTP call that one system sends to another when an event occurs.
- **Ephemeral agent**: an agent that exists for one build only.
- **Thundering herd**: many jobs start at the same moment and overload the system.
- **Blast radius**: how much damage one failure or one attack can cause.
- **RCE**: Remote Code Execution. An attacker runs their own code on your system.
- **CVE**: Common Vulnerabilities and Exposures, a public ID for a known security vulnerability.
- **PVC**: PersistentVolumeClaim, a request for storage in Kubernetes.
- **PDB**: PodDisruptionBudget, the minimum number of pods that must stay up during voluntary disruptions.
- **IRSA**: IAM Roles for Service Accounts. It gives a pod AWS permissions without static keys.
- **LTS**: Long-Term Support, the stable release line.
- **RTO**: Recovery Time Objective, the maximum time to restore the service after a failure.
- **Sharding**: splitting work across several controllers.
- **Snowflake server**: a server with unique manual config that nobody can rebuild easily.
