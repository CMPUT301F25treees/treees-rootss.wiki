## App
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: App</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Stores and receives data of Entrants, administrators, organizers and events.<br>
        - Renders UI
      </td>
      <td>
        - Organizer<br>
        - Admin<br>
        - Events<br>
        - Entrants<br>
        - Register<br>
        - Login<br>
        - Map<br>
        - Notifications<br>
        - QR Code<br>
        - Logs<br>
        - EHomeFrag<br>
        - ELogFrag<br>
        - EHomeFrag<br>
        - EScanFrag
      </td>
    </tr>
  </tbody>
</table>

## Entrants
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: Entrants</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Stores Entrants information<br>
        - Enrols and leave events<br>
        - Rates organizers<br>
        - Receives notifications from Organizer
      </td>
      <td>
        - Organizer<br>
        - Admin<br>
        - Notification<br>
        - App<br>
        - Login<br>
        - Register
      </td>
    </tr>
  </tbody>
</table>

## EHomeFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: EHomeFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Displays available events, navigation and search bar. </td>
      <td>
        - Events<br>
        - Entrants<br>
        - App
      </td>
    </tr>
  </tbody>
</table>

## EEventFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: EEventFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Displays event details, QR Code and join waitlist button. </td>
      <td>
        - Events<br>
        - Entrants<br>
        - QR Code
      </td>
    </tr>
  </tbody>
</table>

## EProfileFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: EProfileFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display buttons to edit your info and to check your waiting list, notifications and past events. </td>
      <td> - Entrants </td>
    </tr>
  </tbody>
</table>

## EEditFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: EEditFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display options to edit your personal information. </td>
      <td> - Entrants </td>
    </tr>
  </tbody>
</table>

## EWaitFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: EWaitFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display the events you are waiting for and an option to leave the waitlist. </td>
      <td> - Entrants </td>
    </tr>
  </tbody>
</table>

## EPastFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: EPastFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display all past events that you waited for. </td>
      <td>
        - Entrants<br>
        - Events
      </td>
    </tr>
  </tbody>
</table>

## ENotiFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: ENotiFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display notifications from the organizers of events you are waiting for. </td>
      <td>
        - Entrants<br>
        - Notifications
      </td>
    </tr>
  </tbody>
</table>

## EScanFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: EScanFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Utilize camera to scan an event QR Code and bring you to event details. </td>
      <td> - Entrants </td>
    </tr>
  </tbody>
</table>

## Organizer
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: Organizer</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Create, edit, and delete Events<br>
        - Cancel, and invite Entrants to Events<br>
        - Send notifications to Entrants
      </td>
      <td>
        - Entrants<br>
        - Events<br>
        - Notifications<br>
        - App<br>
        - Login<br>
        - Register
      </td>
    </tr>
  </tbody>
</table>

## OHomeFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: OHomeFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Displays created events, navigation and search bar. </td>
      <td></td>
    </tr>
  </tbody>
</table>

## OEventFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: OEventFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Displays event details to edit and a button to update the page. </td>
      <td></td>
    </tr>
  </tbody>
</table>

## OProfileFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: OProfileFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display buttons to edit your info and to check your notifications. </td>
      <td></td>
    </tr>
  </tbody>
</table>

## ONotiFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: ONotiFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Displays the option to choose amongst created events, a button to resend invites to selected entrants, and a button to write a custom notification. </td>
      <td></td>
    </tr>
  </tbody>
</table>

## OCreateFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: OCreateFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Displays text boxes to fill out event details and a button to create the event. </td>
      <td></td>
    </tr>
  </tbody>
</table>

## Admin
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: Admin</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Remove, events, profiles (Entrants and organizer), images that violate app policy<br>
        - Browse all events, profiles<br>
        - Review logs of all notifications
      </td>
      <td>
        - Entrants<br>
        - Organizer<br>
        - App<br>
        - Logs<br>
        - Login
      </td>
    </tr>
  </tbody>
</table>

## AHomeFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: AHomeFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Displays available events, navigation and search bar. </td>
      <td> - Events </td>
    </tr>
  </tbody>
</table>

## AEventFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: AEventFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Displays events details and button to remove event. </td>
      <td>
        - Admin<br>
        - Events
      </td>
    </tr>
  </tbody>
</table>

## ARemoveFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: ARemoveFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Displays events images and buttons to remove an image, remove event, and remove organizer. </td>
      <td> - Admin </td>
    </tr>
  </tbody>
</table>

## AProfileFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: AProfileFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display button to view notifications log. </td>
      <td> - Admin </td>
    </tr>
  </tbody>
</table>

## ANotiFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: ANotiFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display logs of all notifications. </td>
      <td>
        - Admin<br>
        - Logs
      </td>
    </tr>
  </tbody>
</table>

## AUsersFrag
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: AUsersFrag</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display all app users and a button to delete their profile. </td>
      <td>
        - Admin<br>
        - Entrants<br>
        - Organizers
      </td>
    </tr>
  </tbody>
</table>

## Register
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: Register</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Enables app Entrants and organizers to sign up to the app </td>
      <td>
        - Entrants<br>
        - Organizer<br>
        - App
      </td>
    </tr>
  </tbody>
</table>

## Login
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: Login</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Enables app Entrants to login to the app </td>
      <td>
        - Entrants<br>
        - Admin<br>
        - Organizers<br>
        - App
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
      <td> - Store event details including past events </td>
      <td>
        - Organizer<br>
        - Entrants<br>
        - Admin<br>
        - App
      </td>
    </tr>
  </tbody>
</table>

## Map
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: Map</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Display the location of the entrants in an event on a map </td>
      <td>
        - App<br>
        - Entrants<br>
        - Organizer<br>
        - Admin
      </td>
    </tr>
  </tbody>
</table>

## Notification
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: Notification</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Store notification messages </td>
      <td>
        - Entrants<br>
        - Organizers<br>
        - Admin<br>
        - App
      </td>
    </tr>
  </tbody>
</table>

## QR Code
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: QR Code</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Store QR code for an event after successful creation of an event </td>
      <td>
        - Entrants<br>
        - Organizers<br>
        - App
      </td>
    </tr>
  </tbody>
</table>

## Logs
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: Logs</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Store all notifications </td>
      <td>
        - Admin<br>
        - App<br>
        - Notification<br>
        - Organizers
      </td>
    </tr>
  </tbody>
</table>
