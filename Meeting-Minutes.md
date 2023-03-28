# 19/01/2023
Time: 12pm-12:15pm   
Attendance: everyone attended   
Agenda: choose team leader, assign roles, set brainstorming meeting, discuss potential technologies   
### Group Roles
Team Leader: **Andrea**   
Frontend: **Andrea** and **Millan**   
Backend: **Katrina** and **Ryan**   
Documentation: **Katrina** and **Millan**   
### Role Descriptions
Frontend: work with Docker/Jenkins configs, Vue, NodeJS, write frontend tests   
Backend: work with databases, servers, logistics, write backend tests   
Documentation: prepare milestone documents (via Google Docs), document tests, take meeting minutes
### Meeting Summary
- assigned group roles, discussed frontend/backend technologies
- next meeting: _**21-01-2023**_

# 21/01/2023
Time: 5:15pm - 6:45pm   
Attendance: everyone attended   
Agenda: discuss important dates, brainstorm ideas, choose project idea, identify core features, set tasks for sprint 1, choose a time for weekly meetings   
Important Dates:
- Join a team & set TA meeting: **Jan 22**
- Meet with TA: **Jan 29, 1-2:30pm**
- Project Proposal Due: **Jan 29**
- Proposal Presentation: **Feb 2**   
### Brainstorming
Team Name: **The Procrastinators**   
Idea: **Study Buddy**
Possible features:
- level up feature
- academic progress tracking (graphic to show progress)
- track important dates, studying, grades (current grades with weights and marks)
- set grade goals & study goals (could enter a desired grade & grade breakdown or time to study - reward/level up when goal is hit)
- schedule/time table display
- study companion could say motivational quotes or comment about user progress
- metadata about course ie office hours, prof office location   
### Feature Breakdown
1. Tracking academic & study progress
2. Important dates tracker
3. Grade tracker/calculator
4. Level up companion
5. Non-functional feature (capacity)   
### Sprint 1 Task Breakdown
- **Andrea**: set team meetings, architecture block diagram, frontend and github actions setup, colour scheme
- **Millan**: project proposal design, primary writer, proposal presentation
- **Katrina**: meeting minutes, editor, assign issues, proposal readme, set TA meeting
- **Ryan**: user stories, backend setup, incentive development   
### Meeting Summary
- brainstormed and decided on an idea: Study Buddy
- started writing user stories and identified core features in project proposal document
- selected potential technologies and agreed on frontend/backend role division
- assigned tasks for sprint 1
- chose a regular meeting time: **Meetings every Saturday**

# 26/01/2023
Time: 8:30pm - 9:53pm   
Attendance:  Millan, Katrina, Ryan, Andrea(9:15pm-9:53pm)    
**REMINDER: TA meeting Friday, 27th at 1:30pm via Webex**
Agenda: go over project proposal document as a team, discuss proposed issues and user stories, discuss sprint 2 issues
### Notes
- Andrea will create the architecture block diagram
- User stories have been re-written to specification provided in rubric
- User stories been reorganized to match features
- Project proposal has been added to readme
- decided to use Andrea's designs for visuals in presentation and as visual elements in project
- talked about everyone's technical skills and added a skills section to proposal document
- merged the documentation branch to main
- decided that we need a cool slogan
- discussed adding a 5th person to the team
### Tasks
- **Andrea**: block diagram, beautify readme on git
- **Millan**: prepare presentation
- **Katrina**: meeting notes, assign issues
- **Ryan**: clean up repo, edit proposal
- **Everyone**: slogan, commit to repo
### Meeting Summary
- discussed visuals for project
- assigned tasks to team members
- updated and reorganized user stories
- merged documentation to main 

