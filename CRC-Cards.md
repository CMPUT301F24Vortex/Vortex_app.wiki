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
- FacilityManager
- Database

---
- EventManager
<img width="325" alt="Image_20241011195856" src="https://github.com/user-attachments/assets/bf3a8d91-229d-487d-9f99-5ab35cee2904">