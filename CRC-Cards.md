# CRC Cards

## Entrant
| Responsibilities                                                           | Collaborators      |
|----------------------------------------------------------------------------|--------------------|
| Manage personal profile information (name, email, phone, profile picture). | EventManager       |
| Join or leave event waiting lists.                                         | NotificationManager|
| Handle notification preferences about events.                              | Device             |
| Authenticate via device (avoid username/password).                         | Admin              |

## Admin

| Responsibilities                                              | Collaborators   |
|---------------------------------------------------------------|-----------------|
| Manage and delete events, profiles, images and QR codes       | EventManager    |
| Oversee facility compliance and handle non-compliant removals.| FacilityManager |
| Browsed and manage content across the platform.               | Database        |
