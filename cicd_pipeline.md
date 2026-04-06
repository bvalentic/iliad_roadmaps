# CI/CD Pipeline

Each application in the Iliad system will need a consistent CI/CD pipeline in order to deploy consistently.

## Pipeline Steps

(Unordered list for now; will switch to ordered list once it's closer to complete)

- Pull request, or main branch is merged
- Build and compile app for errors
- Scan for accidental secrets, etc.
- Run unit tests
- Pull config from Config Manager
- Pull env variables from Environment Manager
- Pull IaC file; compare with old and build new if needed
- Build in single container
- Run integration tests
- (Manual step?) Blue-green deployment
- Get confirmation from health checker
