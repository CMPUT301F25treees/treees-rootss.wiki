 Data Models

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
             - Store user profile data (uid, email, username, role)<br>
             - Store account metadata (createdAt, rating)<br>
             - Helper to check if user is Admin
        </td>
        <td>
          <i>None</i>
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: UserEvent</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - <b>Primary Event Model</b> (used in all main features)<br>
             - Store event details (title, description, price, capacity)<br>
             - Store timing (start, end, selection dates)<br>
             - Store specialized data (geo requirement, QR data, poster URL)<br>
             - Manage waiting list and organizer ID
        </td>
        <td>
          <i>None</i>
        </td>
      </tr>
    </tbody>
  </table>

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
             - <b>Alternative/Legacy Event Model</b> (located in <code>data/model</code>)<br>
             - Defines event structure for specific repository interfaces or legacy components<br>
             - Parallel structure to <code>UserEvent</code>
        </td>
        <td>
          <i>None</i>
        </td>
      </tr>
    </tbody>
  </table>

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
             - Store a single entrant's geolocation (latitude, longitude)<br>
             - Link location to a specific user UID
        </td>
        <td>
          <i>None</i>
        </td>
      </tr>
    </tbody>
  </table>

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
             - Store the state of all users for a specific lottery/event<br>
             - Maintain distinct lists: all, invited, cancelled, waiting, final
        </td>
        <td>
          <i>None</i>
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: UNotiItem</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Model for a single user notification (e.g., lottery win, invite)<br>
             - Store message content, sender, event ID, status, and timestamp
        </td>
        <td>
          <i>None</i>
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: UPastEventItem</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Model for displaying a summarized past event<br>
             - Store title, price, date, and status
        </td>
        <td>
          <i>None</i>
        </td>
      </tr>
    </tbody>
  </table>

  ---

  Core & Utilities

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
             - Singleton that holds the currently logged-in <code>User</code> object<br>
             - Provide global access to current user context<br>
             - Handle session clearing (logout)
        </td>
        <td>
             - User
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: AuthenticationController</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Handle login with Email/Password<br>
             - Manage auto-login via <code>DeviceLoginStore</code><br>
             - Verify user existence and roles in Firestore<br>
             - Update <code>UserSession</code> upon success
        </td>
        <td>
             - UserSession<br>
             - DeviceLoginStore<br>
             - FirebaseAuth<br>
             - FirebaseFirestore
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: DeviceLoginStore</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Persist the last signed-in user to local <code>SharedPreferences</code><br>
             - Retrieve user credentials for auto-login<br>
             - Clear storage on logout
        </td>
        <td>
             - SharedPreferences (Android)
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: ExportHelper</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Format lists (e.g., participant names) into CSV strings<br>
             - Launch system file picker for saving files<br>
             - Write CSV data to device storage
        </td>
        <td>
             - Fragment/Activity (for Context & Result Registry)
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: ImageUtils</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Generate default poster URIs from app resources<br>
             - Handle temporary file creation for images
        </td>
        <td>
             - Context
        </td>
      </tr>
    </tbody>
  </table>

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
             - Registry for global service instances<br>
             - Lazily initializes and provides the <code>EventRepository</code>
        </td>
        <td>
             - EventRepository
        </td>
      </tr>
    </tbody>
  </table>

  ---

  Repositories (Data Layer)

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
             - Define contract for creating, updating, and fetching events<br>
             - Abstract the underlying data source (Firebase) from the UI
        </td>
        <td>
             - UserEvent<br>
             - Event<br>
             - FirebaseEventRepository (Implementation)
        </td>
      </tr>
    </tbody>
  </table>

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
             - Define contract for destructive user operations<br>
             - Delete user documents from Firestore<br>
             - Delete events created by a user<br>
             - Delete Firebase Auth records
        </td>
        <td>
             - FirebaseUser<br>
             - FirebaseUserRepository (Implementation)
        </td>
      </tr>
    </tbody>
  </table>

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
             - Upload image URIs to Cloudinary<br>
             - Return secure URLs via callbacks
        </td>
        <td>
             - Cloudinary MediaManager
        </td>
      </tr>
    </tbody>
  </table>

  ---

  Feature Models

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: ProfileModel</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Fetch user profile data from Firestore<br>
             - Update user profile fields (Name, Phone)<br>
             - Handle sensitive email updates with verification<br>
             - Re-authenticate user credentials
        </td>
        <td>
             - FirebaseFirestore<br>
             - FirebaseAuth<br>
             - FirebaseUser
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: OHomeModel</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Store the list of events owned by the organizer<br>
             - Manage active filter state (Upcoming vs. Past)<br>
             - Filter events based on the current date
        </td>
        <td>
             - UserEvent
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: UHomeModel</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Store the list of all available events<br>
             - Manage Interest filters (tags)<br>
             - Manage Availability Range filters (start/end dates)<br>
             - Filter events by theme and date overlap
        </td>
        <td>
             - UserEvent
        </td>
      </tr>
    </tbody>
  </table>

  ---

  Feature Controllers

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: ProfileController</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Manage User Profile screen logic<br>
             - Validate input (Name, Email)<br>
             - Coordinate profile updates between View and Model
        </td>
        <td>
             - ProfileView<br>
             - ProfileModel<br>
             - FirebaseAuth
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: DeleteProfileController</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Handle logic for deleting a user profile (Self-Deletion)<br>
             - Handle logic for Admin deleting another user (Admin-Deletion)<br>
             - Archive deleted users to "deletedUsers" collection
        </td>
        <td>
             - DeleteProfileView<br>
             - UserRepository<br>
             - FirebaseAuth<br>
             - FirebaseFirestore
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: RatingController</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Submit new ratings for organizers<br>
             - Fetch aggregated ratings for display<br>
        </td>
        <td>
             - FirebaseUserRepository (Concrete)<br>
             - FirebaseFirestore
        </td>
      </tr>
    </tbody>
  </table>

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
             - Manage state for the Admin Event Dashboard<br>
             - Fetch all events from Firestore<br>
             - Filter events based on search query and mode (Events vs. Images)
        </td>
        <td>
             - AdminHomeView<br>
             - FirebaseFirestore<br>
             - UserEvent
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: AdminUsersController</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Manage state for the Admin "Browse Profiles" screen<br>
             - Fetch list of all users<br>
             - Handle "Demote Organizer" actions<br>
             - Filter users by role or search query
        </td>
        <td>
             - AdminUsersView<br>
             - FirebaseFirestore
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: OHomeController (Organizer)</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Manage state for the Organizer Dashboard<br>
             - Fetch events created by the current user via Repository<br>
             - Delegate filtering logic to OHomeModel<br>
             - Handle search input
        </td>
        <td>
             - OHomeView<br>
             - OHomeModel<br>
             - FirebaseEventRepository<br>
             - FirebaseAuth
        </td>
      </tr>
    </tbody>
  </table>

  <table>
    <thead>
      <tr>
        <th colspan="2" align="center">Class: UHomeController (Attendee)</th>
      </tr>
      <tr>
        <th><b>Responsibility</b></th>
        <th><b>Collaborators</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
             - Manage state for the Entrant/Attendee Home screen<br>
             - Fetch all events via Repository<br>
             - Delegate complex filtering (Interests, Availability) to UHomeModel<br>
             - Handle search input
        </td>
        <td>
             - UHomeView<br>
             - UHomeModel<br>
             - FirebaseEventRepository<br>
             - FirebaseAuth
        </td>
      </tr>
    </tbody>
  </table>
