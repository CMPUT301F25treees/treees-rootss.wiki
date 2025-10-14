### 7th October

We were introduced to our project manager (Harshit). He cleared up the project requirments, and what we are expected to do. A recommendation he gave us is to add a unique twist that will set us apart from other projects, with the intent to lighten up our final presentation (don't wanna be like every other app). The twist shouldn't be a large feature, something like a UI change would be plenty. We were advised to keep our deliverables managable, as not meeting them will hinder our grade (don't bite off more than we can chew). Told us that we had to make CRC cards down the road, not a main focus for the next meeting.

**NOTE: Harshit PERSONALLY told us that we DO NOT need to make UML diagrams!**

Deliverables for next meeting:
 - Have our storyboard complete for how we want to layout the desgin of the app (interactions present between pages of the app)
 - Break down the user stories into a backlog of product requirments
 - UI mockup (design of our app)

***
### 11 October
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

***
### October 13 ###

## Our group continued developing the UI mockup and refining the story flow for the lottery app. Each member contributed ideas and perspectives to enhance the overall design and user experience. We decided on the Dodo bird as the central creative theme of the app. ##

## UI Flow: ##
- Start Screen → Login → Home Screen → Event Screen
- Start Screen → Register → Home Screen → Event Screen

## Planned Functionalities: ##
- Event filtering
- Search functionality
- Rating feature for event hosts

## Additional Notes: ##
- Ensure proper layout constraints so all event information fits within the screen dimensions.
- Ensure that events are closed after the deadline is reached
- Event data is preserved though so user's know what event's they were enrolled in
- Ensure waiting list feature is implemented for each event
- Discuss the privileges that admin and organizers have
- We went over the scenarios and added the functionality for the stories