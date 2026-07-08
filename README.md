# Jenkins Shared Library — Slack Build Notifications

A reusable **Jenkins Shared Library** providing a single `slackNotifier` step that any pipeline can call to report build status to Slack — centralizing notification logic instead of duplicating it across every Jenkinsfile.

## Stack
- Groovy
- Jenkins Global Pipeline Libraries
- Slack Notification plugin

## What it does

Exposes one callable step, `slackNotifier(buildResult)`, which maps a Jenkins build result to a color-coded Slack message:

| Build result | Slack color | Message |
|---|---|---|
| `SUCCESS` | green (`good`) | Success message with job name, build number, and build URL |
| `FAILURE` | red (`danger`) | Failure message with job name, build number, and build URL |
| `UNSTABLE` | yellow (`warning`) | Unstable-build message with job name, build number, and build URL |
| anything else | red (`danger`) | Fallback "unclear result" message |

Every message includes `${env.JOB_NAME}`, `${env.BUILD_NUMBER}`, and `${env.BUILD_URL}`, so a teammate can jump straight from Slack to the failing/succeeding build.

## Usage

**1. Register the library in Jenkins**
`Manage Jenkins → Configure System → Global Pipeline Libraries`
- Name: `lamsking-library`
- Source: this repo, default branch `main`

**2. Call it from any Jenkinsfile**

```groovy
@Library('lamsking-library') _

pipeline {
    // ...
    post {
        always {
            script {
                slackNotifier currentBuild.result
            }
        }
    }
}
```

That's it — one line in the `post` block of any pipeline gets consistent, color-coded Slack notifications without rewriting the logic per project.

## Repo structure

```
vars/
  slackNotifier.groovy   # the callable pipeline step
```

## What I'd improve next
- Parameterize the Slack channel and mention/tag behavior (e.g. @here on failure) instead of hardcoding message text
- Add unit tests for the library using the Jenkins Pipeline Unit testing framework
- Support additional notification channels (e.g. email or Teams) behind the same interface
- Include the failing stage name in the message, not just job name/build number, for faster triage
