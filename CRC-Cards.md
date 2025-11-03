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
        - Stores entrant profile information<br>
        - Join and leave event waitlist<br>
        - Provide ratings for organizers<br>
        - Receive and view notifications
      </td>
      <td>
        - Organizer<br>
        - Event<br>
        - Notification
      </td>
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
        - Creates, edits, and deletes events<br>
        - Manages event waitlists (invite/cancel entrants)<br>
        - Send notifications to Entrants<br>
        - Stores organizer profile information
      </td>
      <td>
        - Entrants<br>
        - Event<br>
        - Notification
      </td>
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
        - Removes policy-violating content (events, profiles, images)<br>
        - Browses all events and profiles<br>
        - Reviews notification logs
      </td>
      <td>
        - Entrants<br>
        - Organizer<br>
        - Event<br>
        - NotificationLog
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
        - Stores event details (title, description, date, location, capacity)<br> 
        - Maintains waitlist of entrants<br>
        - Tracks event status (active, past, cancelled)<br>
        - Associates with event QR code
      </td>
      <td>
        - Organizer<br>
        - Entrants<br>
        - QRCode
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
      <td> 
         - Stores notification message content<br>
         - Tracks sender and recipients<br>
         - Maintains delivery status
      </td>
      <td>
        - Entrants<br>
        - Organizers<br>
        - NotificationLog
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
      <td> 
         - Generates unique code for each event<br> 
         - Links to associated event details
      </td>
      <td>
        - Event
      </td>
    </tr>
  </tbody>
</table>

## NotificationLog
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: NotificationLog</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaborators</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> 
         - Records all sent notifications<br>
         - Provides audit trail for admin review
      </td>
      <td>
        - Admin<br>
        - Notification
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
      <td> 
         - Displays geographic location of entrants for an event<br>
         - Visualizes entrant distribution
      </td>
      <td>
        - Event<br>
        - Entrants<br>
        - Organizer
      </td>
    </tr>
  </tbody>
</table>
