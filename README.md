# Jenkins Multibranch Pipeline Project

A small Node.js application for learning and practicing Jenkins Multibranch Pipelines with GitHub.

## Project goals

- Connect a GitHub repository to a Jenkins Multibranch Pipeline.
- Discover branches that contain a `Jenkinsfile`.
- Run branch-specific builds, automated tests, and an application check.
- Practice feature branches and pull request discovery.

## Requirements

- Node.js 18+ and npm on the Jenkins agent
- Jenkins with the GitHub Branch Source plugin
- GitHub repository access configured in Jenkins

## Run locally

```bash
npm install
npm test
npm start
```

Open [http://localhost:3000](http://localhost:3000) to see the greeting.

## Configure Jenkins Multibranch Pipeline

1. In Jenkins, select **New Item** and create a **Multibranch Pipeline**.
2. Under **Branch Sources**, add this GitHub repository.
3. Configure branch and pull request discovery.
4. Keep **Script Path** set to `Jenkinsfile`.
5. Save the job and run **Scan Multibranch Pipeline Now**.

The pipeline checks out the selected branch, installs dependencies, runs the tests, and executes the application check. The greeting includes the branch name so that branch-specific builds are easy to identify.

## Jenkins NodeJS configuration

The `Jenkinsfile` uses a NodeJS tool installation named `NodeJS-18`. Configure that exact name under **Manage Jenkins → Tools** using the NodeJS plugin. Alternatively, remove the `tools` block if Node.js and npm are already available on every build agent.

## Branch practice

- Create a `feature/login` branch and change the greeting.
- Create a `feature/payment` branch and add a related test.
- Open a pull request targeting `main`.
- Scan the Multibranch Pipeline and inspect the branch and pull request builds.

## Security

Do not commit passwords, tokens, or other secrets. Store credentials in Jenkins Credentials and take care when building pull requests from untrusted forks.
