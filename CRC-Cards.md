## App
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: App</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaboration</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Stores and receives data of users, administrators and organizers<br>
        - Renders UI
      </td>
      <td>
        - Organizer<br>
        - Admin<br>
        - Entrants<br>
        - Events
      </td>
    </tr>
  </tbody>
</table>

## Users
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Interface: Users</th>
    </tr>
    <tr>
      <th><b>Responsibility</b></th>
      <th><b>Collaboration</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>- Enforce User information</td>
      <td>- Admin<br>- Entrants<br>- Organizers</td>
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
      <th><b>Collaboration</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Stores user information<br>
        - Enrols and leave events (first through watchlist)<br>
        - Rates organizers<br>
        - Receives notifications from Organizer
      </td>
      <td>
        - Organizer<br>
        - Admin<br>
        - Watchlist<br>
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
      <th><b>Collaboration</b></th>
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
        - Database<br>
        - Notification<br>
        - Watchlist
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
      <th><b>Collaboration</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Remove events, profiles (Entrants and organizers)<br>
        - Remove images that violate app policy<br>
        - Browse all events, profiles<br>
        - Review logs of all notifications
      </td>
      <td>
        - Entrants<br>
        - Organizer<br>
        - App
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
      <th><b>Collaboration</b></th>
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
        - Database<br>
        - Watchlist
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
      <th><b>Collaboration</b></th>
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
        - App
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
      <th><b>Collaboration</b></th>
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
      <th><b>Collaboration</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Enables app Entrants to access the app </td>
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
      <th><b>Collaboration</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Store event details </td>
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
      <th><b>Collaboration</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        - Convert all lists of Entrants into map form<br>
        - Allow Entrants to view location of Entrants
      </td>
      <td>
        - App<br>
        - Entrants<br>
        - Organizer<br>
        - Admin<br>
        - Watchlist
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
      <th><b>Collaboration</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> - Store notification messages </td>
      <td>
        - Entrants<br>
        - Organizers<br>
        - Admin
      </td>
    </tr>
  </tbody>
</table>

