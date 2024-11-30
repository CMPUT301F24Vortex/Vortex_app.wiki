1. Folder Structure
Action Plan:
Organize the project files into a clear folder structure for better organization and readability.

Example Folder Structure:
plaintext
Copy code
project-root/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── project/
│   │   │               ├── controllers/    # All controllers (e.g., MainController.java)
│   │   │               ├── models/         # All data models (e.g., User.java, Event.java)
│   │   │               ├── views/          # UI-related code or XML layouts
│   │   │               ├── services/       # Logic-heavy services (e.g., FirebaseService.java)
│   │   │               └── utils/          # Utility classes (e.g., DateUtils.java)
│   ├── test/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── project/
│   │   │               ├── controllers/    # Test files for controllers
│   │   │               ├── models/         # Test files for models
│   │   │               └── services/       # Test files for services
├── docs/
│   ├── meeting_logs/                       # Meeting logs
│   ├── javadoc/                            # Generated Javadoc
│   └── backlog.md                          # GitHub backlog document
├── resources/                              # Any non-code resources (e.g., images, JSON files)
└── build.gradle                            # Gradle file (or pom.xml for Maven)
Deliverable:
Move existing files into their respective folders based on this structure.
Push the organized project to the GitHub repository.

2. Update the GitHub Backlog
Action Plan:
Ensure that the project backlog is complete, organized, and updated on GitHub.

Steps:
Audit Existing Backlog:

Review the backlog for missing tasks.
Identify tasks required to address the feedback (e.g., folder restructuring, Javadoc generation).
Add Missing Tasks:

Example tasks:
"Organize folder structure."
"Generate Javadoc for codebase."
"Record and upload meeting logs."
"Fix Firebase integration."
"Complete testing for controllers and models."
Use Labels:

Add labels for clarity, e.g., enhancement, bug, documentation, testing.
Assign Tasks:

Assign tasks to team members.
Set due dates if necessary.
Example Backlog Task Format: On GitHub, add issues like this:

markdown
Copy code
**Task**: Organize folder structure
**Description**: Move files into a structured format as per project guidelines.
**Assigned to**: [Team Member Name]
**Priority**: High
**Status**: Open
Deliverable:
A fully updated GitHub backlog with all tasks, labels, and assignments.


3. Record Meeting Logs
Issue: we didn't record any meeting log so far.
Action Plan:
Document past and future meeting discussions for better tracking and accountability.

Steps:
Create a Standard Template: Use the following format:

example
Date: [YYYY-MM-DD]
Attendees: [List of Names]
Agenda: [List agenda items]
Discussion Points: [Key points discussed]
Action Items: [Tasks with assigned members and deadlines]


Review notes or team communication to create logs for previous meetings.
Save Logs: We saved in wiki in github.