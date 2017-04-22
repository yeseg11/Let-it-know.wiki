# Project Inception / Planning Page

### Process
our first step is to plan how our software should theoriticilly work and draw our systems and subsystems to understand the software design.

our second step is to list the API(s) that we would use and attempt basic code with them to understand their work, at the end of this step we would have a list of our chosen APIs.

our third step is to start developing the basic page design and a basic calendar and attempt the hardest part imagined - add a basic Facebook event handler.

our fourth step is to create permission database (or system) and combine it with event database (or system) and combine it to the basic page setup from the third step.

our fifth step is to enhance our previous engines and fuse them into one - our systems will also be more dynamic and their input will vary on database.

our sixth step is to add recommendations list and to add optional feautures (depends on time).	

### Initial Feature List

0. Make a basic design level including a basic monthly calendar

1. try to sync a non-dynamic facebook event page to the calendar

2. try to load the facebook page directly from a database and use the previous engine (level 2 engine) to load events to calendars


### Initial Planning

![Iterations Diagram](https://github.com/yeseg11/Let-it-know/blob/master/pic/New%20Doc%202017-03-08%20(1).jpg)

#### time Estimation:
1. Iteration 0 :  1.3.17-9.3.17 (only a few days) .
2. Iteration 1 :  [Meeting Summery ](https://github.com/yeseg11/Let-it-know/blob/master/docs/meeting.docx)

3. Iteration 2 :  estimated completion time- 3 weeks .
4. Iteration 3 :  estimates completion time- 4 weeks . 
5. Iteration 4 :  estimated completion time- 3 weeks . 
6. Iteration 5 :  last fixes and costumer installation- 3 weeks .(*if necessary)


### Risk Management

|   | Risk | Severity | Response |
|---|------|----------|----------|
| 1 | Unknown development environment| Medium | 1. Watching tutorials on Youtube.<br/> 2. Formal materials on the internet. <br/> 3. Consulting Dr. Yagel and Yaacov. |
| 2 | Low performance - server dealing with lots of requests | High | 1. Using firebase service as a stable platform.|
| 3 | Unsatisfied Client | Low | 1. Monthly meeting and monitor our progress. |
|4|Estimations|High|1. Pre-planned schedule<br/>2. Efficient time use<br/>3. assigning tasks according member's program abilities.<br/>4. Set goals and milestones. |
|5|Inexperienced team|Medium|1. Consult Dr. Yagel, Yaacov and Hadas.<br/>2. Share knowledge with other friends in class.|
|6|Changing in client's demands|Medium|1. Pre coordination in changes<br/>2. Write the client's requierments and let the client review it. After it's review, consider decline client's changes.|
|7|Disproportional requirements|High|1. Consider client's requierments and if needed decline.
|8|Complicated group dynamic|Medium|Be more patient and consider bonding activites.
|9|Tight schedule|Medium|Due to moe'd bet some of us is under high persure.

## Development
The software will be developed on Visual Studio Code IDE and Notepad++ and will be tested on 
Google Chrome browser and Apple Safari browser, our API will include calandar API that we will choose at a later step, our database and website will be hosted on Google Firebase server.

### Tools
The product will be delivered and distribute to the client via Firebase service.

### Version Control
Using a master and branches. Each megre will be test and verify no collisions.

### Coding Convention
Code share will be via Github
### Initial Architecture

![Deployment Diagram](https://github.com/yeseg11/Let-it-know/blob/master/pic/New%20Doc%202017-03-13.jpg)

### Testing Strategy

e.g., we will write a manual acceptance test script for every major use case and automated unit tests for core functionality.