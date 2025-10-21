<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: <code>App</code></th>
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

<hr>

<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Interface: <code>Users</code></th>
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

<hr>

<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: <code>Entrants</code></th>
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

<hr>

<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: <code>Organizer</code></th>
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

<hr>

<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Class: <code>Admin</code></th>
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
