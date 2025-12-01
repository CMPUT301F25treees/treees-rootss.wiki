## User
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: User</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Store basic user info (uid, email, username)<br>
        - Store the user’s role (admin/organizer/entrant)<br>
        - Track when the account was created and the user’s rating<br>
        - Provide simple helper functions (e.g., check if admin)
      </td>
      <td>
        - Event (organizer/entrant IDs)<br>
        - UserRepository<br>
        - UserSession<br>
        - RatingController
      </td>
    </tr>
  </tbody>
</table>


## Event
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: Event</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Store all event details (title, address, description, dates, capacity, price)<br>
        - Keep the organizer ID and the list of entrants in the waitlist<br>
        - Store poster URL, theme, and QR data<br>
        - Track event timing and selection info
      </td>
      <td>
        - User (organizer and entrants)<br>
        - EventRepository<br>
        - ImageRepository (poster images)<br>
        - EntrantLocation (mapping entrant locations)
      </td>
    </tr>
  </tbody>
</table>

## UserSession
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: UserSession</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Keep the currently logged-in user in memory<br>
        - Provide access to the current user to the rest of the app<br>
        - Check if a user is logged in<br>
        - Clear the session on logout
      </td>
      <td>
        - User<br>
        - AuthenticationController (sets/clears the session)<br>
        - UserRepository
      </td>
    </tr>
  </tbody>
</table>

## ServiceLocator
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: ServiceLocator</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Provides a central registry for service instances.
        - Returns the singleton instance of EventRepository (and potentially others)
      </td>
      <td>
        - FirebaseEventRepository
        - EventRepository  
      </td>
    </tr>
  </tbody>
</table>


## EntrantLocation
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: EntrantLocation</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Store a user's location (latitude, longitude)<br>
        - Link location to a user via uid<br>
        - Provide coordinates for displaying users on the event's map
      </td>
      <td>
        - User<br>
        - Event (event whose entrants are being mapped)<br>
        - EventRepository (loads/saves locations)
      </td>
    </tr>
  </tbody>
</table>

## NotificationList
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: NotificationList</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Store lists of users for one event: all, waiting, invited, cancelled, finalList<br>
        - Keep track of how users move through the lottery process<br>
        - Link notification data to a single event ID
      </td>
      <td>
        - Event (identified by eventId)<br>
        - User<br>
        - EventRepository (reads/writes lists for events)
      </td>
    </tr>
  </tbody>
</table>

## EventRepository (Interface)
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: EventRepository (Interface)</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Define how events are created and updated in the backend<br>
        - Hide database/Firebase details from UI code
      </td>
      <td>
        - Event<br>
        - UserEvent (view-model used by screens)<br>
        - FirebaseEventRepository (implementation)<br>
        - ImageRepository (for poster URLs)
      </td>
    </tr>
  </tbody>
</table>

## UserRepository (Interface)
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: UserRepository (Interface)</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Define how user data is deleted or disabled<br>
        - Handle removal of user accounts and their events<br>
        - Connect to Firebase Auth and Firestore for cleanup work
      </td>
      <td>
        - User<br>
        - EventRepository (when deleting or disabling events)<br>
        - FirebaseUser (auth account)<br>
        - FirebaseUserRepository
      </td>
    </tr>
  </tbody>
</table>

## ImageRepository
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: ImageRepository</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Upload images to Cloudinary storage<br>
        - Return the uploaded image's secure URL via a callback<br>
        - Report upload errors back to the caller
      </td>
      <td>
        - Event (event poster URLs)<br>
        - User (profile image URLs)<br>
        - EventRepository (stores returned URL in event data)<br>
        - Cloudinary MediaManager
      </td>
    </tr>
  </tbody>
</table>

## AdminHomeController
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: AdminHomeController</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Orchestrates the Admin Home screen logic.
        - Fetches all events from Firestore.
        - Filters events based on mode (Events vs. Images) and search query.
        - Transforms raw Firestore documents into UserEvent objects.
      </td>
      <td>
        - AdminHomeView  
        - FirebaseFirestore
        - UserEvent   
        - AdminHomeMode  
      </td>
    </tr>
  </tbody>
</table>

## AdminHomeView (Interface) 
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: AdminHomeView</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Defines the UI contract for the Admin Home screen.
        - Displays lists of events.
        - Handles loading states and error messages.  
      </td>
      <td>
        - UserEvent  
        - AdminHomeMode  
      </td>
    </tr>
  </tbody>
</table>

## OHomeController 
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: OHomeController</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Manages logic for the Organizer's Home screen.
        - Fetches events created by the current organizer.
        - Filters events (Upcoming vs. Past).
        - Handles search queries for organizer events.
      </td>
      <td>
        - OHomeView 
        - OHomeModel 
        - FirebaseEventRepository
        - FirebaseAuth  
      </td>
    </tr>
  </tbody>
</table>

## OHomeView (Interface) 
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: OHomeView</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Defines the UI contract for the Organizer Home screen.
        - Displays the organizer's list of events. 
        - Shows empty states and error messages. 
      </td>
      <td>
        - UserEvent
      </td>
    </tr>
  </tbody>
</table>

## UHomeController  
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: UHomeController</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Manages logic for the User (Attendee) Home screen.
        - Fetches all available events. 
        - Applies complex filters (Interests, Availability dates).
        - Filters events based on display rules for attendees.
      </td>
      <td>
        - UHomeView  
        - UHomeModel 
        - FirebaseEventRepository
        - FirebaseAuth 
      </td>
    </tr>
  </tbody>
</table>

## UHomeView (Interface)
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: UHomeView (Interface)</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Defines the UI contract for the User Home screen. 
        - Displays the list of events available for the user.
        - Handles search and filter UI updates. 
      </td>
      <td>
        - UserEvent
      </td>
    </tr>
  </tbody>
</table>