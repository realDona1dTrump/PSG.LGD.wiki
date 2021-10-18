## Domain/Problem Space

The problem space of this design is to help team members with diverse academic backgrounds and multiple professional skills to complete daily work or development projects in a remote and efficient way. Cross-department and cross-domain cooperation is a common phenomenon in current society. However, accompanying problems occur such as differences between the communication and understanding of teamwork, project tasks start at multiple time points, and other colleagues join the project in different periods, etc. The factors mentioned above will improve the difficulty of project management, reducing the working efficiency of the team and leading to the stagnation of the project and even failure. In addition, due to practical factors such as lockdown policies and quarantine measures during COVID-19, many groups are physically separated from each other to discuss or work together, which is also a mobile and social issue.
The purpose of the exploration of the problem domain is to help undergraduate teams with IT disciplines to achieve remote teamwork and complete course projects. By referring to the research results and technical implementation of the IT industry, feasible solutions are proposed combined with the needs and pain points of target users.

## Design Opportunity

Our design opportunity is to develop a platform that supports multidisciplinary collaboration. This platform can effectively manage various types of assets including codes, 3d models, texts, pictures, etc., and allows team members to macro-monitor the progress of each part of the task and conduct remote collaboration in the same file with a cloud drive and web-based editor. Users can also communicate and share files via our platform thereby improving the work efficiency of team projects.

## User Research

According to the literature review, Kanban is the best tool for managing project progress for small teams. In order to verify whether this result is also applicable to our target group, we put a questionnaire on the cognition and attitude of Kanban in 4 WeChat groups of IT students. By October 17, 2021, 22 questionnaires have been collected, with a recovery rate of 41%. As shown in the figure below, more than half of the participants are familiar with Kanban or kanban-like tools, and the vast majority said they are willing to try Kanban for teamwork. Therefore, Kanban or similar forms of tools are incorporated into our design solutions.

![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/1.png)
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/2.png)

After confirming our design concept, we further investigated the needs of users. First of all, in the previous survey, we have determined that the target user is the student who needs teamwork to complete the learning goal in the course. Therefore, we invited seven international students (including different nationalities and educational backgrounds) with experience of cooperating with course groups to conduct semi-open interviews. We try to obtain user needs from their feedback to determine the main functions of our products further.

![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/3.jpg)
 
After summarizing, we classified user needs into the following categories (the numbers in parentheses indicate the frequency of user needs in interviews):
 
File Sharing & Cloud Storage (4)
Real-time reminder (3)
Gantt chart (3)
Location & language change (3)
Whiteboard function (2)
Co-editing function (2)
Calendar tool
File and tasks association
Voting function
Document classification
Social function
Custom function
 
Through discussion, we decided to adopt the following user requirements:

**1. File Sharing & Cloud Storage**

We think this is a must-have feature for online collaboration. As a team, each member must submit their work to the platform to share with other team members and carry out the next step according to the submitted work content and progress.
 
**2. Real-time reminder**

The real-time reminder function is also essential because timely reminding team members of task changes and file changes facilitate team members to adjust their work plans.
 
**3. Gantt chart**

We adopted this suggestion at this stage because we believe that the Gantt chart is convenient for users to view the task's start time and end time, thereby helping them arrange their work plans more reasonably. But we cancelled this function in the following work; we will explain the specific reasons in the following content.

**4. Location & language change**

We fully understand the view that users work more efficiently in their native language. At the same time, we consider that the team members may be located in different time zones for various reasons, so their working hours are not uniform. Then, if users can check the local time in the area where the group members are located, they can avoid disturbing each other at inappropriate times.
 
**5. Co-editing function**

This function is an essential function of the online collaboration platform. Of course, we know that many software and media on the market have the same parts—for example, Google Drive and GitHub, etc. However, in our interview, users mentioned that switching back and forth between different software and platforms is very troublesome. It is often the case that the file is not found because it is not clearly expressed during communication， Which wastes a lot of time.
 
**6. Calendar**

Calendar functions, although gantt charts have similar functions. But we think that the calendar can add a personal work plan. There is a lot of room for customization. So we decided to add a calendar as an auxiliary tool for individual work.
 
**7. File and Tasks are associated**

Participants responded that other team members often did not know which task the file matched after they submitted the file. So we decided to associate the task with the file directly. When the user submits the file, the status of the job will also change accordingly.
 
**8. Social functions**

The reason for adding this feature is similar to the reason for the co-editing part. We decided to integrate these functions to avoid unnecessary repetitive work for users to switch back and forth between different platforms.
 
**9. Custom function**

We believe that each task has a different focus. Users may want to see more information or need more functions when viewing jobs in the Kanban interface. For example, when multiple people complete a task, they want to see the overall work progress and the completion of each member. So we decided to provide users with custom functions. They can freely add other content in addition to the essential information in the Task module.
 
We have given reasonable reasons for each user requirement that we do not adopt. Due to space reasons, I will not elaborate here in order. Take the need for 'document classification' as an example. After discussion, we believe that users would like to do document classification by themselves. They can create folders on the Drive interface to classify all files or create more subsets. And we believe that if files are associated with Tasks, there will be no situation where users cannot find the corresponding file. So we will not adopt it.

## Evaluation & Iteration
For evaluating the prototype, we used Think Aloud and Design Walkthrough and invited 9 participants to test our prototype. For the Design Walkthrough, we prepared several tasks for them, the tasks begin with the homepage. These tasks are:
1. From homepage to Kanban page.
2. Invite team members.
3. Split Kanban board and Drive.
4. Upload the files to Drive.
5. Check the calendar.
 
While our participants were doing the tasks, to get more insights, we combined with Think Aloud to encourage them to speak aloud their feelings and opinions about the prototype design.
 
We then got some feedback from our participants. First, most of them expressed that when they do the team projects, they always use 3-4 platforms for different purposes, such as WeChat or Messenger for communication purposes, Google Drive for sharing the materials or writing the report, Visual Studio code or Github for coding or code sharing, which would be not convenient for cooperating as a team. Thus, they appreciated such a single platform that could compile all these basic functions for doing the team project. Also, when they checked the Kanban board with the performance or progress of each team member and team project, participants expressed that this is quite useful since they could get the progress in a visualizing way. For the Drive page, participants considered this to be highly useful since they do not need to send the file or code to others and then wait for others to send their back since the file uploaded would be synchronized.
 
As for the Gantt Chart, participants did not regard this as a straightforward function, thus, we would dispose of this function for our design.
 
Overall, we consider our design success to a large extent, since our target users are university students, especially those who are studying Designing. The design is corresponding to the findings of the interview and empathizes with our participants, which is ‘one platform for all demand.


