# User notes
The demo app is at [https://dsurrao.github.io/oncdeckredux](https://dsurrao.github.io/oncdeckredux)

You can create and edit the following data:
* Patients
* Appointments
  * Surgical pathology report for a surgery appointment
  * Biopsy report for a biopsy appointment

## Disclaimers
* This app is a work-in-progress and has not been fully tested
* Form validation is incomplete
* Some data is pre-loaded for demo purposes. Data you create will not persist when you close the browser
* Your feedback is welcome!

# Development notes
At a high level, the app follows the redux pattern using the ngrx library. As of this writing, the app does not use a back end **service**. All data is stored in the ngrx **store** and does not persist between browser sessions. To create and use a service, write your own effects that respond to CRUD **actions**.

Suggestion: When creating a back end service, consider storing data to a FHIR server, e.g., the <a href="https://docs.microsoft.com/en-us/azure/healthcare-apis/fhir-paas-portal-quickstart" target="_blank">Azure API for FHIR</a>

## Technologies used
* <a href="https://angular.io/" target="_blank">Angular</a>
* Data store: <a href="https://ngrx.io/" target="_blank">ngrx</a>
* Async library: <a href="https://rxjs.dev/" target="_blank">rxjs</a>
* UI: <a href="https://material.angular.io/" target="_blank">Angular Material</a>
* Guidelines for data modeling (these are not strictly followed, they just serve as a source of ideas): http://hl7.org/fhir/

The shape of state is (approximately):
* patients
* appointments
* biopsy reports
* surgical pathology reports
* \<other data types to be added, e.g. chemotherapy\>

Each of the above slices of state corresponds to an entity collection. 

The patient entity contains the following member arrays that reference objects in the other collections:
* appointmentIds
* biopsyIds
* surgicalPathologyIds

Entities can also store references to each other, e.g., a procedure can reference a previously scheduled appointment using its member appointmentId, .e.g. a surgical pathology report references its appointment using appointmentId.

A patient can have one or more appointments. An appointment may be for a biopsy or surgery (currently). A biopsy will have a biopsy report once completed. A surgery will have a surgical pathology report. 

A surgical pathology report can also simply state that a procedure was not performed, providing a reason. Similarly for a biopsy report.

## Dev tips to add UI and state for a new data type, e.g., Appointments

### Appointment UI
Create **container** and **presentation** components for the UI: edit appointment form container/presentation components, and view appointment container/presentation components.

Use the Angular Material library (material.angular.io) for the presentation components.

The edit form uses Angular FormBuilder to build the forms. The submit button emits the form value as an Appointment object, which is then used by the container component to dispatch an upsert **action** to the **store**.

The container also generates a new id (in the form of a uuid) for the appointment object if this represents a new appointment. Ideally this id generation should be done in a back-end service.

The store upserts the appointment and adds the appointment id to the list of appointment ids for the corresponding patient.

### Appointment State
The appointments slice of **state** includes a collection of appointment entities. 

There is a corresponding **reducer** that also includes **selectors** to get all appointments, appointment by id, and appointments given an input set of appointment ids. The latter selector is used to select all appointments for a patient by passing in as input the patients list of appointment ids.

The upsert appointment action triggers the reducer to update state. This action also triggers the patient reducer to update the patient's list of appointment ids if necessary. After the reducers have been invoked, an **effect** listens for the action and redirects navigation back to a view that displays the updated data.

## To do
* Integrate with a back end service
  * Invoke service calls from effects.
  * See above suggestion to use Azure FHIR API.
* Authentication and authorization
  * Enable log in to an identity management system.
  * Use Angular route guards to protect against unauthorized access to pages
* Package app for mobile devices. Possible options:
  * Cordova
  * Progressive Web App (PWA)
  * Ionic Framework
* Make app HIPAA compliant.
