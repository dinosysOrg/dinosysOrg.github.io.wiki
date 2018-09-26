# Why 1st Sprint important?
1st Sprint is the time team members start to work together. Hence, this is the time for PM/BA to get everyone on the same page and setup working environment. This will ensure the team to speed up faster and get higher efficiency.

# What to do during the 1st Sprint
Beside feature implementation that you should plan during normal sprint planning, here are the list of tasks you should also discuss and plan
![](https://2.pik.vn/201846a83009-9b21-4a6b-a156-b02182701505.png)
## Coding Convention Discussion
- The team will consist of different developers, who will have different coding style
- During the 1st Sprint Planning, you should ask developers to come up with a unified coding convention to make sure the source code is clean and won't face any related issues during later iterations
![](https://2.pik.vn/20186324a1c0-a92d-4a3f-bebf-81e48574e76f.jpg)
## Setup Github Repository
- This is not a PM/BA task but a good practice for project team to make sure all code are merged to proper branches
- There should be MASTER branch (for production environment), STAGING branch (for staging environment) and other develop branches
## Setup Staging Environment
- Getting staging environment ready after the 1st sprint should give PM/BA access to feature implementation quicker in order to test and feedback on date 1
- Depended on the project deliverable, staging environment should be setup on the same environment as production (On premise, AWS, Digital Ocean, etc.) so that team can reduce the time it needs to adapt to production deployment later in the project phase
![](https://2.pik.vn/20187a22ca50-16d8-4c74-92c3-6a19726f4fe8.png)
## Setup CI/CD
- CI/CD helps to automate deployment process so that new pull requests will be automatically updated in Staging environment
- Getting CI/CD earlier reduces the need for manual deployment and give PM/BA access to newest codes every time there are new pull requests to QA and verification
![](https://2.pik.vn/2018dac26343-21e3-4e60-9455-3201023c3a32.jpg)
## Setup Slack Bot
- Setup Jenkins integration with Slack will automatically post current deployment progress to Slack
- You can use this Slack channel to watch over the current progress easier
![](https://2.pik.vn/2018220749ba-7d53-4c0d-98dd-d6054357f42e.png)
## Bugsnag
- Bugsnag is the bug report tool that Dinovative uses to record crash events in different environments: Production, Staging, etc.
- Bugsnag is excellent in recording crashes in mobile application to give developers more insights of what happened and what needed to fix
![](https://2.pik.vn/201819cb77eb-ff04-4e04-8108-54510a70875b.png)