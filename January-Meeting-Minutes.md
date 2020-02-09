### 20.01.2020
Best case scenario:
* Register
* Add preferences when creating your profile (top 3). Tinder for food here. We should be able to edit them later
* Add city
* Add dietary restrictions
* You are logged in
* Home page: with 3 options:
  * Create group
  * Join group (extra feature)
  * Go solo
* Say Create group:
  * You (user admin) invite people by user id
  * User admin selects location. GROUP CREATED
  * Admin clicks start and the options returned to user. VOTE STARTS
  * Users vote for the options 
  * Majority option selected and displayed on the map
* Say you are invited to a group:
  * I am in a lobby of the group. I see other people joining in. I see the location the admin chose but no options yet. I wait for the admin to click start (to start the voting with the options). 
  * Admin clicks start and the VOTING STARTS
  * You submit your options
  * Once vote is done, system gives restaurant
* Say you Go Solo:
  * The app chooses for you

<br/>
Backend: SpringBoot 
<br/>
Frontend: Wtv

### TODO: 
* Look the excel spreadsheet and make it like the Example. Also check the grading scheme (Anssam, Huzaida Fuad). Finish all the features in the backlog -> Decide on which features to implement for next sprint -> Gerkin team go. 
* Set up the project and a pipeline. 
  * Set up backend repo (Imad). 
  * Set up frontend repo (Anssam, Jules).
* Finish Project preparation document: 
  * Section 1 (me, Huzaifa)
  * Section 3 (Nayem, Shayan, Huzaifa, Thomas, Mert,Karl)
  * Section 4 (Karl)
  * Section 5 (Fouad)
* Gerkin (Nayem, Thomas, Tristan, Alex)

### 27.01.2020
Discuss Task Tracking. 
<br/>
#### Tasks:
**DONE** 
* Setting up database
* Setting up Travis CI integration
* Setting up Frontend
TODO
* Infrastructure/CI tasks: 
* Set up docker container 

Backend tasks:
* Set up Token Generation
* Set up Token Parser 
* Domain Model
* Object Relational Mapping
* Swagger Set-Up
* Controller Methods (for each function)
* Service Methods (for each function)
* Unit Tests (for Service Methods + Persistence)
* Integration Tests 
Frontend tasks:
* Draw paper UI Mockups 
* Translate mockups on Adobe Indesign/Sketch/etc.
* Draw state flow from one page to another (add arrows between pages: from login page, go to home page)
* Set up routing
* Set up TS models
* Set up state management lib/server/wtv
* Link to Heroku/wtv for deployment
* Write unit tests (catch screw ups from backend)
* Write system tests with Nightwatch => doc feature files are in the Frontend repository
<br/>
For each story there is a documentation task.

#### Overall workflow when working on a task
###### General Idea
* Master/Dev branches on Github.
* Feature branching. 
* Test-driven development: Anyone working on a task needs to test it.
###### Detailed workflow
* I got assigned an issue for a task. What do I do?
* I checkout DEV branch. 
* I checkout to a specific user story. Scrum master makes the User story branches at the start. 
* I create my own task branch. Naming convention:
  * If it’s a feature: feature/Issue-[ISSUE-ID]
  * If it’s bugfix: bugfix/Issue-[ISSUE-ID]
* Make my commits
  * Implementation of task
  * Implement tests for unit testing my task, or function (as long code coverage passes should be fine)
* Open a pull request
  * Assign 2 people to reviews on your pull request
  * Write on the description “resolves [ISSUE]” so that it automatically closes the issue
* Do manual tests make sure everything is alright
* Pull request gets approved you merge not the reviewers with dev.
* Now your task is in the User Story branch
* Once User Story’s done, merge with DEV.
* After a while, before release (merging to master) we check with others that everything works well (our code hasn’t been broken by another commit for instance).
* Everything works OK, merge DEV to master. 




### 28.01.2020
**Meeting duration: 2h30**
<br/>
**What we did:**

* Refined the Task List.
* Updated every task by segmenting into different categories
* Discussed project implementation in depth.


TODO:
* Assign tasks
* Assign documentation
* Create issues on GitHub for the user stories only.
* Estimating task duration.


Extra Notes
Cucumber: runs the gerkin files and checks if there’s a method mapped to each sentence, and then runs it. Those methods combined form a test and if it passes, all gucci. Those methods are Nightwatch tests.
