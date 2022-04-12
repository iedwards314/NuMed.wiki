# Forward-Clone Features List

## Appointments (CRUD)

### View appointments
- Logged in user is taken to a profile page where they can view their list of appointments
- Users can only view their appointments and not other users
- Non-logged in user cannot view profile page or appointments

### Create an appointment
- Logged in user can create an appointment submitting time (in future) and available doctor
- Non-logged in user cannot create an appointment

### Update an appointment
- Logged in user can update the appointment information on an appointment

### Delete an appointment
- Logged in user can delete the appointment

## Insurance (CRUD)

### View insurance
- Logged in user can see the insurance company on their profile page or no insurance
- Users can only view their insurance and not other users
- Non-logged in user cannot view profile page or insurance

### Create insurance
- Logged in user submit insurance information that will populate on the profile page

### Update insurance
- Logged in user can update their insurance information

### Delete insurance
- Logged in user can remove their insurance information

## Search Functionality (VIEW Only search)

### Search and Find a doctor
- Any user can find a doctor
- A logged in user can see the ability to book an appointment
- A logged in user can submit a question

## Categories Functionality (VIEW Only)

### Categories and Find a doctor
- Any user can find a doctor view a tab at the tope or a discover page that displays doctors by specialty
- A logged in user can see the ability to book an appointment
- A logged in user can submit a question

## Messages (CRUD)

### 
- A logged in user can see a list of messages they've asked to various doctors

### Post a question
- A logged in user can post a message to a doctor

### Update a question
- A logged in user can update a message to a doctor

### Delete a question
- A logged in user can delete a message to a doctor

## Doctors (CRU)

### View Doctors
- Any user can find a list of doctors

### Create a Doctor with doctor privileges
- A user (who is a doctor) can do the following:
  1. Add medical notes
  2. Work with patients (including see all various info)
  3. Observe other doctors profile information (to allow for emergency contact)

### Update a doctor
- A user (who is a doctor) can update their profile info

### Remove a doctor (soft - delete)
- A user (who is a doctor) can delete their info (info remains on database)

## Medical Notes (CRU - Delete is visual but not db)

### View a Medical Note (Doctor required)
- A medical note is attached to the patient and updated by a doctor with instructions
- A doctor clicks on a patient link to view the notes on the profile

### Create a Medical Note (Doctor required)
- A medical note is attached to the patient and created by a doctor with instructions

### Update a Medical Note (Doctor required)
- A medical note is attached to the patient and updated by a doctor with instructions
- A medical note edit requires a reason for the edit

### Delete a Medical Note (Doctor required, soft delete - exists in DB)
- A medical note is attached to the patient and updated by a doctor with instructions
- A medical note deletion requires a reason for the delete and is soft deleted no longer present in the front-end but exists in the backend.
  