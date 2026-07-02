Designed and implemented a complete CI/CD (Continuous Integration/Continuous Deployment) pipeline for a Django REST API, automating testing and deployment using GitHub Actions and Heroku.

Built a Django project from scratch with a REST API endpoint and wrote automated unit tests using Django's built-in testing framework
Configured a GitHub Actions workflow (YAML) with two dependent jobs: a test job (setting up Python, installing dependencies, running automated tests) and a deploy job that only triggers on successful tests
Set up automated deployment to Heroku using the Heroku CLI, authenticating securely via GitHub Secrets (API key, email, app name) rather than hardcoded credentials
Configured pipeline triggers on push and pull request events to the main branch, ensuring every code change is automatically validated
Debugged and iterated on pipeline failures directly from GitHub Actions run logs, successfully achieving passing test and deploy stages
[CI CD PROJECT.pdf](https://github.com/user-attachments/files/29616573/CI.CD.PROJECT.pdf)
