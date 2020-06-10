Welcome to the TanksGame wiki!

# Executive Summary
Let’s go back to the days, the simpler days, where technology was on the rise, where games were starting to get picked up in speed, all those “retro” games that were engraved into the hearts of many till this day. Our organization wishes to recreate that nostalgic feeling back in the days and one way of doing it is to revive one of the older games to fit with the audience of this day and age. 

This project is to highlight how a simple tank game from the past can be revived into a game that younger generations will play with joy and older generations to experience in nostalgia. The purpose of this project is to revive a retro tank game by adding interesting features and add-ons. This report will summarize how the team envisions the coming project process as well as some predictions of what is going to happen. The project is aimed to take place in the span of around 5 weeks. This project can benefit a large audience apart from the teenagers and kids including many adults as this game will bring much nostalgia to many adults who played it back in the days. 

In the original tank game, it is a 2-player game where each player would control a tank and try to shoot each other in three different maps. The game ends if one of the players’ health points has gone down to zero. In terms of the way the tanks shoot, each tank has 2 different kinds of weapons, which are unlimited bullets that would only deal with 5 damage and 5 initial missiles which will deal 15 damage. All the controls that are used during the gameplay could be done by keyboard keys.

To revive young generations’ excitement, interest, and passion towards the retro game, the program needs to be improved. In this project, the organization would use the Disciplined Agile Delivery (DAD) process framework as the software development process to ensure the quality of the improved program, which the program would accurately fulfill the stakeholders' needs and customers’ requirements. Basically, DAD is a learning-oriented hybrid agile approach, which tends to focus more on people, goals, enterprise, and the solution, to solve an IT problem. It is a unique framework as it adopted some best practices such as scrum, extreme programming (XP), Agile Modeling (AM), and Unified Process (UP). Not only that, but there are also various goals required to be achieved in the three phases in DAD, which are the inception phase, construction phase, and transition phase. Therefore, using the DAD framework would surely help the organization to achieve the goals and vision in this project.

# Problem
Currently, the gaming industry, together with technology, has been growing rapidly throughout the years. In fact, there are hundreds of games being developed and published to the public every single day. With the enormous amount of games being exposed to people, especially children, and teenagers, they are able to try out different games whenever they want through various platforms. Eventually, this would cause them to not know the original gaming culture and environment, as they might take all the games which spent countless developers' time to develop for granted. Through the product that the team is going to promote, the organization wishes that the new generations of gamers, which would be the teenagers and children, could have a chance to try out one of the classic games in the past, and even appreciate the effort of the developers on evolving games and technology throughout the years. Even more, the organization aims to help the users to maintain the great gaming culture which has been shown in the past through the product. If this product becomes a success, it would not only bring benefit for the organization such as the organization would be hyped on developing more games and having more influence in the gaming industry, but eventually, the entire game industry would also be benefitted as people would appreciate their efforts on developing great and meaningful programs. 

However, the product which the organization is going to promote is an existing program and currently has some limitations. One of the limitations of the original program is that the direction of the tanks is fixed during the gameplay. This causes the tank to face another tank at a specific angle to deal with damage on the other tank, which would be time-consuming. Besides that, it would be boring if the game is just about two tanks chasing each other. 

Therefore, the organization intends to improve the product by improving the functionality and performance of the game. One of the improvements that the organization would make on the game is that the organization would let the tanks to able to change direction during the gameplay. To improve the entertainment of the problem, several features could also be added into the program, such as adding a limited-time weapon which have the ability to immediately kills the opponent when the weapon hits the opponent, implementing power-ups that could be collected by the tanks to increase its damage power or speed, and the ability for the tanks to plant mines. The game could also be extended when it is upgraded into a 4-players game with more maps available to be chosen as the battlefield. 

When the improvement is done and validated by the product owner, it would be deployed to attract more people especially teenagers and children to play. From there, it would prove that the problem which has been stated has been solved and the software development process which the organization had approached is considered a success.

