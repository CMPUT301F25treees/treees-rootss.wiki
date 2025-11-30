## October 7

We were introduced to our project manager (Harshit). He cleared up the project requirments, and what we are expected to do. A recommendation he gave us is to add a unique twist that will set us apart from other projects, with the intent to lighten up our final presentation (don't wanna be like every other app). The twist shouldn't be a large feature, something like a UI change would be plenty. We were advised to keep our deliverables managable, as not meeting them will hinder our grade (don't bite off more than we can chew). Told us that we had to make CRC cards down the road, not a main focus for the next meeting.

**NOTE: Harshit PERSONALLY told us that we DO NOT need to make UML diagrams!**

Deliverables for next meeting:
 - Have our storyboard complete for how we want to layout the desgin of the app (interactions present between pages of the app)
 - Break down the user stories into a backlog of product requirments
 - UI mockup (design of our app)

Group Members Present: Everyone

***
## October 11
We had a discord call meeting to discuss the UI design for the lottery app. Here are the general ideas that we came up with in terms of UI functionality:
- Popup box appears when an event is clicked (eg in image 2) where a brief dialouge box appears displaying info for the event -> button on the popup to redirect to the signup page (full page with event details + back button (redirect back to the events screen)
- Need a login/signup with user auth (possible OAuth0) screen tied to the landing page
- Bottom bar has QR code option -> user scans a qr code for an event and it redirects to the respective event page.
- Users can create an event which will generate a QR code for their event

<u>Design Ideas</u>

Landing Page:
- Has the app name
- Has login/register buttons

Login/Register Page:
- Self Explanatory

Home Screen:
- Has a navbar with profile button
- Has a bottom bar which "Create",  "Profile" (Has events the user HAS CREATED and in a seperate channel what lotteries user is currently entered in)
- Lists all active events
- Search + Filter option

- Create Page:
- Category
- Title
- Generate QR Code button

Bottom Toolbar is persistent across views:
- Disappear when scrolling (Tentative)

Group Members Present: Everyone

***
## October 13

Our group continued developing the UI mockup and refining the story flow for the lottery app. Each member contributed ideas and perspectives to enhance the overall design and user experience. We decided on the Dodo bird as the central creative theme of the app. 

UI Flow:
- Start Screen → Login → Home Screen → Event Screen
- Start Screen → Register → Home Screen → Event Screen

Planned Functionalities:
- Event filtering
- Search functionality
- Rating feature for event hosts

Additional Notes:
- Ensure proper layout constraints so all event information fits within the screen dimensions.
- Ensure that events are closed after the deadline is reached
- Event data is preserved though so user's know what event's they were enrolled in
- Ensure waiting list feature is implemented for each event
- Discuss the privileges that admin and organizers have
- We went over the scenarios and added the functionality for the stories

Group Members Present: Everyone

***
## October 14

We went over how issues should be completed.
We need to do story points based on 1-7 where 7 is the longest amount of time it will take a(few days) and 1 is smallest amount (few hours)
And use the same number system to order by risk, 7 (the most) - 1 (the least)
We asked about the submission of our storyboard; we just need to have a screenshot uploaded
Make the CRC cards in GITHUB.
Make sure that when we make our UI don't make it too complicated or we will have to change the UI mockups later on.
Go through user studies first and check requirements that users have -> then we will know what should be on the UI
On our login screen we can have user/admin and then admin goes to a seperate screen (if we decide that is how we want the app flow to work).
Admin doesn't need to have user functions -> it doesn't make sense for it to (the point of the app is to remove bias) and it's not required
Possibly do lottery maps IRL -> it shows you what event is going on as pins on a map
QR Code scanner should be within the app not a redirection to a seperate app.

Group Members Present: Everyone

***
## October 19

We got on a call together to finish going over the user stories. They were all given a rank and risk according to the guidelines provided by our TA. After that was completed we finished up the UI for our application. Our UI now shows states and features that meet all the requirements and user stories in the problem description. All that is left is to adjust the UI images into the mockups and storyboarding, then the CRC cards. 

What we planned moving forward:
- Turn user stories into GitHub issues
- Have a few people working on the CRC cards
- Have one person work on the UI mockup
- Have one-two people working on the Storyboard

Group Members Present: Everyone

***
## October 20

We got on a call together to finish up the CRC cards, storyboard, and mockup. The CRC cards were updated to the github, along with the storyboard and the mockup. For CRC cards we discuss adding additional classes to represent each fragment (as seen in our labs), this was implemented. The storyboard and mockup were made from taking from the raw drawing scheme made earlier. Everything for project part 2 is not completed.

This marks the end of the preparation of the project/app, and from this we will be going into developing the actual app; taking the preparation documents and creating code to represent it.

Group Members Present: Everyone

***

## October 21

We showed Project Part 2 to Harshit
An ordinary user can be an organizer, merge the two - fix this.
Only when you organize an event do you have access to those organizer features
Maybe have an organizer dashboard which will display something like "Create your first event" if the user has no events
There is no mention of which user story is which screen for the storyboard - add that
User stories needs to be in Project Backlog get rid of Issues, we should use the project board - need to fix that 

For Part 3 
we need documentation - each file needs javadocs
intent testing: if i create a post does it actually create a post (if the backend updates - data changed) and ui testing
UML diagram - First thing we should do since it will be the hardest.
We will probably need to update the board throughout this process if our ui changes/app changed - CRC cards aswell may also be updated. Classes may be added to CRC
Write good github commit messages - descriptive
Have regular team meetings
Get our android project setup, initial screens setup and firebase setup
If you are working on an issue assign it to someone on the project Backlog and then mark as in assigned/ in progress/complete
Make use of branches but close branches when finished 

Group Members Present: Everyone

***

## October 28

We discussed with Harshit about Project Part 2 and the marks for it. 
Not much to discuss as we had midterms to focus on.
We are going to work on XML first and then start with backend logic and then come back and improve the XML. 
Project Part 3 needs both backend logic and minimual UI. Functionality needs to be done.

We should maybe change storyboard so it shows priority on the user stories.
Add end date too for each user story.

For priority make a label for P3 (Part 3) and P4 (Part 4)
Estimate is story points, size of risk level

Group Members Present: Everyone

***

## November 2

The group met up on discord to discuss how far everyone's progress was coming along. A README was added, and CRC cards were updated per Harshit's feedback on Canvas. Any issues some group members were facing were resolved with the help of others, allowing the group to continue building the app smoothly.

Group Members Present: Everyone

***

## November 4

We showed the current state of the project to Harshit. Make sure we write javadocs for every method/class. CRC cards need to have all classes - even classes that aren't implemented but we plan to implement. Ex. Event can be split into Event + Event Manager; Event manager stores all events and who is in what event. Commit more smaller contributions.

Group Members Present: Everyone

***

## November 5

Team met up on Discord to discuss everyone's progress. Double checked each Issue that has not been solved and assigned it to each member. Furthermore, UML, Javadocs etc. were also discussed. Had issues with Firebase Storage, the team decided to use Cloudinary for image storage.

Group Members Present: Everyone

***

## November 6

Team met up on Discord to discuss everyone's progress. Talked about any last-minute issues and also testing. Assigned tasks to each member to ensure that all submission requirements are fulfilled.

Group Members Present: Everyone

***

## November 7
The team met up in person to discuss the state of the project and what tasks are remaining. We then worked individually, to finish the remaining problems. We worked on the UML diagram, and implemented tests.

Group Members Present: Everyone

***

## November 14
We had a team meeting over discord to discuss our plans moving forward. We assigned someone to fix up the UML and had everyone else assign themselves the remaining user stories. We have set a tentative goal to have the remaining user stories completed by next weekend. This will give us another week to fix up the UI to match out plans and find any other bugs.

Group Members Present: Everyone

***

## November 18
We had our demo meeting with our TA. After the demo we were given a few things to work on:
- Fix the UML: Our UML was missing some key items
- We needed to update a few User Stories
- We had JavaDocs but we had not generated them
- We need to add better testing

Group Members Present: Everyone

***

## November 23
We had a meeting to go over how much had been completed over the week. Then we discussed our plans moving forward:
 - Assigned the remaining User Stories
 - Pointed out some bugs that we need to fix
 - Made sure that everyone uses the project board when ironing out other issues

Group Members Present: Everyone

## November 25
We had our meeting with Harshit to discuss our progress on Part 4. We talked about his feedback from part 3: fixing up the UML to be object oriented, fixing up the UML, adding testing. We also mini-demoed the app to him. We went over part 4 deliverables, and he reminded us about the feature to add - the rating system. We discussed the timeline as well. 

Group Members Present: Everyone

***
## November 29
We had a meeting to go over how much had been completed over the week - and what user stories/fixes are remaining. Then we discussed our plans moving forward:
 - Assigned the remaining User Stories
 - Pointed out some bugs that we need to fix
 - Ensuring our testing is comprehensive
 - Planning our special feature (rating system)
We planned to have the app done entirely by November 30 so we could focus on CRC, and UML. 

Group Members Present: Everyone

## November 30
We had a meeting to go over what is remaining. Then we discussed our plans moving forward:
 - Finishing up the UML, CRC cards
 - Testing our app, and figuring out what parts we should include in the demo

Group Members Present: Everyone