# 27/01/2023
Time: 1:37pm - 2pm
Attendance: Katrina, Ryan, Andrea, Millan, Eli
Agenda: discuss project proposal with TA, discuss architecture diagram and potential technologies
### Notes
- Andrea went over the project proposal and showed the design mockups
- Andrea presented the architecture diagram
- Decided on using GitHub Actions for the CI/CD pipeline because its simpler
- We sent the repo link to the TA
- Confirmed with TA that we can contact him if we have any future questions
#### TA Suggestions
- Could save time with premade UI library (our UI is very ambitious)
- Java could use Springboot, Python could use either Django or Flask
- NodeJS could also be used for the backend
- RestAPI or GraphQL (with NodeJS)
- DB: could use Postgres or MongoDB
- Cypress focuses mainly on end to end tests. Alternatives: Jest, Testing Library for Vue and NodeJS
- Single vs Server/Client Build: server/client is better because things are decoupled and easier to debug (Docker)
- TA Link:  https://nestjs.com/
### Meeting Summary
- presented project proposal and diagrams to TA
- discussed technologies with TA
- we are on track for sprint 1
- backend needs to decide on technologies by **Saturday** so the architecture diagram can be finalized

# 30/01/2023
Time: 8pm - 8:40pm   
Attendance: Everyone   
Agenda: discuss task distribution, discuss features to implement in sprint 2, repo management   
### Sprint 2 Tasks
| Team Member | Doc Tasks | Design Tasks | Implementation Tasks|
|-|-|-|-|
|Katrina| Git repo management, map domain model (db), meeting minutes, summary of issues on Git, sequence diagrams for each feature||stub data for testing, backend testing, GET endpoints (backend), setup SQL db|
|Andrea (Leader)| user story mapping, refine sequence diagrams, endpoints (frontend)|svg assets/icons, mockups|Vue components for Calendar feature*, Vue components for Study Tracking*|
|Ryan|OpenAPI doc, setup backend Git folder||Flask server, API setup, testing backend|
|Millan |presentation, Jira Board management|| Vue Components for login/registration, Vue components for Homepage*, Vue components for Study Tracking*|
|Eli| Test plans (team will help)| unlockable background design| CI/CD setup, regression testing, frontend test cases, frontend testing|

*assignment can change based on who has the most free time
### Notes
- Open and close bugs individually
- code reviewers can approve and merge code
- CI/CD references: look at previous projects
- Ideally, implementation is done by **Feb 12**
- Millan will call meetings if Andrea doesn't
- graphics will be implemented as we go (no set deadline)
- unlockable background details: landscape, based on mockups, needs dimensions for actual implementation
### Meeting Summary
- All team members have tasks assigned and will keep rest of team updated in `dev-log` channel
- Team members will aim to have implementation done by **Feb 12** so we have time for testing and documentation
- Features to implement: **Login/Registration**, **Homepage**, **Study tracking**, **Calendar/Timetable**
- Next meeting: **Saturday, Feb 4th at 1pm**

# 04/02/2023
Time: 1:13pm - 1:40pm
Attendance: Katrina, Ryan, Andrea, Millan
Agenda: progress updates (frontend/backend), any issues team is having, frontend/backend interactions
### Tasks
- **Andrea** and **Millan** pair programming either **Sunday 2-4pm / 9pm-** or **Monday morning** 
- **Katrina** and **Andrea** working on the storyboard and sequence diagrams (based on storyboard)
- **Millan** and **Ryan** work on frontend/backend of login/registration
- **Ryan** create OpenAPI document
- **Eli** works on yaml and setting up CI/CD
- **Katrina** and **Ryan** integrate db with flask server, possibly using the docker container

### Progress Updates
- Sequence diagrams, user storyboard, db design docs have been started/pushed to docs branch
- Flask server is running and pushed to backend branch
- stub api requests created in `server.py`
- db architecture completed and db pushed to backend branch
- introduction to Vue components, starting development
- 
### Notes
- Next week, start writing tests and docs
- Login/create account page is the same, login is a popup modal
- Logic like grade calcs done on server side (katrina and ryan will handle this)
- Node.js handles simple validation (ex. is username valid?), backend does authentication
- close all git issues with comments
- study time could have start/end timestamps, backend would calculate the total number of hours
- potential frontend: time studied timer stays visible in browser tab when minimized

### Meeting Summary
- Backend: flask server and db pushed to backend branch
- Frontend: storyboarding for Vue components, beginning dev
- Pair Programming for Frontend Vue components to establish code standards/component design
- Testing and test plans start next week
- assigned tasks and discussed frontend/backend communication
- Next meeting: **Saturday Feb 11th at 1pm**

