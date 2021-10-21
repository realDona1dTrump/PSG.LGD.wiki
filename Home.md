![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/LOGO.jpg)

## Domain/Problem Space

The problem space of this design is to help team members with diverse academic backgrounds and multiple professional skills to complete daily work or development projects in a remote and efficient way. Cross-department and cross-domain cooperation is a common phenomenon in current society. However, accompanying problems occur such as differences between the communication and understanding of teamwork, project tasks starting at multiple time points, and other colleagues joining the project in different periods, etc. The factors mentioned above will improve the difficulty of project management, reducing the working efficiency of the team and leading to the stagnation of the project and even failure. In addition, due to practical factors such as lockdown policies and quarantine measures during COVID-19, many groups are physically separated from each other to discuss or work together, which is also a mobile and social issue.
The purpose of the exploration of the problem domain is to help undergraduate teams with IT disciplines to achieve remote teamwork and complete course projects. By referring to the research results and technical implementation of the IT industry, feasible solutions are proposed combined with the needs and pain points of target users.

## Design Opportunity

Our design opportunity is to develop a lightweight platform that supports multidisciplinary collaboration for the undergraduate community. The platform effectively manages all types of assets, including code, 3D models, text, and images, allowing team members to macro monitor the progress of various parts of a task and collaborate remotely in the same file through cloud drives and web-based editors. Users can also exchange and share files through our platform, thus improving the efficiency of team projects.

![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E7%AB%9E%E5%93%81.jpg)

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

![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/4.jpg)

We have given reasonable reasons for each user requirement that we do not adopt. Due to space reasons, I will not elaborate here in order. Take the need for 'document classification' as an example. After discussion, we believe that users would like to do document classification by themselves. They can create folders on the Drive interface to classify all files or create more subsets. And we believe that if files are associated with Tasks, there will be no situation where users cannot find the corresponding file. So we will not adopt it.

## Interactive Instruction
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20211022010030.png)
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_202110220100301.png)
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_202110220100302.png)
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_202110220100303.png)
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_202110220100304.png)
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_202110220100305.png)
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_202110220100306.png)
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_202110220100307.png)
![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_202110220100308.png)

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



## Worklist

Hanwen:
Hanwen set up the direction of the group project via desk research. Conducted several user interviews, created the original wireframe. Hanwen also made a contribution to the Figma prototype and the concept proposal. As the group leader, Hanwen also scheduled and organized the activities for team PSG.LGD. Besides, Hanwen was the host in both Stand-Ups and made the promotional video for TeamUP.

Bingxuan:
Bingxuan took a lot of effort in the Hi-Fi prototype making, he contributed the “Domain Research” section in the concept proposal and the “Problem Space” and “Design Opportunity” section in the Wiki Page. Bingxuan also contributed to the Poster and conducted user research.

Yongbo:
Yongbo is one of the main code contributors to our Proof of Concept Prototype. Before starting coding for TeamUp, Yongbo studied our technical needs. And designed the goal and flow for the Proof of Concept Prototype and realized many crucial functions including getting users local time in their OS via JavaScript.

Xiao Liu:
In the phase of desk research, Xiao studied a huge amount of pre-existing products and extracted functions we might need. Xiao designed the questionnaire for our interview and the methodology of the upcoming user research and the evaluation method. Xiao analyzed the qualitative data for our team, and also contributed to the concept proposal, poster, and the “User Research” “Evaluation” “Iteration” section on the Wiki page.

Rui Gao:
Rui made a contribution to the Med-Fi and Hi-Fi prototype design and conducted several user interviews. Rui also analyzed the quantitative data and qualitative data with Xiao and joined the poster making. In the report, the “Evaluation” and “Instruction” section is made by Rui.

Yamin:
Yamin is another code contributor for the Proof of Concept Prototype. Followed by the instruction from the design team and the Hi-Fi prototype on Figma, Yamin set up the frame of TeamUp with Html and CSS, including frames like Kanban, Calendar, Chat, and functions like the split-screen. Yamin also designed the flow of Proof of Concept Prototype with Yongbo, making it more streamlined and straightforward.

## Statement of Novelty
During the final demonstration, we received a lot of feedback illustrating that they couldn't see any difference between our design and the existing product. Therefore, we have compiled the unique points of the design concept below.

1. Design for students

According to our findings (see the User Research and Evaluation section for details), kanban is the most suitable presentation for small-scale teams. In addition, through the analysis of competitive products, we find that the main audiences of most online collaboration platforms in the market are business teams such as enterprises. There are differences in needs and preferences with our target users -- students, so we streamline many functions and redesigned some functions to ensure that our products are more suitable for student teams working on course projects.

2. Split-screen design

Based on the user survey, the current situation of the student team is to use many collaborative platforms for course projects. They complain that on multiple platforms to switch back and forth will cause plenty of unnecessary trouble. Communication also can appear deviation. So we integrate many functions and strengthen the function of the split screen in order to solve this problem. This function is the existing product.

3. The time zone and language feature

Many target users express a desire to change the language used by the collaboration platform because it is more efficient to work in a native language. So we add a link between the location feature and the default language, meaning that our product would change the language based on the location. In addition, the time zone of teammates is displayed to avoid disturbing each other at inappropriate times.

4. Associate Drive with Tasks

Each task in the Kanban interface displays the file associated with it. As a result, team members can view the files for each task directly in the Kanban interface, increasing productivity. We solved the problem mentioned by the interviewee that due to too many project files, each member could not find the files properly if they did not do a good job in document classification.

## Poster & Promotional Video

![](https://github.com/realDona1dTrump/PSG.LGD/blob/main/Wiki_images/%E6%B7%BB%E5%8A%A0%E6%A0%87%E9%A2%98.png)

Youtube: https://youtu.be/TmvrwKlb3us
