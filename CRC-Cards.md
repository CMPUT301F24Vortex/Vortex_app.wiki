## Class: Entrant

**Responsibilities**:
- Manage personal profile information (name, email, phone, profile picture).
- join or leave event waiting lists.
- Handle notification preferences.
- Receive and manage notifications about events.
- Authenticate via device (avoid username/password).

**Collaborators**:
- EventManager
- NotificationManager
- Device

---

## Class: Admin
**Responsibilities**:
- Manage and delete events, profiles, images and QR codes.
- Oversee facility compliance and handle non-compliant removals.
- Browse and manage content across the platform.

**Collaborators**:
- EventManager
- FacilityManager
- Database