# 11/02/2023
Time: 1pm-1:53pm   
Attendance: Everyone   
Agenda: progress update on frontend/backend/CICD, discuss frontend/backend integration, discuss test plans, discuss release plan, Docker containers     

### Progress Updates
- Closed issues: #67, #66, #62, #48, #47, #37
- Account login/registration UI completed, github actions setup, CI/CD frontend docker container done, unit test workflows are done, OpenAPI doc completed, API server with API setup with account management functions, DB created and pushed, DB stub data created and pushed, DB get/set python functions created and pushed.
- sequence diagrams (account management, study tracking, calendar) created
- interactive user storyboard created

### Notes
- ready to merge all branches into main 
- begin writing tests asap
- test plan doc will be pushed to git so everyone can edit
- email prof re changing core feature from incentive development to account management
- discovered an issue with CI when performing merge to main
- added repo secret for docker access
- decided that time_studied will be committed to db and needs python logic (not study session, just total time per class)
- username/display name are going to be stored in db but not used during authentication

### Tasks
- **Andrea**: slot forms into modal (slots), make requirement cards, work on displays for classes and requirements
- **Millan**: pina passing stuff, frontend with backend endpoints
- **Eli**: backend docker image, server docker image, python docker image, create docker container(s), workflow for regression testing (for merging to main), fix current issue with CI
- **Katrina**: backend tests, backend test plan, release plan, update meeting notes
- **Ryan**: process jsons from frontend, backend tests, backend test plan documentation, release plan

### Meeting Summary
- assigned tasks to team members based on current sprint 2 progress
- merged branches into main
- identified CI/CD issues
- closed issues #67 #66 #48 #62 #37 #47
- discussed and agreed on project changes
- Next Meeting: **Monday, Feb 13 at 7pm**

# 13/02/2023
Time: 7pm -  8:34pm
Attendance: Everyone   
Agenda: integrate frontend and backend, test CI with unittests and regression tests   

### Notes
- Went over progress for frontent<->API->DB
- backend API needs tp process json from body, not header: fixed during meeting
- backend needs a gitignore: created and pushed during meeting
- frontend and backend unit tests added
- frontend devs decided that frontend routes are dynamic and dependent on PK of class
- CI bugs (build, regression tests) fixed during meeting
- Docker workflow for backend not complete yet, currently creates a python image. 
- Docker backend dependencies needed: pushed during meeting
- other workflows completed
- Merging branches to main: fixed conflicts during meeting
- Team decided that we will push a development branch to main for final build and will work off forks of dev branch during the dev process
- eventually, db 'password' will need to be `varchar(512)` for hashing purposes

### Tasks
- Eli: docker container for backend, test plan doc
- Andrea: finish class page, class routes, slot forms into modal (form manager)
- Millan: class routes, validation tests for login/registration (could move outside of component)
- Katrina: test plan doc, class db functions, db class tests
- Ryan: API class tests, test plan doc

### Meeting Summary
- Merged branches and created a dedicated development branch
- assigned tasks to team members based on progress updates presented in meeting
- identified problems with CI/CD backend test suite (needs docker build)

### Backend Meeting (meeting after the meeting)
Time: 8:34pm - 9:15pm
Attendance: Katrina, Ryan, Andrea, Eli
#### Notes
- attempted to address backend CI issues by launching docker container
- worked on running sql server in docker container
- did not resolve CI issue

