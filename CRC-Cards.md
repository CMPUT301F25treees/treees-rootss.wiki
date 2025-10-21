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
        - Stores and receives data of Entrants, administrators, organizers and events<br>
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
        - Logs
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
        - Remove events, profiles (Entrants and organizers), images that violate app policy<br>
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
      <td>
        - Enables app Entrants to login to the app
      </td>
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
      <td>
        - Display the location of the entrants in an event on a map
      </td>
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
