# Needless to emphasize the importance of QA, when should PM/BA start testing?
- During the Sprint, PM/BA should start testing as soon as the feature is ready on Staging environment
- In Jira active sprint, these features are listed in QA column
![](https://2.pik.vn/20188a969bcb-3356-4ac5-b9b9-478ab623420b.png)

- The sooner you start QA, the lesser task loads you will have during the Sprint conclusion. It also helps developers to fix the bug faster since they still have fresh-mind instead of waiting until the end.

# What to do with detected bug?
In case you detect an unexpected behavior (Bug), you should raise a Jira bug ticket
![](https://2.pik.vn/20181acb30c3-9034-4fd3-9749-4afd87ce74cb.png)
The ticket should explain carefully:

* **Environment: Admin Portal, iOS, Android, Web**

* Steps to reproduce

* **Actual behavior**

* Expected behavior

In Jira, you can fill in like this:
* Summary: [iOS] Crash when click ABC
* Description: Go to screen A, fill in info, submit -> crash
* A screenshot of error message or screen prior
![](https://2.pik.vn/2018162264aa-435a-4862-b0e9-d656a6f4c12d.png)

After raised a ticket, you can drag it to the active Sprint and assign to suitable developer to fix the bug

## A feature ticket is QA passed only when all developments are completed and bug free!