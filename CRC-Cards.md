
#### Class: `App`
| **Responsibility** | **Collaboration** |
|----------------|----------------|
|  - Stores and receives data of users, administrators and organizers <br> - Renders UI | - Organizer <br> - Admin <br> - Entrants <br> - Events|

***

#### Interface: `Users`
| **Responsibility** | **Collaboration** |
|----------------|----------------|
|- Enforce User information | - Admin <br> - Entrants <br> - Organizers|

***

#### Class: `Entrants`
| **Responsibility** | **Collaboration** |
|----------------|----------------|
|  - Stores user information <br> - Enrols and leave events (first through watchlist) <br> - Rates organizers <br> - Receives notifications from Organizer| - Organizer <br> - Admin <br> - Watchlist <br> - Notification|

***

#### Class: `Organizer`
| **Responsibility** | **Collaboration** |
|----------------|----------------|
|  - Create, edit, and delete Events <br> - Cancel, and invite Entrants to Events <br> - Send notifications to Entrants| - Entrants <br> - Events <br> - Database <br> - Notification <br> - Watchlist|

***

#### Class: `Admin`
| **Responsibility** | **Collaboration** |
|----------------|----------------|
| - Remove, events, profiles (Entrants and organizers) <br> - images that violate app policy <br> - Browse all events, profiles <br> - Review logs of all notifications   |  - Entrants <br> - Organizer <br> - App  |

