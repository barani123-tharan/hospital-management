# Hospital Management System

**Team starter · Outpatient MVP**  
React + Vite · Django REST Framework · MySQL · Figma · Manual QA

This repository contains requirements, work areas and a collaboration guide. Application code and deployment are pending. Use fictional data only. Never upload patient records, credentials, private client documents or production screenshots.

## Start here

[Frontend brief](frontend/Requirements.txt) · [Backend brief](backend/Requirements.txt) · [UI/UX brief](design/Requirements.txt) · [QA scenarios](qa/README.md) · [Thanglish Git guide](CONTRIBUTING.md)

**First demo** — Book a slot, check in, issue a token, record a consultation, release a reviewed report and collect payment. The patient should be able to open their own receipt.

## Pick your work

Confirm your assignment with the lead before editing. These are suggested roles. Each branch starts from the same baseline as `develop`.

| Role | Branch | First responsibility | Folder |
|---|---|---|---|
| FE 1 | `feature/homepage` | Public pages, navigation, shared controls | [frontend/src/components](frontend/src/components/) |
| FE 2 | `feature/appointments` | Doctor directory, slots and booking | [frontend/src/pages/appointments](frontend/src/pages/appointments/) |
| FE 3 | `feature/staff-dashboard` | Reception, doctor, lab and admin screens | [frontend/src/pages/staff](frontend/src/pages/staff/) |
| FE 4 | `feature/patient-portal` | Login, patient dashboard, bills and downloads | [frontend/src/pages/patient](frontend/src/pages/patient/) |
| BE 1 | `feature/accounts` | Sessions, staff permissions and patient identity | [backend/accounts](backend/accounts/) |
| BE 2 | `feature/scheduling` | Doctor schedules, appointments, queue tokens | [backend/scheduling](backend/scheduling/) |
| BE 3 | `feature/clinical` | Consultations, prescriptions and lab review | [backend/clinical](backend/clinical/) |
| BE 4 | `feature/billing` | Invoices, payment receipts and alerts | [backend/billing](backend/billing/) |
| Design | `feature/uiux` | Figma flows, tokens and design handoff | [design](design/) |
| QA | `feature/testing` | Test scenarios, bug reports and retests | [qa](qa/) |

## Milestones

1. PM confirms scope and owners. Design shares the booking prototype and error states.
2. FE 1 initializes Vite in the existing frontend directory without deleting team folders. BE 1 initializes Django and shares local setup instructions. Merge both foundations into develop before parallel integration.
3. FE 2 and BE 2 agree on the [booking example](docs/booking.md). Build the first complete flow, then connect clinical and billing modules.
4. QA tests develop. Lead reviews fixes, merges a release PR into main and records the commit tested. Branch rules here describe team practice.
5. DevOps can stage the React build on Vercel and Django on Render with a separate MySQL instance. Use environment secrets, run migrations, smoke-test the booking flow and prepare rollback. No live patient use before hospital approval and operational review.
