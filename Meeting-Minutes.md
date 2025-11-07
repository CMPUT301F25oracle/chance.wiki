<!--<details>-->
<!--<summary>Click to expand Project Part 2 meeting minutes</summary>-->

# Project Part 2 meeting minutes
For project part two, we split into three teams of two:

- User Stories team
  - Rishit (rishitsi)
  - Manan (magarwa1)
- CRC Card team
  - Chaitanya (cthakur)
  - Harman (hphull)
- UI Design team
  - Zimeng (qzimeng)
  - Christopher (chlamers)
---
Each team compiled their own meeting minutes while working on their portions, as listed below:
### User Stories team meeting minutes
During each meeting, we:
- Reviewed progress on user story creation.
- Discussed GitHub issue management.
- Implemented of feedback regarding labels and organization

#### Below is our meetings history:
- Oct. 13, 2025
  - Reviewed progress on user story creation.
  - Planned for halfway and final submissions.
- Oct. 14, 2025
  - Utilized a Python automation script with the GitHub CLI to import all user stories from a CSV into GitHub issues.
  - Created structured labels such as:
    - Role-based labels: Entrant, Organizer, Admin
    - Story point labels: Story point: 1, 2, 3, 5
    - Risk labels: Risk level: Low, Medium, High
  - We applied these labels to all issues to enhance readability and filtering.
  - Verified issue formatting, labeling, and assignment consistency across the repository.
- Oct. 16, 2025
  - We collaboratively developed to complete user stories for all project actors (Entrant, Organizer, Admin).
  - We made sure stories were structured following the CMPUT 301 format, including title, description, and acceptance criteria.
  - Each story was entered into GitHub as an individual issue for easier tracking and future sprint management.
---
### CRC Card team meeting minutes
- Oct. 13, 2025
  - Went through CRC card requirements together on call during weekly meeting.
  - Began planning how to the problems and CRC implementation.
- Oct. 19, 2025
  - Worked on CRC cards during call, discussing controller class.
  - Piecing away at more of the CRC work.
  - Made CRC cards for 
-Event
-Lottery
-User/Entrant
-Organizer
-Waiting list
-Invitation
-QR code reader
-Sign up
  - Sent email to TA with work done asking for feedback
- Oct. 20, 2025
  - Recieved feedback from TA, started implementing changes
  - Communicated through messaging and did finishing touches on CRC cards
  - created activity and controller classes based on feedback
-EventListActivity
-EventDetailActivity
-EventCreateActivity
-QRScanActivity
-SignUpActivity
-ProfileActivity
-EventController
-LotteryController
-ProfileController
-SignUpController
-Administrator
  - pushed imlementation on wiki
---
### UI Design team
- Oct. 13, 2025
  - We discussed which software we would use for mockups.
  - Went over possible UI ideas with entire team.
  - Planned next meeting.
- Oct. 17, 2025
  - Met in person to begin planning out UI design.
  - Did a "pair programming" approach with the UI, using one computer for reference interfaces, and the other to piece together the 
    different components as we discussed the design.
  - Settled on a theme the UI could follow, completed the `login screen`, `home screen`, and `profile screen`.
- Oct. 20, 2025
  - Met in person again and continued adding onto our current design.
  - Broke up most elements into reusable templates for speed up future UI mockups.
  - Created several multi-purpose screens to ease future UI development.
  - Finished all remaining UI screens.
  - Completed our story board of application flow.
- Oct. 21, 2025
  - Reviewed project over text communication, both giving our approval to submit it to the wiki.

# Project Part 3 Meeting Minutes

For Project Part 3 (Halfway Checkpoint), we reorganized into specialized teams to implement core functionality:

**Team Structure:**
* **MVC Implementation team**
  * Rishit (rishitsi)
  * Manan (magarwa1)
* **UI Mockups team**
  * Christopher (chlamers)
  * Zimeng (qzimeng)
* **Testing & UML team**
  * Harman (hphull)
  * Chaitanya (cthakur)

Each team compiled their own meeting minutes while working on their portions, as listed below:

---

## MVC Implementation Team Meeting Minutes

During each meeting, we:
* Developed model classes, controllers, and view components
* Integrated Firebase for backend functionality
* Ensured code structure aligned with project architecture

Below is our meetings history:

**October 30, 2025**
* Received feedback and requirements for halfway checkpoint implementation
* Discussed division of work for MVC implementation
* Planned to have 95% of halfway user stories complete by next Thursday
* Agreed to update project backlog as each user story is completed

**November 4, 2025**
* Began generating base classes for the application
* Created foundational model classes (Event, Entrant, Organizer, Administrator, Lottery, WaitingList)
* Started implementing controller classes (EventController, LotteryController, ProfileController)
* Set up Firebase integration structure
* Developed FirebaseManager for centralized Firebase operations
* Implemented QRCodeHandler for QR code generation and scanning
* Created adapter classes for RecyclerViews (EventListAdapter, NotificationAdapter, AdminListAdapter)
* Implemented utility classes (DateUtils, DialogUtils, ValidationUtils)

---

## UI Mockups Team Meeting Minutes

**November 1, 2025 (Weekend)**
* Worked on converting mockups to XML layouts
* Created activity layouts for core screens (EventListActivity, EventDetailActivity, ProfileActivity)
* Developed reusable UI components and templates
* Implemented Material Design components across the application

**November 2, 2025 (Weekend)**
* Finalized remaining XML layouts
* Created layout files for notifications, admin panel, and organizer dashboard
* Ensured consistency across all UI screens
* Integrated navigation components and bottom navigation
* Prepared layouts for testing integration

---

## Testing & UML Team Meeting Minutes

**October 30, 2025**
* Received assignment for both UML diagram creation and regular testing
* Discussed approach for comprehensive testing strategy
* Noted that testing cannot be broken up and requires collaborative effort

**November 6, 2025**
* Generated updated CRC cards based on implementation progress
* Began work on UML class diagrams
* Documented relationships between classes, controllers, and activities

**November 7, 2025**
* Continued development of comprehensive UML diagrams
* Started creating unit tests for model and controller classes
* Prepared testing documentation and test cases
* Worked on integration testing strategy for Firebase operations

---

## Feedback & Next Steps (from October 30, 2025 meeting)
* **Deadline:** 95% completion of halfway checkpoint by November 7, 2025
* **Requirements:**
  * App should be functional for demonstration
  * Update project backlog continuously
  * Close user story issues as each is completed
  * Attend weekly lab meetings at 5 PM
<!--</details>-->