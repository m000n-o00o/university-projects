# Hajj Platform Enhancement

**Course:** Introduction to Software Engineering (SE120) · Group project (4 members)
**My part:** a part in every phase, the UI design of the prototype screens, the final report and the presentation

How can the Hajj management platform give field staff and pilgrims accurate, live data without making the app harder to use? Over four phases we took one problem from proposal to a tested, clickable prototype.

## The problem
- Sensor readings (crowd density, location) do not reach the administrative databases in real time.
- Field staff sign out and back in several times a day to switch between accounts and update their location, so some end up entering inaccurate data just to finish.
- The interface is hard to use for elderly, disabled and non-technical pilgrims.

## The solution
An enhancement to the existing platform, not a new system:

| Goal | What it does |
|---|---|
| Real-time sync | Sensor readings are checked for duplicate or corrupt data, then saved automatically |
| One session | Field staff switch between their roles without signing out |
| Accessible UI | Large text, a limit of three main actions on the pilgrim screen, and voice guidance |

## Project phases

| Phase | Output |
|---|---|
| 1. Proposal and scope | Problem, target users, proposed solution, scope, assumptions, timeline |
| 2. Requirements | 6 functional and 5 non-functional requirements, 3 personas, 2 use case diagrams, 2 use case descriptions |
| 3. Design | 4-layer architecture (UI, authentication with Nafath, sync logic, central database), wireframes, UML sequence diagram |
| 4. Prototype and testing | 7-screen high-fidelity prototype in Figma, 5 test cases (all passed), limitations, reflection |

## Prototype
[Open the clickable prototype in Figma](https://www.figma.com/proto/LeRiEVb6OAOZz23UTNKEt9/hajj-app?node-id=1-157&starting-point-node-id=1%3A158&scaling=scale-down)

Two paths in one app: field staff (sign in, home, profile with role switching, live map, alerts) and pilgrims (accessible home screen and one-tap help request). The data on the screens is static sample data.

<p>
<img src="prototype/1_sign-in.png" width="160" alt="Sign in">
<img src="prototype/2_staff-home.png" width="160" alt="Field staff home">
<img src="prototype/3_profile.png" width="160" alt="Profile and role switching">
<img src="prototype/4_live-map.png" width="160" alt="Live map">
</p>
<p>
<img src="prototype/5_alerts.png" width="160" alt="Alerts">
<img src="prototype/6_pilgrim-home.png" width="160" alt="Pilgrim home">
<img src="prototype/7_help-sent.png" width="160" alt="Help confirmation">
</p>

## My part
- **Phase 1, proposal:** the problem context and the target users.
- **Phase 2, requirements:** the use case descriptions for UC-01 Request Assistance (pilgrim) and UC-02 Update Field Staff (administrator), each with preconditions, main flow, alternative flows or extensions, and postconditions.
- **Phase 3, design:** the UML sequence diagram for how a pilgrim's help request moves from Nafath sign-in through the app and database to the nearest field staff, and to the operations center when no staff is available. [View the diagram](diagrams/sequence-diagram.png)
- **Phase 4, testing:** five test cases, each tied to a functional requirement.
- **Prototype UI:** UX/UI work on the prototype screens, with a government-style look and an English / Arabic option.
- **Final report:** brought the four phases together into one report.
- **Presentation:** built the project presentation.

| Test | Checks | Requirement | Result |
|---|---|---|---|
| TC-01 | Sign in detects the user's role | FR-2 | Passed |
| TC-02 | Staff switch roles without signing out | FR-2 | Passed |
| TC-03 | Live sync status on Home and Live Map | FR-3 | Passed |
| TC-04 | Crowd density per zone, including a sensor with no signal | FR-1 | Passed |
| TC-05 | A pilgrim requests help in one tap | FR-4, UC-01 | Passed |

## Limitations
- No administrator dashboard that shows all zones in one screen.
- Help requests do not reach real teams, and there is no live GPS tracking or route guidance; the prototype is not connected to sensors or a database.

## Files
| File | Content |
|---|---|
| `report.pdf` | Final report covering all four phases |
| `presentation.pdf` | Project presentation (7 slides) |
| `prototype/` | The seven prototype screens |
| `diagrams/sequence-diagram.png` | UML sequence diagram for UC-01 Request Assistance |

Student IDs were removed from the report, and the sample National ID in the prototype is masked.