# 16/02/2023
Time: 7pm - 9:27pm   
Attendance: Everyone   
Agenda: merge branches to dev, close sprint2 issues, progress updates, prep for TA meeting, fill out test plan doc   
### Notes
- fixed API test bug that broke workflow
- confirmed that workflow and docker deployment works
- Merged `frontend->development`
- Merged `backend->development`
- Docker container authentication broke local dev authentication, work-around: manual system integration test done through a backend dev
- performed manual integration testing with frontend/server/db to check server responses:  identified and tagged a `400 Bad Request` bug response received when attempting to logout user
- decided that changelog will be an entry on the wiki page, completed version 1.0.0
- test plan can also be hosted there
- added team roles and info to Test Plan 
- defined scope of sprint 2 in Test Plan 
- Added frontend/backend/API test acceptance criteria and descriptions to Test Plan
- identified test acceptance criteria for system
- Closed issues: ** 56, 45, 50, 41, 40, 42, 49, 46, 43, 71, 39, 38, 15, 16, 84, 69, 77, 47, 37, 3, 70, 67, 66, 10, 48**
### TA Meeting Prep
#### Questions
- What is meant by detailed description of roles? Is it referring to the roles in testing, or for the entire project?
- RE bugs: is it alright to have bugs as long as we tag them as bugs and plan to address them in sprint 3?
- Test Coverage: is there a specific type we are supposed to be using? Ex) %functions covered, %files covered, %lines covered?
- Does the test plan need to be the exact word document or is the google doc we made fine?
- Are we submitting the test plan to umlearn or hosting it on the wiki?
- Where do we put the sequence diagrams? Wiki? Umlearn?
- Does the GitHub Workflow (CI) need to make at least 1 dev review the merge before allowing it?
### TODO
- Close issues for sprint 2
- Backend Class methods
- fix 400 bad request API bug
- **Clean up code!!! Add comments to describe methods, remove unnecessary comments. remove unnecessary prints...**
### Meeting Summary
- Merged branches to dev
- Identified things left to do
- Did manual integration test of system
- Identified bugs and tagged them
- Closed issues relating to sprint 2   
**REMINDER: TA Meeting Friday, February 17th at 1:30pm via Webex**

# 17/02/2023
Time: 1:30pm - 2pm   
Attendance: Everyone   
Agenda: Sprint 2 Evaluation   

### Notes
- Went through project progress with TA
- It is good that we have separate workflows for frontend and backend
- 400 request errors are common and are okay
- Bugs are okay as long as they're tagged and assigned to sprint 3
- Test plan and sequence diagrams on main branch and on the wiki

### Meeting Summary
- completed evaluation   
**Next Meeting: February 21 at 1pm**

# 21/02/2023
Time: 1:05pm - 1:30pm   
Attendance: Everyone   
Agenda: plan sprint 3, create and assign issues, go over sprint 3 grading   
### Notes
- **Sprint 3 due March 10**
- Docker container updates: frontend container is done, backend container needs `db.py` and `server.py`
- Features to implement: Calendar, grade calculator
- if there's time, could implement buddy level system
- need integration and acceptance tests for frontend/backend (frontend will handle most of them)
- could already have integration tests between server-db, server-frontend
- always branch from develop
#### Sprint 3 Tasks
| Team Member| Task|
|-|-|
| Andrea| develop Vue components for calendar and grade calculator, research integration/acceptance tests for frontend|
| Millan|develop Vue components, develop grade calculator forms, frontend testing|
|Eli|- finalize CD containers, update test plans, help with frontend/backend dev, create load testing workflow|
|Katrina| db methods for calendar/tasks/grades, fix db method bugs (cases when null), db tests, meeting minutes, update github documentation to include sprint 3 |
|Ryan| server bug issues (can look/edit frontend to pass cookies), finish feature endpoints, server tests, password encryption, beginner load testing (research and test server)|

### Meeting Summary
- assigned sprint 3 tasks
- discussed implementation of remaining features and testing
- Next Meeting: **Saturday, March 4 at 1pm**

# 04/03/2023
Time: 1pm - 1:45pm   
Attendance: Everyone   
Agenda: Progress updates, sprint 3 tasks   
### Notes
#### Progress Updates
- Grade calculator UI almost complete; needs testing on larger display
- Backend (db, server): still needs to complete edit task methods, test suite, calendar features, grade calcuation features/refactoring, bug fixes
- Frontend branch updated with current frontend changes but not merged to dev branch yet
- Frontend progress into switching stub data to fetch wrappers (requires non-opaque response from server)
- CI/CD complete but not pushed yet -> locked out of docker account
#### Notes
- Bug #99 identified and tagged: responses from backend cannot be retrieved in frontend because server returns an opaque response (causing 401 errors)->possible solution with flask-course
- Db changes needed to support grade breakdown (ref. frontend forms)
- Features to work on: pages for class edit and task edit, logic for grade calculation (work with backend), db refactor, server responses, calendar (frontend done, needs backend progress)
- Need test suites to include integration and acceptance testing  
 
