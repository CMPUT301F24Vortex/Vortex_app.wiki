# CRC Cards

## Entrant
| Responsibilities                                                           | Collaborators      |
|----------------------------------------------------------------------------|--------------------|
| Manage personal profile information (name, email, phone, profile picture). | EventManager       |
| Join or leave event waiting lists.                                         | NotificationManager|
| Handle notification preferences.                                           | Device             |
| Receive and manage notifications about events.                             |                    |
| Authenticate via device (avoid username/password).                         |                    |

## Admin

| Responsibilities                                              | Collaborators   |
|---------------------------------------------------------------|-----------------|
| Manage and delete events, profiles, images and QR codes       | EventManager    |
| Oversee facility compliance and handle non-compliant removals.| FacilityManager |
| Browse and manage content across the platform.                | Database        |

## EventManager
| Responsibilities                                                           | Collaborators      |
|----------------------------------------------------------------------------|--------------------|
| Manage joining and leaving the waiting list.                               | EventManager       |
| Handle re-selection opportunities.                                         | PoolingSystem      |


## NotificationManager

| Responsibilities                                                                  | Collaborators   |
|-----------------------------------------------------------------------------------|-----------------|
| Send notifications to entrants and organizers based on their preferences.         | Entrant         |
| Support bulk notifications for waiting list updates, selections and cancellations.| EventManager    |

## FacilityManager

| Responsibilities                                                                  | Collaborators   |
|-----------------------------------------------------------------------------------|-----------------|
| Manage facilities and ensure policy compliance.                                   | Admin           |
| Allow administrators to remove non-compliant facilities.                          | Database        |

## Database

| Responsibilities                                                                  | Collaborators   |
|-----------------------------------------------------------------------------------|-----------------|
| Store and retrieve data for events, entrants, notifications and facilities.       | EventManager    |
| Maintain data integrity and support secure storage of sensitive information.      | FacilityManager |
|                                                                                   | Admin           |

## Center

| Responsibilities                                                                  | Collaborators   |
|-----------------------------------------------------------------------------------|-----------------|
| Manages information about the center, including name, address,                    | Event           |
| facility ID, and organizer ID.                                                    | Facility        |

## Event

| Responsibilities                                                                                    | Collaborators|
|-----------------------------------------------------------------------------------------------------|--------------|
| Manages event details such as name, date, time, location, price, and maximum number of participants.| Center       |
| Supports geolocation requirements and associations with facilities/organizers.                      | Facility     |
|                                                                                                     | Orglist      |

## Facility

| Responsibilities                                                                  | Collaborators|
|-----------------------------------------------------------------------------------|--------------|
| Stores and manages facility information, including name, address, and unique ID.  | Center       |
|                                                                                   | Event        |

## NotificationModel

| Responsibilities                                                                                                 |Collaborators|
|------------------------------------------------------------------------------------------------------------------|-------------|
| Manages notification details such as title, message, status, unique ID, and timestamp for display and management.|   --        |

## OrgNotification

| Responsibilities                                                                              |Collaborators|
|-----------------------------------------------------------------------------------------------|-------------|
| Manages organizer-specific notifications, including title, message, notification ID, and date.|  NotificationModel|

## User

| Responsibilities                                                                  | Collaborators|
|-----------------------------------------------------------------------------------|--------------|
| Manages user profile details, including name, email, contact information, avatar URL, device info, and unique ID.  | orgList|
|  Provides access to full name and other attributes.                  | Event|

## UserLocation

| Responsibilities                                                                                                 |Collaborators|
|------------------------------------------------------------------------------------------------------------------|-------------|
| Manages user location details, including name, address, latitude, longitude, and timestamp.|  user      |
| Provides formatted name and coordinates.              |    |

## orgList

| Responsibilities                                                                  | Collaborators|
|-----------------------------------------------------------------------------------|--------------|
| Manages the relationship between organizers and events using user ID and event ID. | User    |
|                                                                                   | Event        |

## MyFirebaseMessagingService

| Responsibilities                                                                  | Collaborators|
|-----------------------------------------------------------------------------------|--------------|
| Handles incoming Firebase Cloud Messaging (FCM) notifications and token management.  |FirebaseAuth |
| Processes notification data, saves tokens to Firestore, and displays notifications on the device.  |FirebaseFirestore |
|                                                                                 |FirebaseMessaging|