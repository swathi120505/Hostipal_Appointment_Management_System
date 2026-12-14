# MediBook

Flutter starter app for patient, doctor, and administrator accounts. It uses
Supabase Auth, Postgres with Row Level Security, Riverpod, and `go_router`.

## Local doctor UI demo

The Supabase local seed adds one demo doctor and synthetic patient appointments
so the doctor dashboard, requests, consultation, profile, and patient screens
can be previewed with records. Every seeded name and clinical note is marked
as demo-only and is not real patient data.

Run these commands from `frontend/`:

```powershell
supabase start
supabase db reset
$env:SUPABASE_URL = "http://127.0.0.1:54321"
$env:SUPABASE_PUBLISHABLE_KEY = ((supabase status -o env | Select-String '^ANON_KEY=').Line -split '=', 2)[1].Trim('"')
flutter run -d web-server --web-port 8081 --dart-define="SUPABASE_URL=$env:SUPABASE_URL" --dart-define="SUPABASE_PUBLISHABLE_KEY=$env:SUPABASE_PUBLISHABLE_KEY"
```

Run `supabase db reset` only against the local Supabase stack; do not use
`--linked`.

Open `http://127.0.0.1:8081/` and sign in as
`demo.doctor@medibook.test` with password `DemoDoctor!2026`. This login and
seed are for the local Supabase instance only. Do not apply `seed.sql` to a
hosted or production project, and do not use the demo records for clinical
decisions.

## Supabase setup

1. Install the Flutter SDK and configure an Android or iOS development
   environment. This workspace has app source and its package manifest, but
   does not include generated Android/iOS runner projects.
2. Generate native runner projects in a temporary Flutter app, then copy its
   `android/` and/or `ios/` folders into `frontend/`. Keep this workspace's
   existing `lib/` and `pubspec.yaml`.
3. In the Supabase Dashboard, enable Email sign-in. Initialize the database
   using **one** of these methods:

   - **SQL Editor:** Open `supabase/sql_editor_complete_init.sql`, paste its
     contents into a new query in **SQL Editor**, and run it. The script is
     transactional and safe to rerun; it creates or updates the schema without
     dropping tables or deleting existing records.
   - **Supabase CLI:** Apply the tracked migrations instead:

     ```powershell
     cd frontend
     supabase login
     supabase link --project-ref YOUR_PROJECT_REF
     supabase db push
     ```

   Do not run both methods on the same project: the SQL Editor bootstrap does
   not record the individual migration versions in Supabase's migration
   history. After database setup, deploy the Edge Functions:

   ```powershell
   supabase functions deploy create-doctor
   supabase functions deploy delete-patient-account
   supabase functions deploy provision-admin
   ```

4. Fetch Dart dependencies and run the app with your project URL and
   **publishable** key:

   ```powershell
   flutter pub get
   flutter run --dart-define=SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
   ```

   In VS Code, you can instead select **MediBook (Supabase)** under Run and
   Debug. It prompts for the project URL and publishable key without saving
   the key in the workspace.

   Patient sign-in requires a matching `public.users` profile with the
   `patient` role and `active = true`. Password-reset links are sent through
   Supabase Auth; configure its Site URL, allowed Redirect URLs, and email
   delivery settings for the app URL you use.

   The publishable key is intended for client apps. Never put a Supabase
   `service_role` key in Flutter or source control.

   The `create-doctor` Edge Function requires an authenticated active admin. It
   creates the Auth account using the server-side service-role key, converts the
   trigger-created patient profile to a doctor profile, and rolls back the Auth
   user if profile creation fails. The temporary password is generated in the
   admin app and shown only once after successful creation; never share or log it.

   The `delete-patient-account` Edge Function requires the patient's current
   password and verifies it server-side. It anonymizes appointment history,
   cancels future appointments, and removes prescriptions and notifications
   before deleting the Auth user; Auth deletion then cascades the patient and
   user profiles. If Auth deletion fails after this cleanup, the response
   explains that the patient can retry.

   The `provision-admin` Edge Function requires an authenticated active admin.
   It invites a new Auth user by email, assigns the `admin` role server-side,
   and removes the trigger-created patient profile. Ensure the project has the
   `SUPABASE_SERVICE_ROLE_KEY` Edge Function secret configured; never pass it
   to Flutter or commit it. The invitee sets their password through the
   Supabase email invitation.

The signup database trigger creates each new account with the `patient` role
and `active = true`, and creates the matching patient profile from registration
metadata; it ignores role values in signup metadata. When email confirmation
is enabled, users must verify their address before the app can open Patient
Home. Each role login verifies the matching active `public.users` profile, and
the router redirects authenticated users away from every other role's screens.
Doctor accounts marked `must_change_password` are kept on the forced password
screen until a successful password update clears that flag through a database
trigger. Role assignment is restricted to trusted server-side provisioning;
authenticated clients can update only their own display name. Account owners
cannot change their role, active status, or email. RLS limits patients to their
own records and appointments, doctors to their own schedules and assigned
appointments, and admins to administrative access. Appointment snapshot fields
are copied from the patient/doctor profiles and selected slot by the database.

