# What is the Sprint Estimation?
It's the meeting for you to present the list of backlogs that are already prepared and ready to be developed so that you can collect their estimations to plan next iteration.

By **PREPARED**, it means a backlog should have:
## STORY
- It should have a user, the action and the purpose
(You can write a story in the form: AS A **USER**, I CAN **DO SOMETHING**, SO THAT **PURPOSE**)

- The detailed user flow of the story
![](https://2.pik.vn/2018767547bc-75b4-40f7-8456-6c041cba0642.png)

- If it's a Front-end story, it should have a UI design
![](https://2.pik.vn/20181c027530-6aa8-46c0-95cd-a4b15ce9842b.jpg)

## TECHNICAL TASK
- If it's a technical task, it should explain the work and why the team should do it
(Technical tasks can be refactoring, integrate API, prepare Staging server, etc.)
![](https://2.pik.vn/2018e3a70433-9570-4045-aafe-a5d07539257e.png)

## BUG
- Explanation of current behavior and expected behavior
![](https://2.pik.vn/2018b97fa911-6f00-468d-aefc-432ea077a8c9.png)

# When does PM/BA conduct Sprint Estimation?
Sprint Estimation should be conducted during the prior Sprints to estimate upcoming backlogs so that you can discuss and plan next sprints with Product Owner properly
![Estimation1](https://2.pik.vn/2018df1d68e1-ddcc-4359-a258-7cbfc1aa62fc.png)

# How to conduct Sprint Estimation?
- Sprint Estimation should be planned and sent calendar invitation to every member of the team
![](https://2.pik.vn/201884df014d-9678-4976-8758-f7f9e1fd405d.png)
- At the meeting team, you must gather everyone to the meeting room
- For each backlog, you must present: purpose, user flow and UI design of the backlog to make sure all members understand what need to be developed and how the team should approach the task
- It's very common that a backlog will need to break into **subtasks** -> Frontend task, Backend task, Mobile task
## Rule of thumb when you should break subtasks:
![](https://2.pik.vn/201811fd28b2-86a4-4f9f-95a9-2d89aa3acc6b.png)
- If story has different component: Backend, Frontend Web, Mobile
- They have the same component but can be done in parallel aka two BE developers can work in parallel to complete a story
- There are APIs: BE prepares API, FE integrates API from BE
## Estimation Gather
- Developers will estimate how long it should take to complete the task by **HOUR**
- At Dinovative, the estimation **MUST** include all times it take for the feature to be ready in Staging. It means from RESEARCH, CODE, CODE REVIEW, UNIT TEST, PULL REQUEST, DEPLOY, etc.
![](https://2.pik.vn/2018e1ff4d50-e1c3-4cd2-b57e-b7e207331c96.png)
- The final number **MUST** be agreed by all members. If there are discrepancies, you should ask for reasons so all team members can decide on the agreed final estimation.
- Final number will be written down to Original Estimation in the Jira ticket
![](https://2.pik.vn/20180920e63d-763d-43e4-ab94-4487a25cb9d9.png)
- If the backlog has subtasks, you only need to submit into subtask Original Estimation. All subtasks estimation will accumulate into backlog estimation.