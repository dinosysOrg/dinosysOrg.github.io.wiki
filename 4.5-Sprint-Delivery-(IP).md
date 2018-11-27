# What is Sprint Delivery?
- At the end of the Sprint, you need to release all developed features to production environment. It's the Sprint Deployment.
- Depending on the designated environment, it'll take some times for developers to deploy all codes so you should plan it properly.

# Release Note
- PM/BA should prepare the Release Note to announce all new features and bug fixes during the Sprint to show the work your team is doing and how it's progressing toward project milestones
- This document also serves as the reference for the team to go back and see what was done in specific releases.
For Release Note template, please visit: [Release Note Template](https://github.com/dinosysOrg/dinosysOrg.github.io/wiki/Document:-Release-Note-(IP))

# Delivery Procedure
## Staging verification
- PM/BA must make sure that all tickets under the developing sprints are well tested on staging, verified by partner and ready to be deployed
- If there are still on going bugs, the delivery process should be on hold until all bugs are fixed (We don't want to release a buggy system to partners)
## Mobile App build (For project with Mobile Application)
- If unit testes are included in the development, it should be execute prior to the release
- CI/CD will run all unit tests and automatically build two applications (Android/iOS) to submit to Appstore/Play Store
![](https://2.pik.vn/2018ac3e208e-748f-402c-856d-8d59fdb1d867.png)
## Appstore/Play Store Release Request
## Appstore
check link
## Play Store
check link