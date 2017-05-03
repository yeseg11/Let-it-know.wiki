# **SDS - Software Design Specification**

##     1. Main Product Features & Capabilities

###     Introduction Document Goals

According to the use cases and the user stories we described on the SRS page before, we'll build a guideline scheme for our project.

This Document will describe the system architecture.

The goal of design page are:

* Preparation for the realization of our software.
* Help us to split the tasks of the implementation between team members.
* Checking correctness of software design.
* Save coding cumbersome
* Realizing preparation clearly code
* Focus on the developments we should think about in advance, before we start coding.

In this document you will find several diagrams: Deployment diagram, CRC Cards, Class diagram and state chart.

 ### Capabilities:

|   | Main ability | Description | Risks |
|---|------|----------|----------|
| 1 | Distribution| Using distributing platforms such as Firebase. This is the platform that we will use during the development, it can be a different one than what the organization will want in the future. | High |
| 2 | Sign-in | the administrator can sign in to the service using username and password that we provide, and action | High|
| 3 | Add permissions to the system   | The administrator can add permission to sync the app with the Facebook / Google calendar page of an organization that wants to. | Medium |
| 4 | Deleting permission from system  |  The administrator can download permission to sync the app with a Facebook / Google calendar page for an organization.  | Medium |
| 5 | Add to recommendations list | The administrator can add a recommendation to the list of recommendations published in the app. | Medium |
| 6 | Deletes a recommendation for the list of recommendations | The administrator can delete a recommendation from the list of recommended recommendations in the app. | Medium |
| 7 | Add event | The Facebook / Google Calendar Manager of an organization adds an event to the organization's calendar that syncs with the app, if authorized. | Medium |
| 8 | Using App | User can view events synced with the app, switch from monthly / weekly / daily view mode, select an organization's event view, and view the list of recommendations. | Low |

## Related Documentation

[SDS Review summary](https://github.com/yeseg11/Let-it-know/wiki/SRS) <br/>
[team](https://github.com/yeseg11/Let-it-know/wiki/Team)

##     2. UML Modeling

* ### Class Diagrams: Present class diagram of the DB
![](https://github.com/yeseg11/Let-it-know/blob/master/pic/sds%20uml.PNG)
* Deployment Diagram: Description of visualize the topology of the hardware and devices of system where the software components are deployed.
![](https://github.com/yeseg11/Let-it-know/blob/master/pic/Deployment%20Diagram.png)

* ### CRC Cards: show the class responsibilities and other classs connection.

![](https://github.com/yeseg11/Let-it-know/blob/master/pic/CRC%20-%20All.png)

* ### Class Diagrams: represent the object oriented view and classs asssociations of a system.

* ### State Charts: Describing behaviour inside the application.<br/>

* ### Behaviour
#### Display Behaviour 
![](https://github.com/yeseg11/Let-it-know/blob/master/pic/State%20Chart%20-%20Display.PNG)
#### Users Behaviour
![](https://github.com/yeseg11/Let-it-know/blob/master/pic/Sequence%20Diagram.PNG) 


##     3. Persistence

All the data will be saved on Firebase DataBase.
Data store structure: 
* /Crds/ will store the user database to let the manager change and view all the users ("control") as required.
* /Users/ will include all the connections between user and it's allocated color.
* /Facebook/ will include all the facebook pages included by user and the user that added that facebook page.
* /admin will store a viewable form to all the users to know who's the admin ("control") as required.
* /names/ will store any connection between a user and a possible nickname for it.

Firebase Auth will store the authentication tokens and username databases required for the login command. 
  
## 4. Non-functional Requirements

* The application will support a 60 days ahead display.
* The administrator will log in on a seperate session.
* Firebase and Facebook response time will be quick.
* The system will integrate with Firebase database.
* The user interface will be simple and intuitive for use.
* The user will not need to register to the system.



## 5. Risk Management

|   | Risk | Severity | Probability |Response |
|---|------|----------|-------------|---------|
| 1 | Unknown development environment| Medium | 2 | 1. Watching tutorials on Youtube.<br/> 2. Formal materials on the internet. <br/> 3. Consulting Dr. Yagel and Yaacov. |
| 2 | Low performance - server dealing with lots of requests | High | 1 | 1. Using firebase service as a stable platform.|
| 3 | Unsatisfied Client | Low | 1 | 1. Monthly meeting and monitor our progress. |
| 4 | Estimations | High | 1 |1. Pre-planned schedule<br/>2. Efficient time use<br/>3. assigning tasks according member's program abilities.<br/>4. Set goals and milestones. |
| 5 | Inexperienced team | Medium | 2 | 1. Consult Dr. Yagel, Yaacov and Hadas.<br/>2. Share knowledge with other friends in class.|
| 6 | Changing in client's demands | Medium | 1 | 1. Pre coordination in changes<br/>2. Write the client's requierments and let the client review it. After it's review, consider decline client's changes.|
| 7 |Disproportional requirements| High | 1 |1. Consider client's requierments and if needed decline.


## 6. User Manual

[User manual](https://github.com/yeseg11/Let-it-know/wiki/user-manual)

##     7. Initial Test Plan

This is an initial test plan. This plan will be change through the development process.<br/>

* Accessing from different browsers .
* Predfined Facebook page for test use .
* Choosing the program language and the IDE to work with . 
* Choose a testing envoirment for the Calendar API .
* Username/password for adminstrator stored in Firebase database.

