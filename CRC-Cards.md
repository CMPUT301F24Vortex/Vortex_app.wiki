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