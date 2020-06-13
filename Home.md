# Development notes
At a high level, the app follows the redux pattern using the ngrx library. As of this writing, the app does not use a back-end service. All data is stored in the ngrx store and does not persist between browser sessions. To create and use a service, write your own effects that respond to CRUD actions.

The shape of state is (approximately):
* patients
* appointments
* procedures
* biopsy reports
* pathology reports
* \<other data types\>

## Adding state and UI for a new data type, e.g., Appointments
