# Development notes
At a high level, the app follows the redux pattern using the ngrx library. As of this writing, the app does not use a back-end service. All data is stored in the ngrx store and does not persist between browser sessions. To create and use a service, write your own effects that respond to CRUD actions.

The shape of state is (approximately):
* patients
* appointments
* procedures
* biopsy reports
* pathology reports
* \<other data types\>

Each of the above bullet points corresponds to an entity collection. 

## Adding UI and state for a new data type, e.g., Appointments

### Appointment UI
Create container and presentation components for the UI: edit form and view.

Use the Angular Material library (material.angular.io) for the presentation components.

The edit form uses Angular FormBuilder to build the forms. The submit button emits the form value as an Appointment object, which is then used by the container component to dispatch an upsert action to the store.

The container also generates a new id (in the form of a uuid) for the appointment object if this represents a new appointment. Ideally this id generation should be done in a back-end service.

The store upserts the appointment and adds the appointment id to the list of appointment ids for the corresponding patient.

### Appointment State
The appointments slice of state includes a collection of appointment entities. 

There is a corresponding reducer that also includes selectors to get all appointments, appointment by id, and appointments given an input set of appointment ids. The latter selector is used to select all appointments for a patient by passing in as input the patients list of appointment ids.

The upsert appointment action triggers the reducer to update state. This action also triggers the patient reducer to update the patient's list of appointment ids if necessary.