# Initial architecture
## Model-View-Controller as the initial architecture
As the initial architecture of this project, the Model-View-Controller (MVC) model will be implemented when developing the solution as it would help to smoothen the team’s workflow. The main idea of the MVC model is to separate different parts of the application to 3 main components, which are the model, view and controllers. The main reason for going with this model is the ability for the team to simultaneously develop the program while being less likely to hinder each other’s workflow. This is because the model requires different parts of the program to be divided based on the 3 main components listed before and such configuration, allows a reduction in dependency between the different components of the program, which in turn allows the team to work on their own parts of the program without too much reliance on other team members to complete their part before getting started. Furthermore, this clearer separation will be beneficial during the testing phase, as it allows the team to test out each component as itself and prevent any dependency between the components during testing.

In the case of the program, the model portion of the program will be portrayed by the classes that will store the data throughout the program’s operations. The “View” portion will be portrayed by the main user interface of the program, specifically the graphical user interface (GUI) that the user will be interacting with the entire time. As the base program already has a GUI in place, the team will work from there to further enhance the GUI, which will enhance the user experience of the program. Lastly, the “Controller” portion of the model will be accepting the user’s input and showing the outcomes of their inputs. An example of this would be through the movement of the Tank in the game, which is controlled by the user through the arrow keys and each action will output a different outcome to the tank’s location.

## Initial workbench
The team would be using a product that is already commercially available and make further enhancements to it. In this case, the team would base their work on the given Tank Game solution found from a GitHub repository and build ideas around the current solution. As the available solution has already got the fundamentals of the game in place, the team could focus on further enhancements for the game and fix any bugs or issues that may arise from the original game. 

## Modelling solutions
In terms of the modeling solutions, the team plans to implement the UML component diagram as this entire project would come in the form of software and there would be no hardware component to it. Therefore, the team plans to use this modeling solution to map out new classes in the program to be implemented and define their relationship with the current classes available. At the same time, the team is already familiar with this modeling solution and thus, it could easily be integrated into their workflow.

However, the team may not necessarily stick to this solution for the entire time and would have to come out with some alternatives if there are other issues that may occur. Therefore, an alternative solution is to use free-form diagrams, which are a lot more flexible as it allows the team to explore different parts of the solution in a collaborative manner. Therefore, it could easily work as a fallback plan if the team were to model out parts of the program that were not initially thought of. At the same time, the team can easily use this solution when explaining their ideas on the implementation of a system.

## Modelling strategies
In terms of the modeling strategies, the team would opt for informal modeling sessions as there are only 4 members working in the team and there is not really any need for regulations to be set in place during those meeting sessions. At the same time, this strategy allows for more flexible communication with the stakeholders and enables the team to collaborate freely in modeling the product solution. Despite the disadvantage being that this strategy may not motivate the team to cover every issue, the team lead will be elected as the facilitator for each modeling discussion session to counteract this problem.


# Scope/initial requirements
The expected scope for this project is not too big. The software solution developed must be able to run and deploy . A number of new features must be added into the game before the deadline hits. The max number of features to be implemented into the game is 15. 

There are several major stakeholders involved in this project, along with their goals in this project, namely
* Product Owner: Provide necessary funding to the development. Provide constructive feedback and requirements to the team.
* Development Team of 4 members: Develop a solution that the product owner wants and the users enjoy using.
* User: Enjoy playing the game and provide constructive feedback.

The main limitation of this project is the available time for the development team to develop the project solution. Therefore, once the project deadline hits, the team will not continue with the development of this project anymore.

If there are any changes to the initial requirements, the appropriate change management functions will take place.

The list of features to be implemented in the coming two sprints:
* Change the direction of the tanks
* Add a limited time power-up weapon
* Implement 4 player mode with bigger map
* Implement treasure hunt mode
* Implement power-up which increases the strength or speed of the tanks
* Implement collision effect on the tanks

Use Case Diagram:

![UCD](https://user-images.githubusercontent.com/43836186/82136790-b5e2ec80-9843-11ea-960b-7e4b9958a5e3.PNG)


# Release plan
The image below shows the release plan for the program, which is created from the Gantt Chart. Based on the chart, it could be seen that there would be 5 weeks in total and they are separated into 3 different phases, which are the inception phase, construction phase, and transition phase.

![ReleasePlan](https://github.com/alvinsimzx/TanksGame/blob/master/img/ReleasePlan.png)

# Risks 
The table below shows the list of possible critical project risks that the tea might face along the way. The table is made in accordance to the DAD framework where it includes the the risk, mitigation strategy, probability of the risk happening, and the impact and magnitude that it will bring.
|Risk | Mitigation strategy / Contingency plan| Probability (%) | Impact (1-10) | Magnitude |
| --- | --- | --- | --- | --- |
|The program may not be able to be completed on time | The team should set deadlines for each goal and carefully plan for a schedule to keep track of the deadlines that have to be met for each goal| 80 | 10 | 8 |
|Some teammates may not be able to do their section of the work due to difficulty in figuring out the codes | Other teammates have to be helpful and be ready to help others as well as ask for help. The team lead should also periodically ask for status updates | 60 | 8 | 4.8 |
| The project owner may not be able to understand the features being developed | The team should make an effort in doing good documentation while developing the project so that the project owner can stay up to date about their product. | 60 | 6 | 3.6 |
| There may be some internet connection issues that may affect the progression of the project | If such scenario happens, the team member facing the problem should call their teammates to tell them of their current situation so that the team can cover up or come up with another plan to accommodate for the loss. | 50 | 7 | 3.5 |
| Some members may not be satisfied with the decision made | A consensus must be achieved after every meeting or decision made so that everyone is on the same page. The team lead should ensure this by bringing up the question if everyone is accepting with the idea.| 30 | 2 | 6 |
| The planning process may not go well which may affect the end product | The team should take time in preparing for the project and carefully coming up with design plans to avoid any issues that may occur that will disrupt the outcome of the intended results. The plans should be documented as well and be referred to periodically. | 60 | 9 | 5.4 |
| Sudden appearance of unidentified issues halfway through the project | Try to prepare for the worst possible outcome for the project and try to think bigger of other possible outcomes apart from just one scenario. | 30 | 4 | 1.2 |

# Assumptions
## Key assumptions and decisions
a. The project’s cost will not change from the initially stated cost.

b. The initial list of extensions of features is subject to more additions or can be reduced.

c. The project will follow the Disciplined Agile Delivery method throughout the project’s lifespan

d. There will be no changes made to the team working on the project.

e. The solution will be built on C# and new libraries may be added based on suitability

f. The solution will be worked on by the team members on a shared GitHub repository throughout the period.

g. The scope of the project will not change from the initial scope set

h. The same team will be working on the project throughout the entire Disciplined Agile Delivery period


# Software development process
For the software development process, the team is to follow the DAD framework whereby it follows a series of phases. These phases include inception phase, construction phase and transition phase. Each team member will be involved in all phases as part of the development process.

The first phase is the inception phase. The inception phase is the very beginning of a development process. The inception phase generally is composed of setting the objectives and vision of how the project is going to turn out. Apart from that, the team will also have to identify some other factors related to the project such as the business problem, architecture, scope, release plan, risks, assumptions, team makeup, communication plans and escalation procedures. The team will have to make some documentation noting all these factors to be communicated with the product owner and stakeholders.

Later on, once the project is approved, the team can proceed to the construction phase which is the phase whereby the team will start actually developing on the software at hand. First, the team will have to prove to the stakeholders that the architecture of the project is functional. After that, the team will start adding features into the game such as making the tanks move in different directions, making different modes, etc. After that, there may be some changes to the implementation of the programme and therefore, the team must address the changes highlighted by stakeholders during this phase. During the last part of the construction phase, the team will have to evaluate the project to determine if it suffices the requirements given by the stakeholders, if not, the team will have to add or change the items in the project until the requirements are satisfied.

Last but not least, the team will need the project to be sufficiently ready for deployment in the transition phase where the product will generally be transitioned from the developers to the stakeholders. This means that the team will have to ensure that the product is consumable by the clients and ensure that they are ready to accept the product as the solution. If all goes well, the product can then be deployed into use.

![XX](https://user-images.githubusercontent.com/43836186/81886125-7c557b80-95ce-11ea-814a-7032149323c6.png)

# Other project details

## 1. Team makeup (resourcing plan)
The team will consist of 4 members, Elwin, Alvin, Thon, and Chan, one of which will be elected as the team lead, and also the architecture owner, and the rest would be the team members assisting the team leads in developing the product. Work will be split evenly amongst the team members. The team will have to respond to the project owner who is the lecturer of this unit.

The project will consist of a variety of people in many different roles. As mentioned before, the lecturer of this unit will act as the product owner, who will have a set of requirements that have to be fulfilled by the team working on the project. Furthermore, the architecture owner of this project will be the original owner of the Tank Game. This is because the person in question has the initial implementation of the Tank Game project and the team will be making improvements over the original version of the game. 

In terms of the team working on the project, Elwin will act as the team lead and the architecture owner. His main role is to communicate with the product owner throughout the weeks and announce any feedback on the current project’s progress to the team members. He is also responsible for facilitating the development of the project with his team members. The rest of the members will work throughout the weeks to implement the needed features of the program based on the requirements and scope that was set.

In terms of resources, the team has to first decide on what existing game in GitHub that the team wants to improve. After that, the team will have to appeal to the project owner to evaluate that the selected game is appropriate for this project. A project vision is to be made to further elaborate on the intended project planning phase. After the inception phase, the team will require the necessary hardware to carry out the project such as laptops, internet connection, and electricity. The team will then have to work on the same GitHub repository for version control, create Trello boards and Toggl to keep track of the progress of the team. Constant documentation is to be made by the team during the entire process of the project.

## 2. Communication plans
The main channel of communication between the team members would be through various online platforms, such as Skype and Slack. Generally, the preferred way of communication between the team would be face-to-face communication in a shared environment as it is deemed the most effective kind of communication since everyone in the team would be physically present and are able to hear ideas in a direct sense. However, the current pandemic situation does not allow this method to be utilized as everyone in the team is confined to their homes and it is unknown when a physical face-to-face meeting can actually be held. Therefore, the team will have to look into various ways that can simulate such similar communication environments and that would involve the use of various online messaging and conferencing platforms. 

The team plans to use online video chat platforms, such as Skype, to host weekly meetings that would be aimed to help the team understand the week’s task as a whole as well as allow each team member to voice out their suggestions on any issues that need to be looked at. These weekly Skype meetings will have to have a specific date and time in each week that suits every team member’s schedule.

Besides normal meetings, the team will use business communication platforms, such as Slack, as a channel to inform everyone in the team about any incremental updates or any issues that require some attention. At the same time, Slack would allow the team to easily collaborate on solving issues regarding the product through its various code sharing features. 

In terms of shared work environments, the team will also be sharing a single GitHub repository to work from, whereby each member would be working from their own working branch directory. GitHub’s wiki feature would also enable the team to provide any explanations on the work that they have completed, which will help other team members in the future who wish to make changes to the program and requires some form of documentation to read from.


## 3. Escalation procedures 
As a team, we understand that people and teams do not always work well together. Therefore, an escalation procedure is essential to escalating the issue to the superior for resolution.

When a certain project stakeholder is not willing to or is not able to do a certain activity he or she is responsible for, it is advised that he/she should seek help immediately in the team chat and the team leader should respond and seek a solution immediately. At this stage, any team members that could provide a solution are all welcomed to provide one to ensure the smooth going of the project.

If an issue or a suggestion arises that the team leader could not decide on, a voting process should be held to ensure everyone voice out their opinions, cases with more votes win.

If a team member could not contribute anything to the project for a long time, the team should consider having him or her removed from the team.