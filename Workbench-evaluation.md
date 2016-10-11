This page describes the plan for evaluation of the workbench.

## Goals
The goals of evaluating the workbench is to understand the needs of the researchers, to build the product according to their needs and to be able to verify that the product fulfills the needs of the researchers. Furthermore, user involvement in the early stages of the development lifecycle, often has positive results, in terms of success of the system as well as user satisfaction [1], although more recent empirical research regarding user involvement is not always positive. 

## Identified stakeholders
- Users: MOOC researchers at TU Delft WIS

## User interviews and involvement
During the beginning of the implementation phase, user interviews will be done to establish the current way of working for researchers. This helps to identify the points upon which the workbench can improve the most. 

Especially important to identify is first to establish the need for sharing: Do researchers currently feel that they are often replicating work? What is the current way of dealing with that: Do they ever re-use code from their own experiments or from other researchers? How are researchers currently sharing experiments or common functionality?  Are they satisfied with that process or does it lead to problems? If so, what kind of problems? What are the difficulties in that procedure? 

Based on the answers to these questions, the final feature set of the workbench will be determined and the high level objectives of the workbench will be set. After the implementation phase is then complete, users will be invited to test and use the system in a real-world environment. A new user interview is performed after a certain period of time in which the researchers were able to test and use the system. Then questions are asked such as: How satisfied are you overall with the workbench? Does it make sharing of scripts easier? Does it make creating a MOOC experiment easier? Do you feel more productive with the workbench? This way both the situation before and after can be compared and it can be determined if the workbench fulfills its high level goals and is indeed useful. 

Taking away these problems is one thing, but it is important to make sure that the user can work in fact more efficient with the workbench. For this reason, I propose to also ask during the user interview the question to estimate how much time is spent on integrating someone else's code into their own MOOC experiment. Afterwards, with use of the workbench, we can ask that question again. This provides a clear measure to find out if the workbench allows to share experiments more easily.

### Which users and at which stage?
The literature does not describe how to select the users needed for user interviews. According to [2], in which the authors reviewed a large number of user involvement studies over the past couple of decades, anyone can be involved in the software development part and no method for user involvement identification is given.

Regarding the stage of user involvement, most studies in the literature review of [2] found a positive effect to involve users during the design phase (20 percent), followed by the requirements analysis phase (13 percent), followed by the implementation phase (8 percent). Each stage might mean different levels of participation for optimal benefits towards system success. A large number of studies does not mention during which stage user involvement is useful. 

A separate aspect of user involvement is during the testing phase, but many studies did not focus specifically upon this type of involvement. The authors of [2] conclude that there is "no compelling evidence in the empirical studies that would illustrate with absolute certainty which phase(s) of SDLC user involvement is most effective".

### Benefits
According to the literature review [2] the benefit of user involvement is mostly found in 'user system satisfaction', 'a better understanding of user requirements' and 'improving the quality of resultant application'. [3] also shows that user involvement more often leads to system success.

### Challenges
The challenges identified by the literature review [2], are lack of motivation, for example users might not be interested to participate or get involved into the project, and problems with attitude and behavior. Also, problems that might arise due to user involvement are a negative attitude, the expectations of the users that might become unrealistic, misunderstandings between users and the developers and conflicts [2].   

### Degree/level of user involvement

### Methods

### Questions
- Could you describe the steps in which you design/set-up/work on a MOOC experiment?
- Do you use or are you familiair with a version control system, for example git?
- Do you currently feel that you are sometimes replicating work of others? 
- Do you ever re-use code from you own experiments or from other researchers? If so, what kind of code?
- How are you currently sharing experiments or common functionality? 
- How much time do you estimate do you spend on integrating someone else's code into your own experiment?
- What are the difficulties in that procedure? 
- Are you currently satisfied with that procedure?

## Testing
In order to verify if the workbench is correctly implemented, the main objectives during each sprint will be tested. What the main objectives/goals of the workbench are, will be determined based on user interviews. 

Another possible option for evaluating the workbench, is to capitalize upon the Agile method of working that will be used during this project. After every sprint cycle, a working version of the workbench could be delivered to the relevant stakeholders, which then give feedback on the implemented features of the system, what they would like to see improved and if it fits the workflow of the user. The feedback from each delivered prototype after a sprint will then be used as input for the next sprint, so that you work iteratively towards a verifiable and validated workbench.  

It would be useful if user testing is indeed possible with the stakeholders for the workbench, a standard questionnaire would be added after each sprint with a set of questions, so that the feedback can be gathered effectively.

## Modelling
Several models will be made during each sprint that model how the system should work. For example, in the Master/Worker communication phase, several sequence diagrams are made that describe how this feature should work. These diagrams and models could serve as a way for finding the requirements for this part of the system. 

## Use cases
Several use cases are proposed in the research proposals. These use cases can be used for requirements elicitation and for verifying and validating if the implemented system is correct, namely by testing if the use case is possible within the system. Use cases are useful for this purpose, as they describe the behavior of the system in such a way that it is easily verified if they are correctly implemented. However, the current use-cases are not verified by the current stakeholders of the system, so that is an issue. During the course of the project, the use cases could be expanded and used, if deemed necessary because of shortcomings in the other evaluation methods.

[1] S. Kujala, “User Involvement: A Review of the Benefits and Challenges”, Behaviour & Information Technology, 22, 1, 2003, 1-16.
[2] M. Bano, D. Zowghi / Information and Software Technology 58 (2015) 148–169
[3] Empir Software Eng (2015) 20:28–81