| Team Member| Task|
|-|-|
| Andrea| stub data to fetch wrappers, cypress testing (acceptance, integration), TODO for frontend forms|
| Millan| Grade Breakdown Page UI, Create Class Page UI, enhance presentation|
| Eli| backend docker containers, workflow for cypress testing, frontend forms/pages according to frontend TODO|
| Ryan| flask demo, fix server response bugs, server tests, server GET/POST for edit tasks, calendar, grade calc|
| Katrina| finish presentation, update meeting notes, git management, db refactor for grade breakdowns, edit tasks, calendar get/update, grade calculation|

### Meeting Summary
- Progress updates and tasks assigned for sprint 3
- TA Meeting: **Friday, March 10th at TBD**
- Next Meetings: **Tuesday, March 7th at 8pm** and **Thursday, March 9th at 8pm**

# 07/03/2023
Time: 8:10pm - 8:30pm   
Attendance: Everyone    
Agenda: Progress updates, assign tasks

### Notes
- Frontend needs to finish API calls
- Frontend has npm tests to run specific types of tests (ie integration)
- Frontend will be merged with dev during this meeting
- Backend tests fail on push but pass locally (tagged issue #101)
- Backend needs server tests, db functions/tests for grade calculation
- Millan working on UI for create class and grade calculator and related API calls
- Andrea working on writing frontend tests, setting up integration tests and npm test suites, acceptance tests for timer features
- Eli will help with frontend: refine buddy conversation (conversations reflect current state ie buddy reminds user about upcoming deadlines), implement dashboard accordion of top 5 impending deadlines (impending = at least 3 days before)
- Ryan: fix flask server errors, bug fixes, API tests, update API documentation
- Katrina: methods and tests for deadlines, grade calculation, Git management and project documentation
### Summary
- Merged frontend to develop
- Identified and tagged issues: #101
- Next Meeting: **Sunday March 12 @ 9:30pm**

# 12/03/2023
Time: 9:30pm - 10:40pm   
Attendance: Everyone   
Agenda: Progress updates, go over sprint 3 requirements   
### Notes
- Millan: createClass and GradeCalculator UI is done, could be tinkered with still, fetch calls almost done, still TODO: unit tests
- Docker workflows are updated, Docker containers should be done(manual pushes and auto pushes) → Link to containers on documents channel
CI/CD pipeline done
- Working on workflows for Integration/Acceptance Tests
- All backend tests would be considered integration
- Unit tests mainly fall under frontend tests (current component tests)
- Frontend integration tests = component tests + server access
- Acceptance tests for application → workflow will mock end-to-end
- Server needs endpoint for letter grade
- Andrea, Millan and Eli meeting Monday 7pm to setup Eli dev environment
- Run VUE Dev: `npm run dev`
- Run Flask Server: `python3 -m flask --app server.py run`
- Millan Ryan work together to get api<->grade calc frontend working
- Requirements: add to class page, ditch tag
- Workflows will remain separate
- Closed a bunch of issues 
### TODO
- All Tests done by **Wednesday**
- Book TA Meeting → After 1:30pm
- Frontend pushed to Develop by **Monday**
- Frontend Enhancement pushed to Develop– **Wednesday**
- Bug check using dev environment
- Backend add letter goal →update class table with goal
- **Andrea**: Add frontend tests to test plan
- **Katrina/Ryan**: Add backend tests to test plan, close issues, system bug checks
- Cleanup and document code – everyone by **Thursday**
- **Eli**: workflows, deadline view, accordion, buddy dialog
- **Millan**: Polish UI, finish fetch calls
### Summary
- Assigned remaining sprint3 tasks, gave progress updates, planned test suites/workflows, closed issues
- Next Meeting to complete test plan: **Wednesday 10pm**
- Meeting to Merge Dev to Main, sprint 3 final checks: **Thursday 8pm**

# 15/03/2023
Time: 10pm - 11:30pm   
Attendance: Everyone   
Agenda: Test Plan, TODO for sprint 3

### Notes
- fixing backend test bugs
- Test Plan: add tests, reorganize tests by type, update project scope
- API tests need to be added to test plan (integration)
- All backend tests need to pass
- workflow for backend testing stays the same because backend unit/integration tests use the same method of testing (ie same dependencies)
- Requirement card on requirement page needs delete button to discard requirement
### Summary
- Worked on test plan, discussed test organization
- Next meeting: **Thursday, March 16th at 8pm**

# 16/03/2023
Time: 9:17pm - 9:45pm   
Attendance: Everyone   
Agenda: Merge dev->main, push test plan, last minute todos, close issues & tag bugs for sprint 4
### Notes
- Merged dev to main
- updated changelog for release 2.0.0
- Show TA: overview of tests/workflows, testing plan, discuss features & give project overview
- Closed issues: #17 #18 #19 #20 #21 #22 #23 #25 #26 #28 #29 #30 #52 #60 #63 #64 #99 #105
### Summary
- Dev merged to Main and all workflows pass
- REMINDER: **TA Evaluation: Friday, March 17th at 1:30pm (central)**
- Next Meeting: **Tuesday, March 21 at 9pm**

# 17/03/2023
Time: 1:30pm-2pm   
Attendance: Katrina, Ryan, Andrea, Millan   
Agenda: give project overview, present phase 3 for evaluation
### Notes
- introduced project to new TA
- went over features 3 and 4
- showed test plan
- demonstrated tests run on pull to main
- identified bug on adding requirement (appears to be local environment based) --> ** tagged #107 **
- identified consistency issue: frontend timer unit test fails when CI tests run on both push and pull --> because acceptance tests dont complete before pull tests are run, causes issues
### Summary
- completed sprint 3 evaluation

# 21/03/2023
Time: 9pm - 9:45pm   
Attendance: Everyone   
Agenda: set sprint 4 timeline, assign tasks
### Notes
- presentation **April 11**
- could solve issue #107 by having all login checks pass (temporarily) but this could cause issues on invalid login or in test suites
- Coding session on **Monday March 27th** to ensure frontend/backend consistency
- Bugs, db changes done by **Friday March 24th**
- Merge to main and test CI/CD **Thursday March 30th**
- Clean code = full frontend/backend integration, no unnecessary comments, no prints, no console.log
- Retrospective Q&As go in `feedbacks-retro` channel: questions are found under assignments->final project presentation
- Demo could be done as gif
- tagged issues #113, #112, #111, #110
- **Katrina, Andrea**: clean code standard document, grade breakdown adjustment, bug fixes, frontend/backend integration
- **Ryan**: load testing (1000 requests for 100 users concurrently), bug fixes
- **Eli**: security scanner for CI/CD
- **Millan**: presentation, frontend (as needed)
### Summary
- Assigned tasks for sprint 4, identified and tagged bugs, discussed sprint 4 timeline & requirements
- Meetings: **Monday, March 27th** for group code, **Thursday, March 30th** for final merge/fixes, **Friday, March 31st** for TA evaluation

# 27/03/2023
Time: 6pm - 8:15pm   
Attendance: everyone   
Agenda: solve environment issues, full system tests, prep for sprint 4   
### Group Code
- Working on cookie passing from frontend to backend and vice versa
- Cookies not being passed seems to cause most of our bugs
- Cookie problem was figured out: know how to solve it, Ryan and Andrea will work on implementation
- Frontend data sent needs to include `withCredentials: true`
withCredentials and username are new mandatory data fields
- Flask-cors issues: studybuddy uses specific cache in certain location
- Password hashing, and db updates for hashes
- Linked sonar cloud to StudyBuddy repo
- Closed #96, #115
### Summary
- resolved environment issues, system testing
- Next meeting **Thursday, March 30th** for final merge/fixes