## Bootstrap the first admin

1. In Supabase Dashboard, open **Authentication → Users** and create the
   administrator account with its intended email and password.
2. Copy the new user's UUID.
3. Open **SQL Editor** and run the following, replacing the UUID:

   ```sql
   update public.users
   set role = 'admin', active = true, must_change_password = false
   where id = '<auth-user-uuid>';

   delete from public.patients
   where id = '<auth-user-uuid>';
   ```

The Auth trigger initially creates every account as a patient. Changing the
role through the Dashboard's SQL Editor is the one-time trusted bootstrap
operation; authenticated users cannot assign roles through the app or database
API. For additional admins, deploy and call `provision-admin` using an active
admin session; it sends an invitation instead of accepting a password from the
client. Keep admin accounts protected with strong passwords and MFA.

## Current scope

The project includes Supabase Auth wiring and typed models/services for users,
patients, doctors, departments, slots, appointments, prescriptions, and
notifications. The admin dashboard, department management, and doctor list,
search, profile editing, activation controls, and secure doctor-account
provisioning are implemented. Doctor onboarding stores phone, experience, and
weekly availability. The doctor dashboard shows today's appointments, the
doctor's distinct patients, pending requests, next confirmed patient, and
today's schedule using only appointments assigned to the signed-in doctor.
Appointment slots are generated when a patient opens
booking. Doctor activation synchronizes the doctor and user active flags;
signed-in doctors are rechecked every 15 seconds and signed out when disabled.
Admins can search patients by name or phone and block or unblock accounts.
Inactive patient accounts are denied appointment booking by the database and
signed out by the app's status check within 15 seconds. Admins can view all
appointments and filter by date, doctor, or status. The admin appointment
migration adds the rescheduled status and PostgreSQL indexes for common
schedule filters. Patients can browse active departments and doctors, search
by doctor or specialty, view active doctor profiles, and see their nearest
upcoming appointment. The booking screen generates 30-minute appointments
over the next seven days from each doctor's weekly availability. It disables
past and booked times, and reserves a selection atomically through the
`patient_book_doctor_appointment` database function so concurrent requests
cannot reserve the same doctor/time. The current schedule model uses
Asia/Kolkata as its hospital timezone.

Patients can view Upcoming, Completed, and Cancelled appointments, cancel or
reschedule an eligible future appointment, read rejection reasons, and view
prescriptions attached to completed visits. Cancellation releases the active
booking, while rescheduling moves the appointment and changes it to Pending in
one database transaction. The
`20261210010000_patient_appointments.sql` migration adds appointment fee and
rejection-reason snapshots and the atomic reschedule/status functions.

Doctors can review pending appointment requests, confirm or reject them, or
move a request to a free 30-minute time in their configured schedule. Rejecting
and rescheduling require a reason. Doctor rescheduling reserves the selected
time and updates the appointment atomically; the patient sees the new time and
the doctor's reason. Apply
`20261210030000_doctor_appointment_requests.sql` before using this screen.

Doctors can search their unique appointment patients and open a patient's
completed-visit history with diagnosis notes. The list and history are scoped
to the signed-in doctor's appointments.

Doctors can edit their own specialization, experience, and available weekdays.
The consultation fee remains read-only and controlled by administrators.
Doctors can change their password or sign out from the Profile tab.
Apply `20261210050000_doctor_profile_self_edit.sql` to enforce the same
field restrictions in the database.

Appointment creation, status changes, and reschedules write notifications for
the other appointment participant in the same database transaction. The
notifications inbox updates through Supabase Realtime, shows unread counts,
and displays local device notifications while the app is running. Apply
`20261210060000_appointment_notifications.sql` to install the trigger and add
the notifications table to the Realtime publication. Local notifications use
the device notification permission; this feature does not use FCM or server
keys.

Doctors can open a confirmed appointment from the dashboard, review the
patient's details and up to 20 previous visits with that doctor, and record
diagnosis notes and prescription medicines. Marking a consultation complete
stores its diagnosis and prescription and changes the appointment status in a
single database transaction. Patients can read the saved diagnosis with their
prescription. Apply
`20261210040000_doctor_consultations.sql` before using the consultation screen.

Patients can view and edit their profile, change their password, read the
in-app privacy notice, sign out, and delete their account. Profile edits update
the user and patient rows atomically. Account deletion requires password
re-entry, anonymizes appointment history, cancels future bookings (releasing
their times), removes prescriptions and notifications, then deletes the Auth
account through the server-side Edge Function.

## Validation

Run `flutter analyze` from `frontend/`. Flutter and Dart must be installed and
available on `PATH`.

Run the database authorization tests against Supabase's local Postgres
emulator from `frontend/`:

```powershell
supabase start
supabase db reset
supabase test db
```

The role-access tests exercise patient, doctor, admin, and disabled-user reads,
forbidden writes, and role-assignment restrictions under authenticated RLS
policies. Disabled accounts must
not be able to read their own user row, private records, departments, doctor
directory, or available slots.
