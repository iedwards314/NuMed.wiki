# NuMed User Stories

## Users - (Patients)

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
        - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form 
      with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
        - So that I can seamlessly access the site's functionality.
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
      my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Demo User (Patient)

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup 
  and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
        - So that I can test the site's features and functionality without needing to stop and enter 
          credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the home page.
        - So that I can easily log out to keep my information secure.

## Patient View
## Appointments (CRUD)

### View Appointments
- As a logged in user, I want to see a list of my appointments when I first log into the site order by latest to earliest
  - While on my user page:
    - I can see the list of appointments after log-in.
        - So that I can easily see my upcoming appointments.

### Create Appointments
- As a logged in user, I want to schedule an appointment with a doctor
  - While on any page:
    - I can see a button that when clicked takes me to the create appointment form
    - I can fill out the required information on the form and book an appointment
        - So that I can easily book an appointment

### Update Appointments
- As a logged in user, I want to update an appointment with a doctor
  - While on my profile page:
    - I can see the appointments and click a button that will take me to an update appointment form
    - I can fill out the required information on the form and update the appointment
        - So that I can easily update an appointment

### Delete Appointments
- As a logged in user, I want to delete an appointment with a doctor
  - While on my profile page:
    - I can see the appointments and click a button that delete the appointment (after confirmation)
        - So that I can easily delete an appointment

## Insurance (CRUD)

### View Insurance
- As a logged in user, I want to view my insurance option
  - While on my profile page:
    - I can see the if I have insurance
        - So that I can easily see my insurance info or a default view saying "No insurance"

### Create Insurance
- As a logged in user, I want to create my insurance option
  - While on my profile page:
    - I can see the if I have insurance and click a button to go to the add insurance form
    - I can fill out the required information on the form and post my insurance information
        - So that I can easily store my insurance data

### Update Insurance
- As a logged in user, I want to update my insurance option
  - While on my profile page:
    - I can see the if I have insurance and click a button to go to the update insurance form
    - I can fill out the required information on the form and update my insurance information
        - So that I can easily update and store my insurance data

### Delete Insurance
- As a logged in user, I want to delete my insurance info
  - While on my profile page:
    - I can see my insurance and click a button that deletes the info (after confirmation)
        - So that I can easily delete insurance info
    const today = new Date()

## Categories (view only)

### Search and Find a Doctor based on specialty
- As any type of user I can find a doctor based on specialty
  - While on any page:
    - I can click a category that will show a list of doctors matching that search criteria

## TO BE COMPLETED AFTER MVP

## Search (view only)

### Search and Find a Doctor
- As any type of user I can find a doctor
  - While on any page:
    - I can add search criteria and find a list of doctors matching that search criteria

### Search and Find a Doctor based on location
- As any type of user I can find a doctor based on location
  - While on any page:
    - I can click a discovery page that will show a list of specialties and locations of doctors
    - I can click on a choice that will navigate me to a page showing a list of doctors matching my criteria

## VIEW DOCTORS (to be completed later)

## Doctors (CRU)
### View a doctor
- As any type of user, I can use the search or category features to find a doctor

### Create a Doctor with doctor privileges
- As a user (who is a doctor), I can create a doctor account granting me more privileges
  - I can navigate to the sign up form, enter required info, and create a doctor account
  - validations would include medical license number

- A user (who is a doctor) can do the following:
  1. Add medical notes
  2. Work with patients (including see all various info)
  3. Observe other doctors profile information (to allow for emergency contact)

### Update a doctor
- A user (who is a doctor) can update their profile info
  - I can click "edit profile" and enter new information into the profile fields and submit
   - Allows doctors to keep up to date info

### Remove a doctor (soft - delete)
- A user (who is a doctor) can delete their info (info remains on database)
  - I can click "delete profile" to remove the doctor from lists and access
    - (Soft delete in that the doctor no longer shows up but all underlying created ID data is available for compliance purposes)

## Medical Notes (CRU - Delete is visual but not db)

### View a Medical Note (Doctor required)
- A medical note is attached to the patient and updated by a doctor with description
- A doctor clicks on a patient link to view the notes on the profile

### Create a Medical Note (Doctor required)
- A medical note is attached to the patient and created by a doctor with description

### Update a Medical Note (Doctor required)
- A medical note is attached to the patient and updated by a doctor with description
- A medical note edit requires a reason for the edit

### Delete a Medical Note (Doctor required, soft delete - exists in DB)
- A medical note is attached to the patient and updated by a doctor with instructions
- A medical note deletion requires a reason for the delete and is soft deleted no longer present in the front-end but exists in the backend.

## Messages
### view a message
- As a logged in user, I can see a list of messages I've asked/received from various doctors on my profile page
- A logged in doctor, I can see a list of messages I've responded/received from various patients on my profile page
- A user that is not signed in, cannot see anything
  - While on the profile page: 
    - I can see the list (patient or doctor)

### post a message (patient view)
- As a logged in user, I can see a click a button on the profile page that takes me to a message form to message a doctor
  - After filling in the comment, the user can post the message to the specified doctor
    - So I can message my doctor at any time

### Update a message (patient view)
- A logged in user can update a message to a doctor
  - While on the profile page, I can click on the message to navigate me to the message update form
  - I can submit updates to my message and re-post to the doctor
    - So I can have accurate info when sending something to the doctor

### Delete a message (patient view)
- A logged in user can delete a message to a doctor
  - While on the profile page, I can click on a button to delete a message to a doctor

### post a message (doctor view)
- As a logged in doctor, I can see a click a button on the profile page that takes me to a message form to respond to a patient
  - After filling in the comment, the doctor can post the message to the specified patient
    - So I can message my patient at any time

### Update a message (doctor view)
- A logged in doctor can update a message to a patient
  - While on the profile page, I can click on the message to navigate me to the message update form
  - I can submit updates to my message and re-post to the patient
    - So I can have accurate info when sending something to the patient



