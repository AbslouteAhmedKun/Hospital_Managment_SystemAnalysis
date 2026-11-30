# Clinic Appointment System: Class Diagram
## Made by Ahmed Tamer
This folder describes the class design for a clinic appointment system. The diagram file `clinic_24_class_diagram.drawio` contains 24 classes grouped into three clusters, with 25 relationships between them.

Open the `.drawio` file in draw.io (app.diagrams.net) or the VS Code draw.io extension.

---

## The three clusters

### 1. Patient-based (11 classes)
Everything a patient sees or does: registering, browsing doctors, booking, and managing their own appointments.

| Class | What it does |
|---|---|
| PatientRegistration | Creates a new patient account and validates the data (including email availability). |
| PatientDashboard | Shows the patient's upcoming and past appointments and their notifications. |
| PatientProfileManagement | Lets the patient view and update their own profile. |
| MyAppointments | Lists the patient's appointments and opens the details of one. |
| AppointmentBooking | Books an appointment with a doctor at a chosen time and confirms it. |
| AppointmentCancellation | Cancels an appointment and records the reason and date. |
| AppointmentRescheduling | Moves an appointment to a new date and time slot, after checking the slot is free. |
| AvailableTimeSlots | Shows which time slots a doctor has free on a given date. |
| DoctorList | Shows all doctors and lets the patient select one. |
| DoctorSpecialtyFilter | Filters the doctor list by specialty. |
| DoctorProfile | Shows a doctor's qualifications, experience, fee, and bio. |

### 2. Doctor-based (5 classes)
Tools for doctors to manage their working day and their patients' records.

| Class | What it does |
|---|---|
| DailySchedule | Shows the doctor's appointments for a given day and counts them. |
| TimeSlotManagement | Adds, removes, and validates the time slots a doctor offers. |
| AppointmentStatusManagement | Changes an appointment's status (for example, scheduled to completed) and checks that the change is allowed. |
| DoctorProfileManagement | Lets a doctor update their own profile. |
| MedicalRecordsManagement | Adds, reads, updates, and deletes a patient's medical records (diagnosis, treatment, prescription). |

### 3. Administrative (8 classes)
Accounts, security, system-wide appointment control, notifications, and reports.

| Class | What it does |
|---|---|
| RoleBasedLogin | Checks credentials, identifies the user's role, and authorizes access. |
| UserLogout | Ends the session and invalidates it. |
| PasswordManagement | Changes, resets, and validates passwords. |
| DoctorSpecialtyManagement | Lets an administrator add, update, or delete doctors and specialties. |
| AppointmentManagement | Views, updates, and deletes any appointment in the system. |
| AppointmentSearchFilter | Searches and filters appointments by doctor, patient, status, and date range. |
| AppointmentNotifications | Sends booking confirmations, cancellation notices, and reminders, and marks notifications as read. |
| ReportsStatistics | Generates appointment and patient reports, calculates statistics, and exports them. |

---

## Relationships

Each line in the diagram is one of four types. The label on each line says what the link does, and the multiplicity says how many objects are involved.

| Type | Symbol | Meaning | Example in this diagram |
|---|---|---|---|
| Association | plain line | A lasting link between two classes | DoctorList opens DoctorProfile |
| Aggregation | hollow diamond on the whole | "Has-a". Parts can exist without the whole. | AppointmentManagement contains AppointmentSearchFilter |
| Composition | filled diamond on the whole | "Owns". The part does not outlive the whole. | MyAppointments owns AppointmentCancellation and AppointmentRescheduling |
| Dependency | dashed arrow | Short-lived use, such as calling a method | AppointmentBooking reads free slots from AvailableTimeSlots |

Multiplicities:

- `[1]` exactly one
- `[0..1]` zero or one
- `[0..*]` zero or many
- `[1..*]` one or many
- `[2..5]` between 2 and 5

---

## Key relationships

- **Booking flow:** AppointmentBooking reads AvailableTimeSlots and triggers AppointmentNotifications.
- **Cancellation and rescheduling:** these are part of MyAppointments (composition). Cancellation updates the status through AppointmentStatusManagement and triggers a notice through AppointmentNotifications.
- **Login and session:** RoleBasedLogin manages UserLogout's session, and sends the user to PatientDashboard. PasswordManagement verifies credentials through RoleBasedLogin.
- **Doctor analysis:** ReportsStatistics is linked to DoctorProfileManagement with the `<analysis>` label, and it reads all appointments from AppointmentManagement.
- **Specialties:** DoctorSpecialtyManagement updates the specialties that DoctorSpecialtyFilter uses.

---

## Assumptions

- The diagram has no inheritance or interfaces, because the requirements describe no class hierarchy.
- Attribute and method types are not specified in the requirements, so they are omitted. Visibility is shown: `-` for private attributes, `+` for public methods.
- Relationships were inferred from how the requirements describe the features. Review them against your actual design before implementation.
