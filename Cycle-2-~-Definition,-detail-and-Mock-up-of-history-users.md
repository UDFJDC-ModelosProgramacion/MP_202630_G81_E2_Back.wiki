# User Stories Definition: Shelter, Pet, Event, Vaccine

## Shelter

| ID | Name | Summary | Details | Reviews |
| :--- | :--- | :--- | :--- | :--- |
| **HU01** | Register a shelter | As a shelter administrator, I want to register my shelter with its name, city, NIT and location so that I can manage its pets and events from the platform. | Luna Sandoval | Andrés Ardila |
| **HU02** | View the list of shelters | As a visitor, I want to view the list of shelters and filter it by city and location so that I can find one close to me. | Luna Sandoval | Andrés Ardila |
| **HU03** | View shelter details | As an adopter, I want to view a shelter’s details, including its pets and events, so that I can get to know it before adopting or visiting. | Luna Sandoval | Andrés Ardila |
| **HU04** | Edit a shelter | As a shelter administrator, I want to edit my shelter’s name, city and location so that its information stays up to date. | Luna Sandoval | Andrés Ardila |
| **HU05** | Delete a shelter | As a shelter administrator, I want to delete a shelter that no longer operates so that it stops appearing on the platform. | Luna Sandoval | Andrés Ardila |

## Pet

| ID | Name | Summary | Details | Reviews |
| :--- | :--- | :--- | :--- | :--- |
| **HU06** | Register a pet | As a shelter administrator, I want to register a pet together with its arrival event so that it can be offered for adoption. | Luna Sandoval | Andrés Ardila |
| **HU07** | Search pets with advanced filters | As an adopter, I want to search for pets by species, age, size, required space, compatibility and activity level so that I can find the one that best fits my home. | Luna Sandoval | Andrés Ardila |
| **HU08** | View a pet’s profile | As an adopter, I want to view a pet’s full profile, including its shelter and vaccination record, so that I can decide whether I want to adopt it. | Luna Sandoval | Andrés Ardila |
| **HU09** | View my shelter’s pet inventory | As a shelter administrator, I want to see all the pets in my shelter so that I can manage them from a single place. | Luna Sandoval | Andrés Ardila |
| **HU10** | Edit a pet | As a shelter administrator, I want to edit a pet’s information so that its profile stays up to date. | Luna Sandoval | Andrés Ardila |
| **HU11** | Delete a pet | As a shelter administrator, I want to delete a pet registered by mistake so that it no longer appears on the platform. | Luna Sandoval | Andrés Ardila |

## Event

| ID | Name | Summary | Details | Reviews |
| :--- | :--- | :--- | :--- | :--- |
| **HU12** | Create a shelter event | As a shelter administrator, I want to create events such as adoption fairs, workshops or vaccination campaigns so that I can announce them to the community. | Luna Sandoval | Andrés Ardila |
| **HU13** | View the events calendar | As a visitor, I want to view the events calendar of all shelters and filter it by name and date so that I know which ones I can attend. | Luna Sandoval | Andrés Ardila |
| **HU14** | View a shelter’s events | As an adopter, I want to view the events of a specific shelter so that I can get to know its schedule of activities. | Luna Sandoval | Andrés Ardila |
| **HU15** | View event details | As a visitor, I want to view an event’s details, including its date, time, place and description, so that I can decide whether to attend. | Luna Sandoval | Andrés Ardila |
| **HU16** | Edit an event | As a shelter administrator, I want to edit an event so that I can correct or update its information. | Luna Sandoval | Andrés Ardila |
| **HU17** | Delete an event | As a shelter administrator, I want to delete an upcoming event that was cancelled so that it stops being shown in the calendar. | Luna Sandoval | Andrés Ardila |

## Vaccine

| ID | Name | Summary | Details | Reviews |
| :--- | :--- | :--- | :--- | :--- |
| **HU18** | View a pet’s vaccination record | As an adopter, I want to view a pet’s vaccines, including their status and next administration date, so that I know its preventive health. | Luna Sandoval | Andrés Ardila |
| **HU19** | Register a vaccine | As a veterinarian, I want to register a vaccine in a pet’s vaccination record so that its vaccination history stays up to date. | Luna Sandoval | Andrés Ardila |
| **HU20** | Edit a vaccine | As a veterinarian, I want to edit a vaccine so that I can update its booster date and status after a new administration. | Luna Sandoval | Andrés Ardila |
| **HU21** | Delete a vaccine | As a shelter administrator, I want to delete a vaccine registered by mistake so that I can correct the pet’s vaccination record. | Luna Sandoval | Andrés Ardila |
| **HU22** | View vaccines with filters | As a veterinarian, I want to view vaccines filtered by pet, vaccination record, status and name so that I can identify overdue boosters. | Luna Sandoval | Andrés Ardila |

---

# User Stories Detail and Mock up: Shelter, Pet, Event, Vaccine


**Detailed by:** Luna Sandoval  
**Reviewed by:** Andrés Ardila  

## Cross-cutting criteria

These criteria apply to every story. Each story references them as CT1 to CT4.

* **CT1. Backend errors:** 404 and 412 responses are shown with the message returned by the backend (`apierror.message`) in a visible alert. The form keeps what the user typed.
* **CT2. Screen states:** A loading indicator is shown while data is fetched. An empty list shows an explanatory message, because the backend answers 200 with an empty list rather than a message.
* **CT3. Role permissions:** Create, edit and delete actions are only shown to the roles authorized in each story. Every delete action asks for confirmation.
* **CT4. Forms:** Required fields are marked and validated on the client before submitting. The backend still validates. Dates are shown as a day, without time.

## Shelter

### HU01 – Register a shelter

* **Description:** As a shelter administrator, I want to register my shelter with its name, city, NIT and location so that I can manage its pets and events from the platform.
* **Acceptance criteria:**
  1. The form asks for name, city, NIT and location. All four are required and marked as such.
  2. The shelter is created with the authenticated user as the person responsible for its administration. The front sends the user's id in the users list, which the backend requires and does not return.
  3. If a field is missing, the backend responds 412 with "Name cannot be null or empty", "City cannot be null or empty", "Location cannot be null or empty" or "Nit cannot be null or empty", and the message appears next to the field.
  4. If the NIT is already used, "The nit is already registered for another shelter" is shown on the NIT field.
  5. If another shelter has the same name, city and location, "A shelter already exists with the same name, city and location" is shown.
  6. When created (201), a confirmation is shown and the user is redirected to the shelter detail (HU03).
  7. Only users with the shelter administrator role see the register option.
  8. Meets CT1 to CT4.
* **Mock ups:**
  1. Registration of a Shelter.
  <img width="1280" height="832" alt="Desktop - Screen - HU01 Registro de Usuario" src="https://github.com/user-attachments/assets/5532706b-9958-4aa8-80cb-1577d64a522a" />
  2. Confirmation of Registration
  <img width="1280" height="832" alt="Desktop - Screen - HU01 Registro de Refugio Exitoso" src="https://github.com/user-attachments/assets/db38eb52-b5ca-4c46-a5a9-066b421d4bcf" />
  3. Error in Registration
  <img width="1280" height="832" alt="Desktop - Screen - HU01 Registro de Refugio Denegado" src="https://github.com/user-attachments/assets/a9d0659c-300a-4f86-b362-737a4f18f90f" />


### HU02 – View the list of shelters

* **Description:** As a visitor, I want to view the list of shelters and filter it by city and location so that I can find one close to me.
* **Acceptance criteria:**
  1. The list shows each shelter's name, city and location.
  2. There are two optional filters, city and location, which can be combined. A shelter must meet every filter provided.
  3. The backend compares exact text ignoring case, not partial matches. The screen explains this with a help text.
  4. If there are no registered shelters, "There are no registered shelters yet" is shown. If the filters match none, "No shelters found with those filters" and a button to clear the filters are shown.
  5. Selecting a shelter opens its detail (HU03).
  6. Any role can view the list.
  7. Meets CT1 to CT4.
* **Mock ups:**
  1. List of shelters (without shelter registrations).
  <img width="1280" height="832" alt="Desktop - Screen - HU02 Sin refugios registrados" src="https://github.com/user-attachments/assets/4d010870-af2d-4520-a78a-b3955d9b70db" />
  2. List of Shelters
  <img width="1280" height="832" alt="Desktop - Screen - HU02 Lista de Refugios" src="https://github.com/user-attachments/assets/5899f0b6-53a3-446f-b2c9-0940e4c46305" />
  3. Selected Shelter specifications
  <img width="1280" height="832" alt="Desktop - Screen - HU03 Sin mascotas y sin eventos" src="https://github.com/user-attachments/assets/27595607-37c8-4ebd-9e81-7ecd681a3cca" />


### HU03 – View shelter details

* **Description:** As an adopter, I want to view a shelter's details, including its pets and events, so that I can get to know it before adopting or visiting.
* **Acceptance criteria:**
  1. The shelter's name, city, NIT and location are shown.
  2. The "Pets" section lists each pet's name, species, breed, age and size, with a link to its profile (HU08). The "Events" section lists each event's name, date, time and place, with a link to its detail (HU15).
  3. If the shelter has no pets or events, each section shows its own empty-list message.
  4. The front does not show adoptions, adopters, veterinarians, returns or requests, even if the response includes them, because they belong to other modules and roles.
  5. If the shelter does not exist (404), "Shelter not found" is shown with a link back to the list. If the id is not valid (412), "Shelter id is not valid" is shown.
  6. The shelter's administrator also sees the actions edit (HU04), delete (HU05), register pet (HU06) and create event (HU12).
  7. Meets CT1 to CT4.
* **Mock ups:**
  1. Shelter detail
  <img width="1280" height="832" alt="HU03 Detalle de refugio con datos@1x" src="https://github.com/user-attachments/assets/d0887c04-f72e-4ce2-8648-5d036035673b" />


### HU04 – Edit a shelter

* **Description:** As a shelter administrator, I want to edit my shelter's name, city and location so that its information stays up to date.
* **Acceptance criteria:**
  1. The form is prefilled with the name, city and location. The NIT is shown but disabled, because it cannot be modified.
  2. Name, city and location are required. If one is missing, the 412 "Name cannot be null or empty", "City cannot be null or empty" or "Location cannot be null or empty" is shown.
  3. If a different NIT were sent anyway, "The nit cannot be modified once the shelter has been created" is shown.
  4. If the change would leave two shelters with the same name, city and location, "A shelter already exists with the same name, city and location" is shown. The shelter being edited does not count as a duplicate.
  5. When saved (200), a confirmation and the updated data are shown. The shelter's pets, events and other relations are kept.
  6. If the shelter does not exist, the 404 "Shelter not found" is shown.
  7. Only the shelter administrator sees the edit option.
  8. Meets CT1 to CT4.
* **Mock ups:**
  1. Edit a Shelter
  <img width="1280" height="832" alt="HU04 Editar refugio@1x" src="https://github.com/user-attachments/assets/ce08c3d1-8452-4001-80ce-097c2c66dee8" />


### HU05 – Delete a shelter

* **Description:** As a shelter administrator, I want to delete a shelter that no longer operates so that it stops appearing on the platform.
* **Acceptance criteria:**
  1. Pressing delete opens a confirmation with the shelter's name that warns the action cannot be undone.
  2. If it is deleted (204), a confirmation is shown and the user returns to the list, which no longer includes the shelter.
  3. If it has pets under its care, "A shelter with pets currently under its care cannot be deleted" is shown, and the user is guided to delete the pets first (HU11).
  4. If it has active processes, "A shelter with active associated processes in progress cannot be deleted" is shown.
  5. If it has history, "A shelter with associated history cannot be deleted, in order to maintain traceability" is shown. Today any event, even a past one, counts as history, and past events cannot be deleted (HU17). For that reason a shelter that had past events cannot be deleted.
  6. If the shelter does not exist, "Shelter not found" is shown. If the id is not valid, "Shelter id is not valid" is shown.
  7. Only the shelter administrator sees the delete option.
  8. Meets CT1 to CT4.
* **Mock ups:**
  1. Delete Mock up
  <img width="1280" height="832" alt="HU05 HU11 HU17 HU21 Eliminar@1x" src="https://github.com/user-attachments/assets/434a946e-be64-4a8b-b2e0-7c8fe99b5e17" />


## Pet

### HU06 – Register a pet

* **Description:** As a shelter administrator, I want to register a pet together with its arrival event so that it can be offered for adoption.
* **Acceptance criteria:**
  1. The form asks for name, species, breed, age, sex, size, health status, admission date, compatibility with children, compatibility with other pets, activity level and required space. All are required.
  2. Description, temperament and specific needs are optional, because they may be unknown in a rescue. If they are left empty the pet is still created.
  3. Species, sex, size, activity level and required space are chosen from lists with fixed values, because the backend compares text. Compatibility with children and with other pets is chosen with yes or no.
  4. The pet is linked to the administrator's shelter (the front sends `shelter.id`). If the shelter is missing, "Pet must be associated with an existing shelter" is shown. If the shelter does not exist, the 404 "The shelter with the given id was not found" is shown.
  5. The admission date cannot be in the future. The date picker stops at today and, if a future date is sent, "Admission date cannot be a future date" is shown.
  6. The form requires at least one arrival event with date, type and description, for example a street rescue or a birth at the shelter, and allows adding more. Without an event, "A pet must be registered with at least one medical event describing its arrival at the shelter" is shown.
  7. If a required field is missing, the backend message (for example "Pet name cannot be null or empty", "Age cannot be null" or "Activity level cannot be null or empty") appears next to the field.
  8. If the shelter already has a pet with the same name, species and admission date, "A pet with the same shelter, name, species and admission date already exists" is shown.
  9. When created (201), a confirmation is shown and the pet's profile opens (HU08).
  10. Only the shelter administrator sees the register option.
  11. Meets CT1 to CT4.
* **Mock ups:**
  1. Register a pet
  <img width="1280" height="832" alt="HU06 Registro de mascota@1x" src="https://github.com/user-attachments/assets/e12eb234-8d0e-4515-b32d-b9bcb70860ba" />

### HU07 – Search pets with advanced filters

* **Description:** As an adopter, I want to search for pets by species, age, size, required space, compatibility and activity level so that I can find the one that best fits my home.
* **Acceptance criteria:**
  1. There are seven optional filters: species, age, size, required space, compatibility with children, compatibility with other pets and activity level. Without filters, all pets are shown.
  2. Filters can be combined and the pet must meet all of them. If none matches, "No pets found with those filters" and a button to clear them are shown.
  3. Age is filtered by exact value, not by ranges. The other filters compare exact text ignoring case, so they are chosen from lists with fixed values.
  4. The compatibility filters have three options: yes, no and any. With "any" the front does not send that parameter.
  5. Each result shows name, species, breed, age, size, compatibilities and the shelter with its city. Selecting it opens its profile (HU08).
  6. If there are no registered pets, "There are no registered pets yet" is shown.
  7. Filtering by availability for adoption is pending until the backend exposes that data.
  8. Visitors and adopters can use it.
  9. Meets CT1 to CT4.
* **Mock ups:**
  1. Pet Search (advanced)
  <img width="1280" height="832" alt="HU07 Búsqueda de mascotas@1x" src="https://github.com/user-attachments/assets/892d41d7-7720-4056-bc8c-c8fc004c6a3e" />

### HU08 – View a pet's profile

* **Description:** As an adopter, I want to view a pet's full profile, including its shelter and vaccination record, so that I can decide whether I want to adopt it.
* **Acceptance criteria:**
  1. Name, species, breed, age, sex, size, health status, admission date, compatibility with children and with other pets, activity level and required space are shown.
  2. Description, temperament and specific needs are shown if they exist. If they are empty, "Not registered" is shown and the page does not break.
  3. The pet's shelter is shown with name and city, with a link to its detail (HU03).
  4. The vaccination record is shown with its vaccines (HU18). If the pet has no record, "This pet does not have a vaccination record yet" is shown.
  5. The page reserves sections for photos, medical events and reviews, which are implemented in the stories of their own modules. This story only defines where they go.
  6. If the pet does not exist, the 404 "The pet with the given id was not found" is shown. If the id is not valid, "Pet id is not valid" is shown.
  7. The shelter's administrator also sees the actions edit (HU10) and delete (HU11).
  8. Meets CT1 to CT4.
* **Mock ups:**
  1. Pet Detail
  <img width="1280" height="832" alt="HU08 Perfil de mascota@1x" src="https://github.com/user-attachments/assets/18d917bb-f1db-42a6-9710-439e43e6dc72" />

### HU09 – View my shelter's pet inventory

* **Description:** As a shelter administrator, I want to see all the pets in my shelter so that I can manage them from a single place.
* **Acceptance criteria:**
  1. Only the pets of the administrator's shelter are listed, taken from the shelter's detail. Each row shows name, species, breed, age and size.
  2. The total number of pets in the shelter is shown.
  3. Each row offers view profile (HU08), edit (HU10) and delete (HU11).
  4. If the shelter has no pets, "Your shelter has no registered pets yet" is shown with a button to register one (HU06).
  5. The screen needs to know which shelter belongs to the administrator from the authenticated user.
  6. Only the shelter administrator can access this view.
  7. Meets CT1 to CT4.
* **Mock ups:**
  1. Pet inventory
  <img width="1280" height="832" alt="HU09 Inventario de mascotas@1x" src="https://github.com/user-attachments/assets/792c0d0a-3d70-4f96-9851-cb0ab2dc8f19" />

### HU10 – Edit a pet

* **Description:** As a shelter administrator, I want to edit a pet's information so that its profile stays up to date.
* **Acceptance criteria:**
  1. The form is prefilled with the pet's current data. The required fields are the same as in HU06.
  2. The admission date is shown but disabled. If another one were sent, "Admission date cannot be modified" is shown.
  3. Description, temperament and specific needs can be emptied.
  4. If a required field is missing, the backend message is shown next to the field, for example "Pet name cannot be null or empty".
  5. If the change would leave two pets with the same shelter, name, species and admission date, "A pet with the same shelter, name, species and admission date already exists" is shown.
  6. When saved (200), a confirmation and the updated profile are shown. Photos, medical events, vaccination record, requests, adoptions and reviews are kept.
  7. If the pet does not exist, "The pet with the given id was not found" is shown. If the id is not valid, "Pet id is not valid" is shown.
  8. Only the shelter administrator sees the edit option.
  9. Meets CT1 to CT4.
* **Mock ups:**
  1. Edit a Pet
  <img width="1280" height="832" alt="HU10 Editar mascota@1x" src="https://github.com/user-attachments/assets/dd10e853-2cf0-441f-b266-59e875308a4b" />

### HU11 – Delete a pet

* **Description:** As a shelter administrator, I want to delete a pet registered by mistake so that it no longer appears on the platform.
* **Acceptance criteria:**
  1. Pressing delete opens a confirmation with the pet's name that warns the action cannot be undone.
  2. If it is deleted (204), a confirmation is shown and the user returns to the inventory or list, which no longer includes the pet.
  3. If it has an active adoption or trial cohabitation, "A pet with an active adoption or trial cohabitation cannot be deleted" is shown.
  4. If it has history, "A pet with associated history cannot be deleted" is shown. History means more than one medical event, registered vaccines, adoptions or returns. For that reason only recently registered pets, with a single arrival event, can be deleted.
  5. If the pet does not exist, "The pet with the given id was not found" is shown. If the id is not valid, "Pet id is not valid" is shown.
  6. Only the shelter administrator sees the delete option.
  7. Meets CT1 to CT4.
* **Mock ups:**
  1. Delete Mock up
  <img width="1280" height="832" alt="HU05 HU11 HU17 HU21 Eliminar@1x" src="https://github.com/user-attachments/assets/434a946e-be64-4a8b-b2e0-7c8fe99b5e17" />

## Event

### HU12 – Create a shelter event

* **Description:** As a shelter administrator, I want to create events such as adoption fairs, workshops or vaccination campaigns so that I can announce them to the community.
* **Acceptance criteria:**
  1. The form asks for name, date, time, description and location, all required. The type is optional.
  2. The date cannot be earlier than today. The date picker does not allow past days but does allow today. If a past date is sent, "Event date cannot be earlier than the current date" is shown.
  3. The time is entered in HH:mm format.
  4. If a required field is missing, the backend message is shown next to the field: "Name cannot be null or empty", "Date cannot be null", "Time cannot be null or empty", "Description cannot be null or empty" or "Location cannot be null or empty".
  5. If the same shelter already has an event with the same name, location and date (ignoring case), "An event already exists for this shelter with the same name, location and date" is shown. The same event in another shelter is allowed.
  6. If the shelter does not exist, the 404 "Shelter not found" is shown. If the id is not valid, "Shelter id is not valid" is shown.
  7. When created (201), a confirmation is shown and the event appears in the shelter's agenda (HU14) and in the general calendar (HU13).
  8. Only the shelter administrator sees the create option.
  9. Meets CT1 to CT4.
* **Mock ups:**
  1. Create a Calendar
  <img width="1280" height="832" alt="HU12 y HU16 Formulario de evento@1x" src="https://github.com/user-attachments/assets/32c077cc-3998-4a0e-a870-8ac29968b93a" />

### HU13 – View the events calendar

* **Description:** As a visitor, I want to view the events calendar of all shelters and filter it by name and date so that I know which ones I can attend.
* **Acceptance criteria:**
  1. The events of all shelters are shown, with name, type, date, time, location and the shelter with its city.
  2. There are two optional filters, name and date, which can be combined. An event must meet every filter provided.
  3. The name is compared as exact text ignoring case, and the date by exact day.
  4. The backend neither sorts events nor excludes past ones. The front sorts them by date, tells upcoming events apart from past ones and shows the upcoming ones first.
  5. It can be viewed as a list and as a monthly calendar.
  6. If there are no events or the filters match none, a message and a button to clear the filters are shown.
  7. Selecting an event opens its detail (HU15).
  8. Any role can view the calendar.
  9. Meets CT1 to CT4.
* **Mock ups:**
  1. Events Calendar
  <img width="1280" height="832" alt="HU13 Calendario de eventos@1x" src="https://github.com/user-attachments/assets/20514682-a937-48a2-aa5d-61b5c2b97bea" />

### HU14 – View a shelter's events

* **Description:** As an adopter, I want to view the events of a specific shelter so that I can get to know its schedule of activities.
* **Acceptance criteria:**
  1. The shelter's events are listed with name, type, date, time and location, sorted by date, with upcoming ones first and past ones set apart.
  2. If the shelter has no events, "This shelter has no registered events" is shown.
  3. If the shelter does not exist, the 404 "Shelter not found" is shown. If the id is not valid, "Shelter id is not valid" is shown.
  4. Selecting an event opens its detail (HU15).
  5. The shelter's administrator also sees the actions create (HU12), edit (HU16) and delete (HU17).
  6. Any role can view the list.
  7. Meets CT1 to CT4.
* **Mock ups:**
  1. List of Shelter's event
  <img width="1280" height="832" alt="HU14 Eventos de un refugio@1x (1)" src="https://github.com/user-attachments/assets/19f92f5c-9d19-4ee2-9fd1-98be80a67469" />

### HU15 – View event details

* **Description:** As a visitor, I want to view an event's details, including its date, time, place and description, so that I can decide whether to attend.
* **Acceptance criteria:**
  1. Name, type, date, time, description, location and the organizing shelter are shown, with a link to its detail (HU03). If the event has no type, that item is not shown.
  2. If the event's date has already passed, an "Event finished" label is shown.
  3. If the user arrives from a shelter, the backend validates that the event belongs to it. If it does not, "The event is not associated with the shelter" is shown.
  4. If the event does not exist, the 404 "Event not found" is shown. If the id is not valid, "Event id is not valid" is shown.
  5. The shelter's administrator also sees the actions edit (HU16) and delete (HU17). Delete is disabled if the event has already passed.
  6. Any role can view the detail.
  7. Meets CT1 to CT4.
* **Mock ups:**
  1. Event details
  <img width="1280" height="832" alt="HU15 Detalle de evento@1x" src="https://github.com/user-attachments/assets/19beaf3d-b333-456d-b5f9-6ceb7efdde43" />

### HU16 – Edit an event

* **Description:** As a shelter administrator, I want to edit an event so that I can correct or update its information.
* **Acceptance criteria:**
  1. The form is prefilled with the current data. The required fields are the same as in HU12. The type is optional.
  2. The date cannot be earlier than today. If a past date is sent, "Event date cannot be earlier than the current date" is shown. For that reason an event that has already passed can only be edited by giving it a future date, and the form says so.
  3. If a required field is missing, the backend message is shown next to the field, for example "Name cannot be null or empty".
  4. If the change would leave two events of the shelter with the same name, location and date, "An event already exists for this shelter with the same name, location and date" is shown. The event being edited does not count as a duplicate.
  5. The event keeps belonging to the same shelter, which cannot be changed.
  6. When saved (200), a confirmation and the updated event are shown.
  7. If the event or the shelter does not exist, "Event not found" or "Shelter not found" is shown. If the event does not belong to the shelter, "The event is not associated with the shelter" is shown.
  8. Only the shelter administrator sees the edit option.
  9. Meets CT1 to CT4.
* **Mock ups:**
  1. Edit event
  <img width="1280" height="832" alt="HU12 y HU16 Formulario de evento@1x (1)" src="https://github.com/user-attachments/assets/18794439-9230-4917-b813-034f32fbd3b5" />

### HU17 – Delete an event

* **Description:** As a shelter administrator, I want to delete an upcoming event that was cancelled so that it stops being shown in the calendar.
* **Acceptance criteria:**
  1. Pressing delete opens a confirmation with the event's name and date that warns the action cannot be undone.
  2. If it is deleted (204), a confirmation is shown and the event disappears from the shelter's agenda and the general calendar.
  3. An event whose date has already passed cannot be deleted. The front disables the action and, if the backend rejects it, shows "An event whose date has already passed cannot be deleted, in order to preserve the shelter's activity history".
  4. If the event or the shelter does not exist, "Event not found" or "Shelter not found" is shown. If the ids are not valid, "Event id is not valid" or "Shelter id is not valid" is shown. If the event does not belong to the shelter, "The event is not associated with the shelter" is shown.
  5. Only the shelter administrator sees the delete option.
  6. Meets CT1 to CT4.
* **Mock ups:**
  1. Delete Mock up
  <img width="1280" height="832" alt="HU05 HU11 HU17 HU21 Eliminar@1x" src="https://github.com/user-attachments/assets/434a946e-be64-4a8b-b2e0-7c8fe99b5e17" />

## Vaccine

### HU18 – View a pet's vaccination record

* **Description:** As an adopter, I want to view a pet's vaccines, including their status and next administration date, so that I know its preventive health.
* **Acceptance criteria:**
  1. From the pet's profile (HU08), the vaccines in its record are listed, sorted by administration date. Each one shows name, administration date, next administration and status.
  2. The status is shown with text and not only color: "Valid" when true and "Expired" when false. The backend recalculates it when queried, so a vaccine whose next administration has already passed arrives as expired.
  3. If the vaccine has no next administration, "No booster required" is shown.
  4. If the pet has no record, "This pet does not have a vaccination record yet" is shown. If the record has no vaccines, "No vaccines registered" is shown.
  5. Selecting a vaccine shows its detail. If it does not exist, the 404 "Vaccine not found" is shown. If it does not belong to the record, "The vaccine is not associated with the vaccination record" is shown.
  6. If the record does not exist, the 404 "Vaccination record not found" is shown. If the id is not valid, "Vaccination record id is not valid" is shown.
  7. Any role can view the record.
  8. Meets CT1 to CT4.
* **Mock ups:**
  1. Vaccination Record
  <img width="1280" height="832" alt="HU18 Carné de vacunación@1x (1)" src="https://github.com/user-attachments/assets/7f5b6e85-ad63-410b-aa23-5ca70e65800c" />

### HU19 – Register a vaccine

* **Description:** As a veterinarian, I want to register a vaccine in a pet's vaccination record so that its vaccination history stays up to date.
* **Acceptance criteria:**
  1. From the pet's record, the form asks for name, administration date and status, all required, and next administration, which is optional. The status is explicitly initialized and defaults to "Valid".
  2. The administration date cannot be in the future. The date picker stops at today and, if a future date is sent, "Administration date cannot be a future date" is shown.
  3. The next administration must be later than the administration date. If it is not, "Next administration must be a date later than administration date" is shown.
  4. If a required field is missing, the backend message is shown next to the field: "Name cannot be null or empty", "Administration date cannot be null" or "Status must be explicitly initialized".
  5. If the record already has a vaccine with the same name (ignoring case) and the same administration date, "This vaccination record already has a vaccine with the same name and administration date" is shown.
  6. If it is registered with a next administration that has already passed, the vaccine is created and appears as "Expired" when queried.
  7. If the pet has no record, the register button is not shown, because the record is created in another module. If the record does not exist, the 404 "Vaccination record not found" is shown.
  8. When created (201), a confirmation is shown and the vaccine appears in the record.
  9. Only the veterinarian sees the register option.
  10. Meets CT1 to CT4.
* **Mock ups:**
  1. Register a vaccine
  <img width="1280" height="832" alt="HU19 y HU20 Modal de vacuna@1x" src="https://github.com/user-attachments/assets/e021b6d2-53d8-44de-99ac-6068d2f48573" />

### HU20 – Edit a vaccine

* **Description:** As a veterinarian, I want to edit a vaccine so that I can update its booster date and status after a new administration.
* **Acceptance criteria:**
  1. The form is prefilled. The name, next administration and status can be edited. The administration date is shown but disabled.
  2. Name and status are required. If they are missing, "Name cannot be null or empty" or "Status cannot be null" is shown.
  3. If another administration date were sent, "Administration date cannot be modified once the vaccine has been created" is shown. The form explains that, if the date was a mistake, the vaccine must be deleted and registered again.
  4. The next administration must remain later than the administration date. If it is not, "Next administration must remain later than administration date" is shown. It can also be left empty.
  5. If a next administration that has already passed is saved with the status "Valid", the backend leaves it as expired. The front shows the status the backend returns.
  6. When saved (200), a confirmation and the updated vaccine are shown. Its record and its administration date do not change.
  7. If the vaccine or the record does not exist, "Vaccine not found" or "Vaccination record not found" is shown. If the vaccine does not belong to the record, "The vaccine is not associated with the vaccination record" is shown.
  8. Only the veterinarian sees the edit option.
  9. Meets CT1 to CT4.
* **Mock ups:**
  1. Edit vaccine
  <img width="1280" height="832" alt="HU19 y HU20 Modal de vacuna@1x (4)" src="https://github.com/user-attachments/assets/736f65d0-92f5-4996-be91-ea19b2169099" />

### HU21 – Delete a vaccine

* **Description:** As a shelter administrator, I want to delete a vaccine registered by mistake so that I can correct the pet's vaccination record.
* **Acceptance criteria:**
  1. Pressing delete opens a confirmation with the vaccine's name and administration date that warns the action cannot be undone.
  2. If it is deleted (204), a confirmation is shown and the vaccine disappears from the record.
  3. If the pet has already been adopted, with a finalized adoption, "A vaccine that is part of the medical history of an already adopted pet cannot be deleted" is shown.
  4. If the vaccine or the record does not exist, "Vaccine not found" or "Vaccination record not found" is shown. If the ids are not valid, "Vaccine id is not valid" or "Vaccination record id is not valid" is shown. If the vaccine does not belong to the record, "The vaccine is not associated with the vaccination record" is shown.
  5. Only the shelter administrator sees the delete option.
  6. Meets CT1 to CT4.
* **Mock ups:**
  1. Delete Mock up
  <img width="1280" height="832" alt="HU05 HU11 HU17 HU21 Eliminar@1x" src="https://github.com/user-attachments/assets/434a946e-be64-4a8b-b2e0-7c8fe99b5e17" />

### HU22 – View vaccines with filters

* **Description:** As a veterinarian, I want to view vaccines filtered by pet, vaccination record, status and name so that I can identify overdue boosters.
* **Acceptance criteria:**
  1. The view has four optional filters: pet, vaccination record, status (valid, expired or all) and name. They can be combined and the vaccine must meet all of them.
  2. Each result shows name, administration date, next administration, status and the record it belongs to.
  3. Filtering by the "Expired" status shows the overdue boosters. The backend recalculates the status before filtering.
  4. The name is compared as exact text ignoring case.
  5. If no vaccine matches, "No vaccines found with those filters" and a button to clear them are shown. A pet without a record returns an empty list, not an error.
  6. If the pet does not exist, the 404 "Pet not found" is shown. If the record does not exist, "Vaccination record not found" is shown. If the ids are not valid, "Pet id is not valid" or "Vaccination record id is not valid" is shown.
  7. The veterinarian and the shelter administrator can use this view.
  8. Meets CT1 to CT4.
* **Mock ups:**
  1. View of vaccine advanced search
  <img width="1280" height="832" alt="HU22 Vacunas con filtros@1x" src="https://github.com/user-attachments/assets/d1175f8e-7543-4e4f-a1b1-5e15b6b3e814" />


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>User Stories Definition: MedicalEvent, TrialCohabitationRequest, Adoption</h1>
<blockquote>

</blockquote>
<h2>MedicalEvent</h2>

ID | Name | Summary | Details | Reviews
-- | -- | -- | -- | --
HU23 | Register a medical event | As a veterinarian, I want to register a medical event in a pet's history so that its health history stays up to date. | Isabella Nossa | (pending)
HU24 | View a pet's medical history | As an adopter, I want to view a pet's medical history so that I know its health background before adopting. | Isabella Nossa | (pending)
HU25 | View medical event details | As a veterinarian, I want to view the full details of a medical event so that I can review what was done. | Isabella Nossa | (pending)
HU26 | Edit a medical event | As a veterinarian, I want to edit a medical event so that I can correct or complete its information. | Isabella Nossa | (pending)
HU27 | Delete a medical event | As a shelter administrator, I want to delete a medical event registered by mistake so that the pet's history is correct. | Isabella Nossa | (pending)
HU28 | View medical events with filters | As a veterinarian, I want to filter medical events by pet, type and date so that I can find a specific event quickly. | Isabella Nossa | (pending)


<hr>
<h1>User Stories Detail: MedicalEvent, TrialCohabitationRequest, Adoption</h1>
<p><strong>Detailed by:</strong> Isabella Nossa<br>
<strong>Reviewed by:</strong> (pending)</p>
<h2>Cross-cutting criteria</h2>
<p>These criteria are the same as in the previous document and apply to every story. Each story references them as CT1 to CT4.</p>
<ul>
<li><strong>CT1. Backend errors:</strong> 404 and 412 responses are shown with the message returned by the backend (<code>apierror.message</code>) in a visible alert. The form keeps what the user typed.</li>
<li><strong>CT2. Screen states:</strong> A loading indicator is shown while data is fetched. An empty list shows an explanatory message, because the backend answers 200 with an empty list rather than a message.</li>
<li><strong>CT3. Role permissions:</strong> Create, edit and delete actions are only shown to the roles authorized in each story. Every delete action asks for confirmation.</li>
<li><strong>CT4. Forms:</strong> Required fields are marked and validated on the client before submitting. The backend still validates. Dates are shown as a day, without time.</li>
</ul>
<h2>MedicalEvent</h2>
<h3>HU23 – Register a medical event</h3>
<ul>
<li><strong>Description:</strong> As a veterinarian, I want to register a medical event in a pet's history so that its health history stays up to date.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>The form asks for date, type and description, all required and marked as such. The type is chosen from a list with fixed values (for example rescue, birth at the shelter, checkup, surgery, treatment, other).</li>
<li>The event is linked to the pet from its profile (the front sends <code>pet.id</code>). If the pet does not exist, the 404 "The pet with the given id was not found" is shown.</li>
<li>The event date cannot be in the future. The date picker stops at today and, if a future date is sent, "Event date cannot be a future date" is shown.</li>
<li>If the backend rejects the date for any other reason, its message is shown next to the field.</li>
<li>If a required field is missing, the backend message (for example "Date cannot be null", "Type cannot be null or empty" or "Description cannot be null or empty") appears next to the field.</li>
<li>If the pet already has an event with the same type, date and description (ignoring case), "This pet already has a medical event with the same type, date and description" is shown.</li>
<li>When created (201), a confirmation is shown and the event appears in the pet's medical history (HU24).</li>
<li>Only the veterinarian sees the register option.</li>
<li>Meets CT1 to CT4.</li>
</ol>
</li>
<li><strong>Mock ups:</strong>
<ol>
<li>Registration of a medical event.</li>
<img width="698" height="392" alt="image" src="https://github.com/user-attachments/assets/210c7cf4-1a15-4de2-a4a9-c5fb267f7982" />

<li>Confirmation of registration.</li>
<img width="697" height="386" alt="image" src="https://github.com/user-attachments/assets/8923b05b-9dde-4cf1-85d3-1af2356fd773" />

<li>Error in registration.</li>
<img width="690" height="380" alt="image" src="https://github.com/user-attachments/assets/41478a8d-7cf0-47a6-ab35-fce046b20fc0" />

</ol>
</li>
</ul>
<h3>HU24 – View a pet's medical history</h3>
<ul>
<li><strong>Description:</strong> As an adopter, I want to view a pet's medical history so that I know its health background before adopting.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>From the pet's profile (HU08), the events are listed sorted by date, most recent first. Each one shows date, type and a short description.</li>
<li>Selecting an event opens its detail (HU25).</li>
<li>If the pet has no events, "This pet has no registered medical events" is shown. Since a pet is always registered with an arrival event (HU06), this state is only expected with legacy data.</li>
<li>If the pet does not exist, the 404 "The pet with the given id was not found" is shown. If the id is not valid, "Pet id is not valid" is shown.</li>
<li>The veterinarian also sees the register action (HU23) and the edit action (HU26). The shelter administrator also sees the delete action (HU27).</li>
<li>Any role can view the history.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Medical events shown</li>
<img width="705" height="397" alt="image" src="https://github.com/user-attachments/assets/b86243c3-aabf-42e5-a019-f90b2b6e402c" />

<li>No events registered</li>
<img width="696" height="386" alt="image" src="https://github.com/user-attachments/assets/94a7e7a8-76f3-4b28-a0cc-e98b332b5e04" />

<li>Veterinarian's view</li>
<img width="697" height="394" alt="image" src="https://github.com/user-attachments/assets/b9c1e5d4-e2a8-4d47-86e5-daee2179882e" />

</li>
</ul>
<h3>HU25 – View medical event details</h3>
<ul>
<li><strong>Description:</strong> As a veterinarian, I want to view the full details of a medical event so that I can review what was done.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>Date, type, full description and the pet it belongs to are shown, with a link to the pet's profile (HU08).</li>
<li>If the event does not exist, the 404 "Medical event not found" is shown. If the id is not valid, "Medical event id is not valid" is shown.</li>
<li>If the user arrives from a pet's history, the backend validates that the event belongs to it. If it does not, "The medical event is not associated with the pet" is shown.</li>
<li>The veterinarian also sees the edit action (HU26) and the shelter administrator the delete action (HU27).</li>
<li>Any role can view the detail.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Event's view.</li>
<img width="703" height="392" alt="image" src="https://github.com/user-attachments/assets/df811e2d-7c43-4819-bdd5-f730bff1658c" />

<li>Shelter's view.</li>
<img width="705" height="393" alt="image" src="https://github.com/user-attachments/assets/fa8af759-fe27-4876-a5da-02221d21fc74" />

</li>
</ul>
<h3>HU26 – Edit a medical event</h3>
<ul>
<li><strong>Description:</strong> As a veterinarian, I want to edit a medical event so that I can correct or complete its information.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>The form is prefilled with the current data. Type and description can be edited. The date is shown but disabled.</li>
<li>Type and description are required. If one is missing, "Type cannot be null or empty" or "Description cannot be null or empty" is shown next to the field.</li>
<li>If another date were sent anyway, "Event date cannot be modified once the event has been created" is shown. The form explains that, if the date was a mistake, the event must be deleted and registered again.</li>
<li>If the change would leave two events of the pet with the same type, date and description, "This pet already has a medical event with the same type, date and description" is shown. The event being edited does not count as a duplicate.</li>
<li>The event keeps belonging to the same pet, which cannot be changed.</li>
<li>When saved (200), a confirmation and the updated event are shown.</li>
<li>If the event or the pet does not exist, "Medical event not found" or "The pet with the given id was not found" is shown. If the event does not belong to the pet, "The medical event is not associated with the pet" is shown.</li>
<li>Only the veterinarian sees the edit option.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Edit a medical event.</li>
<img width="701" height="387" alt="image" src="https://github.com/user-attachments/assets/94bae881-53a9-4912-8d6c-e7a5cf24550b" />

<li>Error in the edition</li>
<img width="696" height="389" alt="image" src="https://github.com/user-attachments/assets/b3e02f18-5a67-4de1-8388-25c1022487e4" />

<li>Edit succeed</li>
<img width="696" height="387" alt="image" src="https://github.com/user-attachments/assets/b36a244f-1810-4375-bc2f-ae124f2a78d2" />


</li>
</ul>
<h3>HU27 – Delete a medical event</h3>
<ul>
<li><strong>Description:</strong> As a shelter administrator, I want to delete a medical event registered by mistake so that the pet's history is correct.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>Pressing delete opens a confirmation with the event's type and date that warns the action cannot be undone.</li>
<li>If it is deleted (204), a confirmation is shown and the event disappears from the pet's history.</li>
<li>The only medical event of a pet, which describes its arrival at the shelter, cannot be deleted. The front disables the action and, if the backend rejects it, shows "A pet must keep at least one medical event describing its arrival at the shelter".</li>
<li>If the pet has already been adopted, with a finalized adoption, "A medical event that is part of the history of an already adopted pet cannot be deleted" is shown.</li>
<li>If the event or the pet does not exist, "Medical event not found" or "The pet with the given id was not found" is shown. If the ids are not valid, "Medical event id is not valid" or "Pet id is not valid" is shown. If the event does not belong to the pet, "The medical event is not associated with the pet" is shown.</li>
<li>Only the shelter administrator sees the delete option.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Delete confirmation</li>
<img width="700" height="386" alt="image" src="https://github.com/user-attachments/assets/4e437f5d-fc23-4312-8419-67a883ee2284" />

<li>Succesfully deleted</li>
<img width="699" height="393" alt="image" src="https://github.com/user-attachments/assets/9a42550b-9cbb-4173-8546-9aaa9677ef63" />

</li>
</ul>
<h3>HU28 – View medical events with filters</h3>
<ul>
<li><strong>Description:</strong> As a veterinarian, I want to filter medical events by pet, type and date so that I can find a specific event quickly.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>The view has three optional filters: pet, type and date. They can be combined and the event must meet all of them.</li>
<li>The type is chosen from a list with fixed values and compared as exact text ignoring case. The date is compared by exact day.</li>
<li>Each result shows date, type, a short description and the pet with its shelter.</li>
<li>If no event matches, "No medical events found with those filters" and a button to clear them are shown. If there are no registered events, "There are no registered medical events yet" is shown.</li>
<li>If the pet does not exist, the 404 "The pet with the given id was not found" is shown. If the id is not valid, "Pet id is not valid" is shown.</li>
<li>Selecting an event opens its detail (HU25).</li>
<li>The veterinarian and the shelter administrator can use this view.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Filter's view</li>
<img width="700" height="395" alt="image" src="https://github.com/user-attachments/assets/720791d0-68c3-4c02-885a-187ab62003f3" />

<li>Empty results</li>
<img width="699" height="392" alt="image" src="https://github.com/user-attachments/assets/6c590d01-0cec-48d6-baa7-8abcc017e83b" />

</li>
</ul>
<h2>TrialCohabitationRequest</h2>
<h3>HU29 – Submit a trial cohabitation request</h3>
<ul>
<li><strong>Description:</strong> As an adopter, I want to request a trial cohabitation with a pet so that I can check our compatibility before adopting.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>From the pet's profile (HU08), the form asks for the proposed start date and the duration of the trial in days, both required. A message to the shelter is optional.</li>
<li>The request is created with the authenticated adopter and the selected pet (the front sends <code>adopter.id</code> and <code>pet.id</code>). It is created with the status "Pending".</li>
<li>The start date cannot be earlier than today. The date picker does not allow past days but does allow today. If a past date is sent, "Start date cannot be earlier than the current date" is shown.</li>
<li>The duration must be greater than zero and within the allowed maximum. If not, "Duration must be greater than zero" or the backend's maximum message is shown next to the field.</li>
<li>If a required field is missing, the backend message (for example "Start date cannot be null" or "Duration cannot be null") appears next to the field.</li>
<li>If the adopter already has a pending or active request for the same pet, "The adopter already has an open trial cohabitation request for this pet" is shown.</li>
<li>If the pet already has an active adoption or an active trial cohabitation, "A pet with an active adoption or trial cohabitation cannot receive a new request" is shown. The register option is not shown for those pets.</li>
<li>If the adopter or the pet does not exist, the 404 "Adopter not found" or "The pet with the given id was not found" is shown.</li>
<li>When created (201), a confirmation is shown and the user is redirected to the request detail (HU32).</li>
<li>Only the adopter sees the register option.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Submit a trial cohabitation request</li>
<img width="693" height="391" alt="image" src="https://github.com/user-attachments/assets/88cf3d0c-0ca1-495c-b4bc-782cee02fd61" />

<li>Error message</li>
<img width="700" height="393" alt="image" src="https://github.com/user-attachments/assets/c2966c08-3288-4661-81d4-7eac9b700964" />

<li>Request completed</li>
<img width="696" height="390" alt="image" src="https://github.com/user-attachments/assets/0f173838-8dc8-4f5c-9af4-126c57c26678" />

</li>
</ul>
<h3>HU30 – View my trial cohabitation requests</h3>
<ul>
<li><strong>Description:</strong> As an adopter, I want to see my trial cohabitation requests and their status so that I can follow up on them.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>Only the requests of the authenticated adopter are listed. Each one shows the pet's name, the shelter, the proposed start date, the duration and the status.</li>
<li>The status is shown with text and not only color: "Pending", "Approved", "Rejected" or "Cancelled".</li>
<li>The list is sorted by creation date, most recent first. An optional status filter is available.</li>
<li>If the adopter has no requests, "You have not submitted any trial cohabitation requests yet" is shown, with a link to search pets (HU07). If the filter matches none, "No requests found with that status" and a button to clear it are shown.</li>
<li>Selecting a request opens its detail (HU32).</li>
<li>If the adopter does not exist, the 404 "Adopter not found" is shown.</li>
<li>Only the adopter can access this view.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Request's view</li>
<img width="698" height="394" alt="image" src="https://github.com/user-attachments/assets/5d5b9895-d7bb-485c-ba74-f0ec1a840333" />

<li>Empty view</li>
<img width="698" height="391" alt="image" src="https://github.com/user-attachments/assets/f1e5dbe8-7324-46d0-b549-e6e49576e7a2" />

</li>
</ul>
<h3>HU31 – View the requests received by my shelter</h3>
<ul>
<li><strong>Description:</strong> As a shelter administrator, I want to see the trial cohabitation requests for my shelter's pets, filtered by status and pet, so that I can manage them.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>Only the requests for pets of the administrator's shelter are listed. Each one shows the adopter, the pet, the proposed start date, the duration and the status.</li>
<li>There are two optional filters, status (pending, approved, rejected, cancelled or all) and pet, which can be combined. A request must meet every filter provided.</li>
<li>Pending requests are shown first, then the rest sorted by creation date.</li>
<li>If the shelter has received no requests, "Your shelter has not received any trial cohabitation requests yet" is shown. If the filters match none, "No requests found with those filters" and a button to clear them are shown.</li>
<li>Each row offers view detail (HU32) and, for pending requests, approve or reject (HU33).</li>
<li>The screen needs to know which shelter belongs to the administrator from the authenticated user.</li>
<li>Only the shelter administrator can access this view.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Request's view</li>
<img width="699" height="391" alt="image" src="https://github.com/user-attachments/assets/cf4ae580-6d15-4699-aa10-00a611e3623e" />

<li>No requests</li>
<img width="700" height="390" alt="image" src="https://github.com/user-attachments/assets/f78e777b-190b-4631-9527-edb1155ce115" />

</ul>
<h3>HU32 – View trial cohabitation request details</h3>
<ul>
<li><strong>Description:</strong> As an adopter or shelter administrator, I want to view a request's details so that I know its status and context.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>The pet (with a link to its profile, HU08), the adopter, the shelter, the proposed start date, the duration, the message, the status and the creation date are shown. If there is no message, "Not registered" is shown.</li>
<li>If the request was approved, a link to the resulting trial cohabitation is shown. If it was rejected, the reason is shown when it exists.</li>
<li>An adopter can only view their own requests and an administrator only those of their shelter. Otherwise, the backend message is shown.</li>
<li>If the request does not exist, the 404 "Trial cohabitation request not found" is shown. If the id is not valid, "Trial cohabitation request id is not valid" is shown.</li>
<li>The adopter also sees the cancel action (HU34) when the request is pending. The administrator sees approve and reject (HU33) when it is pending.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Request details</li>
<img width="698" height="396" alt="image" src="https://github.com/user-attachments/assets/f2663143-4a17-4c3f-88a4-88d79f189990" />

</li>
</ul>
<h3>HU33 – Approve or reject a trial cohabitation request</h3>
<ul>
<li><strong>Description:</strong> As a shelter administrator, I want to approve or reject a request so that the adopter knows whether the trial can start.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>Approve and reject are only shown for requests with the status "Pending". Rejecting asks for a reason, which is optional, and both actions ask for confirmation.</li>
<li>When approved (200), the status becomes "Approved", a trial cohabitation is created from the request, and the confirmation links to it. The adopter receives a notification.</li>
<li>When rejected (200), the status becomes "Rejected" and the adopter receives a notification with the reason, if any.</li>
<li>If the request is no longer pending, "Only pending trial cohabitation requests can be answered" is shown and the list is refreshed.</li>
<li>If the pet already has an active adoption or trial cohabitation, "A pet with an active adoption or trial cohabitation cannot be approved for a new trial" is shown.</li>
<li>If the request does not exist, the 404 "Trial cohabitation request not found" is shown. If the id is not valid, "Trial cohabitation request id is not valid" is shown.</li>
<li>Only the administrator of the pet's shelter sees these options.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Aprove or reject a request</li>
<img width="696" height="392" alt="image" src="https://github.com/user-attachments/assets/96d4950e-a419-4458-bf3c-e0aa9bcca961" />

<li>Reject message</li>
<img width="703" height="389" alt="image" src="https://github.com/user-attachments/assets/87056d8a-d950-4425-8382-4532278c2050" />

<li>Request aproved/rejected </li>
<img width="699" height="387" alt="image" src="https://github.com/user-attachments/assets/5c5582c3-6a74-4a73-9e97-3d6e4cb696e6" />

</li>
</ul>
<h3>HU34 – Cancel a trial cohabitation request</h3>
<ul>
<li><strong>Description:</strong> As an adopter, I want to cancel a request that has not been answered so that I can withdraw if I change my mind.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>Pressing cancel opens a confirmation with the pet's name that warns the action cannot be undone.</li>
<li>If it is cancelled (200), a confirmation is shown, the status becomes "Cancelled" and the request stays in the adopter's list (HU30) for traceability.</li>
<li>Only requests with the status "Pending" can be cancelled. Otherwise, "Only pending trial cohabitation requests can be cancelled" is shown. The front hides the action for the rest.</li>
<li>The shelter's administrator is notified of the cancellation.</li>
<li>If the request does not exist, the 404 "Trial cohabitation request not found" is shown. If the id is not valid, "Trial cohabitation request id is not valid" is shown.</li>
<li>Only the adopter who submitted the request sees the cancel option.</li>
<li>Meets CT1 to CT4.</li>
</ol>

<li>Request details</li>
<img width="699" height="393" alt="image" src="https://github.com/user-attachments/assets/f0e251a9-5781-4ea4-9596-c2b9fbc8aaef" />

<li>Close confirmation</li>
<img width="696" height="387" alt="image" src="https://github.com/user-attachments/assets/e79ec76e-de85-44e3-b2df-a580f282a094" />

<li>Request closed</li>
<img width="698" height="389" alt="image" src="https://github.com/user-attachments/assets/60af4410-0b20-4271-9282-e0828c01aa7d" />

</li>
</ul>
<h2>Adoption</h2>
<h3>HU35 – Register an adoption</h3>
<ul>
<li><strong>Description:</strong> As a shelter administrator, I want to register the adoption of a pet after a successful trial cohabitation so that the process is formally completed.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>The form is opened from a finished trial cohabitation and asks for the adoption date and observations. The date is required and the observations are optional. The adopter, the pet and the trial cohabitation are shown, not editable.</li>
<li>The adoption is linked to the trial cohabitation, the adopter and the pet (the front sends <code>trialCohabitation.id</code>). If the trial cohabitation does not exist, the 404 "Trial cohabitation not found" is shown.</li>
<li>The adoption date cannot be in the future. The date picker stops at today and, if a future date is sent, "Adoption date cannot be a future date" is shown. It also cannot be earlier than the trial cohabitation start date: "Adoption date cannot be earlier than the trial cohabitation start date".</li>
<li>If the date is missing, "Adoption date cannot be null" is shown next to the field.</li>
<li>If the trial cohabitation was not completed successfully, or ended in a return, "Only a successful trial cohabitation can lead to an adoption" is shown.</li>
<li>If the trial cohabitation already has an adoption, or the pet is already adopted, "An adoption already exists for this trial cohabitation" or "The pet has already been adopted" is shown.</li>
<li>When created (201), a confirmation is shown, the pet stops being offered for adoption and the user is redirected to the adoption detail (HU37). The adopter receives a notification.</li>
<li>Only the administrator of the pet's shelter sees the register option.</li>
<li>Meets CT1 to CT4.</li>
</ol>
</li>
</ul>
<h3>HU36 – View my adoptions</h3>
<ul>
<li><strong>Description:</strong> As an adopter, I want to view the pets I have adopted so that I can keep track of them.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>Only the adoptions of the authenticated adopter are listed. Each one shows the pet's name, species, the shelter, the adoption date and the status.</li>
<li>The status is shown with text and not only color: "Active" or "Returned".</li>
<li>The list is sorted by adoption date, most recent first.</li>
<li>If the adopter has no adoptions, "You have not adopted any pets yet" is shown, with a link to search pets (HU07).</li>
<li>Selecting an adoption opens its detail (HU37), and the pet's name links to its profile (HU08).</li>
<li>If the adopter does not exist, the 404 "Adopter not found" is shown.</li>
<li>Only the adopter can access this view.</li>
<li>Meets CT1 to CT4.</li>
</ol>
</li>
</ul>
<h3>HU37 – View adoption details</h3>
<ul>
<li><strong>Description:</strong> As an adopter or shelter administrator, I want to view an adoption's details so that I know its data and status.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>The adoption date, the status, the observations, the pet (link to HU08), the adopter, the shelter and the originating trial cohabitation are shown. If there are no observations, "Not registered" is shown.</li>
<li>If the adoption was returned, the return date and reason are shown, when they exist.</li>
<li>An adopter can only view their own adoptions and an administrator only those of their shelter. Otherwise, the backend message is shown.</li>
<li>If the adoption does not exist, the 404 "Adoption not found" is shown. If the id is not valid, "Adoption id is not valid" is shown.</li>
<li>The shelter's administrator also sees the actions edit (HU39) and delete (HU40).</li>
<li>Meets CT1 to CT4.</li>
</ol>
</li>
</ul>
<h3>HU38 – View my shelter's adoptions with filters</h3>
<ul>
<li><strong>Description:</strong> As a shelter administrator, I want to view my shelter's adoptions filtered by adopter, pet and date so that I can review its adoption history.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>Only the adoptions of the administrator's shelter are listed. Each one shows the adopter, the pet, the adoption date and the status.</li>
<li>There are three optional filters, adopter, pet and date, which can be combined. An adoption must meet every filter provided. The date is compared by exact day.</li>
<li>The total number of adoptions is shown.</li>
<li>If the shelter has no adoptions, "Your shelter has no registered adoptions yet" is shown. If the filters match none, "No adoptions found with those filters" and a button to clear them are shown.</li>
<li>Selecting an adoption opens its detail (HU37).</li>
<li>The screen needs to know which shelter belongs to the administrator from the authenticated user.</li>
<li>Only the shelter administrator can access this view.</li>
<li>Meets CT1 to CT4.</li>
</ol>
</li>
</ul>
<h3>HU39 – Edit an adoption</h3>
<ul>
<li><strong>Description:</strong> As a shelter administrator, I want to edit an adoption's observations so that its record stays accurate.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>The form is prefilled. Only the observations can be edited. The adoption date, the pet, the adopter and the trial cohabitation are shown but disabled.</li>
<li>If another date, pet or adopter were sent anyway, "Adoption date cannot be modified", "The pet of an adoption cannot be modified" or "The adopter of an adoption cannot be modified" is shown.</li>
<li>Observations can be emptied.</li>
<li>When saved (200), a confirmation and the updated adoption are shown. Its follow-ups, reviews and return are kept.</li>
<li>If the adoption does not exist, the 404 "Adoption not found" is shown. If the id is not valid, "Adoption id is not valid" is shown.</li>
<li>Only the administrator of the pet's shelter sees the edit option.</li>
<li>Meets CT1 to CT4.</li>
</ol>
</li>
</ul>
<h3>HU40 – Delete an adoption</h3>
<ul>
<li><strong>Description:</strong> As a shelter administrator, I want to delete an adoption registered by mistake so that the pet becomes available again.</li>
<li><strong>Acceptance criteria:</strong>
<ol>
<li>Pressing delete opens a confirmation with the pet's and the adopter's names that warns the action cannot be undone.</li>
<li>If it is deleted (204), a confirmation is shown, the user returns to the shelter's adoptions (HU38) and the pet is offered for adoption again.</li>
<li>If the adoption has follow-ups, "An adoption with associated follow-ups cannot be deleted" is shown.</li>
<li>If the adoption has a return, "An adoption with an associated return cannot be deleted" is shown.</li>
<li>If it has history in general, "An adoption with associated history cannot be deleted, in order to maintain traceability" is shown. For that reason only recently registered adoptions can be deleted.</li>
<li>If the adoption does not exist, the 404 "Adoption not found" is shown. If the id is not valid, "Adoption id is not valid" is shown.</li>
<li>Only the administrator of the pet's shelter sees the delete option.</li>
<li>Meets CT1 to CT4.</li>
</ol>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

# User Stories Definition: Adopter, FollowUp, Photo, TrialCohabitation

## Adopter

| ID | Name | Summary | Details | Reviews |
| :--- | :--- | :--- | :--- | :--- |
| **HU41** | Register an adopter | As a visitor, I want to register as an adopter with my personal details, housing type and household information so that I can request trial cohabitations and adoptions. | Alejandro Escobar Barrios | |
| **HU42** | View the list of adopters | As a shelter administrator, I want to view the adopters who have requested one of my shelter's pets so that I can review and manage their requests. | Alejandro Escobar Barrios | |
| **HU43** | View adopter details | As a shelter administrator, I want to view an adopter's details, including their housing type and adoption history, so that I can evaluate whether they are suitable for a pet. | Alejandro Escobar Barrios | |
| **HU44** | Edit an adopter | As an adopter, I want to edit my personal details, address and household information so that my profile stays up to date. | Alejandro Escobar Barrios | |
| **HU45** | Delete an adopter | As an adopter, I want to delete my account so that my personal information no longer appears on the platform. | Alejandro Escobar Barrios | |

## FollowUp

| ID | Name | Summary | Details | Reviews |
| :--- | :--- | :--- | :--- | :--- |
| **HU46** | Register a follow-up | As a veterinarian assigned to an adoption, I want to register a post-adoption follow-up with its date, observations and the pet's condition so that I can keep track of the animal's well-being. | Alejandro Escobar Barrios | |
| **HU47** | View the follow-ups of an adopted pet | As a shelter administrator, I want to view all the follow-ups of an adopted pet so that I can monitor its status over time. | Alejandro Escobar Barrios | |
| **HU48** | View my adopted pet's follow-ups | As an adopter, I want to view the follow-ups registered for my adopted pet so that I know its health status and upcoming check-ups. | Alejandro Escobar Barrios | |
| **HU49** | Edit a follow-up | As a veterinarian, I want to edit a follow-up I registered so that its information stays accurate. | Alejandro Escobar Barrios | |
| **HU50** | Delete a follow-up | As a veterinarian, I want to delete a follow-up registered by mistake so that the pet's record stays correct. | Alejandro Escobar Barrios | |

## Photo

| ID | Name | Summary | Details | Reviews |
| :--- | :--- | :--- | :--- | :--- |
| **HU51** | Upload a pet photo | As a shelter administrator, I want to upload photos to a pet's profile so that adopters can see how the pet looks. | Alejandro Escobar Barrios | |
| **HU52** | View a pet's photo gallery | As an adopter, I want to view all the photos of a pet so that I can get to know it better before adopting. | Alejandro Escobar Barrios | |
| **HU53** | Update an adopted pet's photo | As an adopter, I want to upload updated photos of my adopted pet so that the shelter and the veterinarian can see how it is doing. | Alejandro Escobar Barrios | |
| **HU54** | Upload shelter photos | As a shelter administrator, I want to upload photos of my shelter's premises so that visitors can get to know the facilities. | Alejandro Escobar Barrios | |
| **HU55** | Delete a photo | As a shelter administrator, I want to delete a photo that is outdated or inappropriate so that only relevant images appear on the platform. | Alejandro Escobar Barrios | |

## TrialCohabitation

| ID | Name | Summary | Details | Reviews |
| :--- | :--- | :--- | :--- | :--- |
| **HU56** | View my trial cohabitations | As an adopter, I want to view my trial cohabitations, including their dates and status, so that I know what is pending. | Alejandro Escobar Barrios | |
| **HU57** | View my shelter's trial cohabitations | As a shelter administrator, I want to view the trial cohabitations of my shelter's pets, filtered by status and pet, so that I can follow them up. | Alejandro Escobar Barrios | |
| **HU58** | View trial cohabitation details | As an adopter or shelter administrator, I want to view a trial cohabitation's details so that I know the pet, the period and the conditions to follow. | Alejandro Escobar Barrios | |
| **HU59** | Finish a trial cohabitation | As an adopter, I want to decide at the end of the trial period whether to continue with the adoption or return the pet so that the process is formally closed. | Alejandro Escobar Barrios | |
| **HU60** | Cancel a trial cohabitation | As an adopter, I want to cancel a trial cohabitation that has not started so that the pet becomes available for other adopters. | Alejandro Escobar Barrios | |

---

# User Stories Detail: Adopter, FollowUp, Photo, TrialCohabitation

**Detailed by:** Alejandro Escobar Barrios
**Reviewed by:**

## Cross-cutting criteria

These criteria are the same as in the previous documents and apply to every story. Each story references them as CT1 to CT4.

* **CT1. Backend errors:** 404 and 412 responses are shown with the message returned by the backend (`apierror.message`) in a visible alert. The form keeps what the user typed.
* **CT2. Screen states:** A loading indicator is shown while data is fetched. An empty list shows an explanatory message, because the backend answers 200 with an empty list rather than a message.
* **CT3. Role permissions:** Create, edit and delete actions are only shown to the roles authorized in each story. Every delete action asks for confirmation.
* **CT4. Forms:** Required fields are marked and validated on the client before submitting. The backend still validates. Dates are shown as a day, without time.

## Adopter

### HU41 – Register an adopter

* **Description:** As a visitor, I want to register as an adopter with my personal details, housing type and household information so that I can request trial cohabitations and adoptions.

* **Acceptance criteria:**
  1. The form asks for full name, email, phone, address, city, housing type, whether there are children at home and whether there are other pets at home. All are required and marked as such.
  2. The housing type is chosen from a list with fixed values (house or apartment). The children and other pets questions are answered with yes or no. These values match the filters of the pet search (HU07), so the shelter can compare them.
  3. If a required field is missing, the backend message (for example "Full name cannot be null or empty", "Email cannot be null or empty" or "Housing type cannot be null or empty") appears next to the field.
  4. If the email is already used, "The email is already registered for another adopter" is shown on the email field.
  5. When created (201), a confirmation is shown and the user is redirected to the pet search (HU07).
  6. Only visitors without an adopter profile see the register option.
  7. Meets CT1 to CT4.
  
  
<img width="1536" height="1024" alt="Wireframes de registro en PawHome" src="https://github.com/user-attachments/assets/88663774-1e9e-43b8-bd3b-01de7269e80e" />



* **Description:** As a shelter administrator, I want to view the adopters who have requested one of my shelter's pets so that I can review and manage their requests.
* **Acceptance criteria:**
  1. Only the adopters with at least one request for a pet of the administrator's shelter are listed. Each one shows name, city, housing type and the number of requests.
  2. The list is sorted by name. An optional filter by name is available, compared as exact text ignoring case.
  3. If no adopter has requested a pet, "No adopters have requested your shelter's pets yet" is shown. If the filter matches none, "No adopters found with that name" and a button to clear it are shown.
  4. Selecting an adopter opens their detail (HU43).
  5. The screen needs to know which shelter belongs to the administrator from the authenticated user.
  6. Only the shelter administrator can access this view.
  7. Meets CT1 to CT4.

### HU43 – View adopter details

* **Description:** As a shelter administrator, I want to view an adopter's details, including their housing type and adoption history, so that I can evaluate whether they are suitable for a pet.
* **Acceptance criteria:**
  1. Full name, email, phone, address, city, housing type, children at home and other pets at home are shown.
  2. The adopter's requests with their pets and status (HU30 and HU31) and their adoptions (HU36) are listed in their own sections, each with a link to its detail. If a section is empty, it shows its own message, for example "This adopter has no adoptions yet".
  3. If the adopter does not exist, the 404 "Adopter not found" is shown. If the id is not valid, "Adopter id is not valid" is shown.
  4. An administrator can only view adopters who have requested a pet of their shelter. Otherwise, the backend message is shown.
  5. The adopter can open their own profile from the edit option (HU44).
  6. Meets CT1 to CT4.

### HU44 – Edit an adopter

* **Description:** As an adopter, I want to edit my personal details, address and household information so that my profile stays up to date.
* **Acceptance criteria:**
  1. The form is prefilled with the current data. The required fields are the same as in HU41.
  2. If a required field is missing, the backend message is shown next to the field, for example "Full name cannot be null or empty".
  3. If the email is already used by another adopter, "The email is already registered for another adopter" is shown. The adopter being edited does not count as a duplicate.
  4. When saved (200), a confirmation and the updated profile are shown. The adopter's requests, trial cohabitations, adoptions and reviews are kept.
  5. If the adopter does not exist, the 404 "Adopter not found" is shown. If the id is not valid, "Adopter id is not valid" is shown.
  6. An adopter can only edit their own profile.
  7. Meets CT1 to CT4.

### HU45 – Delete an adopter

* **Description:** As an adopter, I want to delete my account so that my personal information no longer appears on the platform.
* **Acceptance criteria:**
  1. Pressing delete opens a confirmation with the adopter's name that warns the action cannot be undone.
  2. If it is deleted (204), a confirmation is shown, the session is closed and the user returns to the home page.
  3. If the adopter has an open request or an active trial cohabitation, "An adopter with an open request or an active trial cohabitation cannot be deleted" is shown, with links to HU30 and HU56.
  4. If the adopter has an active adoption, "An adopter with an active adoption cannot be deleted" is shown.
  5. If the adopter has history, "An adopter with associated history cannot be deleted, in order to maintain traceability" is shown. For that reason only adopters who never made a request can be deleted.
  6. If the adopter does not exist, the 404 "Adopter not found" is shown. If the id is not valid, "Adopter id is not valid" is shown.
  7. Only the adopter sees the delete option, and only for their own account.
  8. Meets CT1 to CT4.

## FollowUp

### HU46 – Register a follow-up

* **Description:** As a veterinarian assigned to an adoption, I want to register a post-adoption follow-up with its date, observations and the pet's condition so that I can keep track of the animal's well-being.
* **Acceptance criteria:**
  1. From the adoption detail (HU37), the form asks for date, observations and the pet's condition, all required and marked as such. The next check-up date is optional.
  2. The pet's condition is chosen from a list with fixed values (for example healthy, under treatment, needs attention).
  3. The follow-up is linked to the adoption (the front sends `adoption.id`). If the adoption does not exist, the 404 "Adoption not found" is shown.
  4. The follow-up date cannot be in the future. The date picker stops at today and, if a future date is sent, "Follow-up date cannot be a future date" is shown. It also cannot be earlier than the adoption date: "Follow-up date cannot be earlier than the adoption date".
  5. The next check-up must be later than the follow-up date. If it is not, "Next check-up must be a date later than follow-up date" is shown.
  6. If a required field is missing, the backend message (for example "Date cannot be null", "Observations cannot be null or empty" or "Pet condition cannot be null or empty") appears next to the field.
  7. If the adoption already has a follow-up on the same date, "This adoption already has a follow-up on the same date" is shown.
  8. Follow-ups can only be registered for adoptions with the status "Active". Otherwise, "Follow-ups can only be registered for an active adoption" is shown.
  9. When created (201), a confirmation is shown and the follow-up appears in the adoption's list (HU47 and HU48). If a next check-up was entered, the adopter receives a notification about it.
  10. Only the veterinarian assigned to the adoption sees the register option.
  11. Meets CT1 to CT4.
* **Mock ups:**
  1. Registration of a follow-up.
  2. Confirmation of registration.
  3. Error in registration.

### HU47 – View the follow-ups of an adopted pet

* **Description:** As a shelter administrator, I want to view all the follow-ups of an adopted pet so that I can monitor its status over time.
* **Acceptance criteria:**
  1. From the adoption detail (HU37), the follow-ups are listed sorted by date, most recent first. Each one shows date, pet's condition, a short observation and the next check-up.
  2. The pet's condition is shown with text and not only color.
  3. If the adoption has no follow-ups, "This adoption has no registered follow-ups yet" is shown.
  4. If the adoption does not exist, the 404 "Adoption not found" is shown. If the id is not valid, "Adoption id is not valid" is shown.
  5. An administrator can only view the follow-ups of their shelter's adoptions. Otherwise, the backend message is shown.
  6. Selecting a follow-up shows its full detail. If it does not exist, the 404 "Follow-up not found" is shown. If it does not belong to the adoption, "The follow-up is not associated with the adoption" is shown.
  7. The assigned veterinarian also sees the actions register (HU46), edit (HU49) and delete (HU50).
  8. Meets CT1 to CT4.

### HU48 – View my adopted pet's follow-ups

* **Description:** As an adopter, I want to view the follow-ups registered for my adopted pet so that I know its health status and upcoming check-ups.
* **Acceptance criteria:**
  1. From my adoptions (HU36), I select an adoption and see its follow-ups sorted by date, most recent first. Each one shows date, pet's condition, observations and next check-up.
  2. The upcoming check-up is highlighted at the top. If the date has already passed, an "Overdue" label is shown.
  3. If the adoption has no follow-ups, "Your pet has no registered follow-ups yet" is shown.
  4. An adopter can only view the follow-ups of their own adoptions. Otherwise, the backend message is shown.
  5. If the adoption does not exist, the 404 "Adoption not found" is shown. If the id is not valid, "Adoption id is not valid" is shown.
  6. The adopter can only read the follow-ups. Register, edit and delete are not shown. New medical information is reported through the medical events (HU23).
  7. Only the adopter of the adoption can access this view.
  8. Meets CT1 to CT4.

### HU49 – Edit a follow-up

* **Description:** As a veterinarian, I want to edit a follow-up I registered so that its information stays accurate.
* **Acceptance criteria:**
  1. The form is prefilled. Observations, pet's condition and next check-up can be edited. The date is shown but disabled.
  2. Observations and pet's condition are required. If one is missing, "Observations cannot be null or empty" or "Pet condition cannot be null or empty" is shown next to the field.
  3. If another date were sent anyway, "Follow-up date cannot be modified once the follow-up has been created" is shown. The form explains that, if the date was a mistake, the follow-up must be deleted and registered again.
  4. The next check-up must remain later than the follow-up date. If it is not, "Next check-up must remain later than follow-up date" is shown. It can also be left empty.
  5. The follow-up keeps belonging to the same adoption, which cannot be changed.
  6. When saved (200), a confirmation and the updated follow-up are shown.
  7. If the follow-up or the adoption does not exist, "Follow-up not found" or "Adoption not found" is shown. If the follow-up does not belong to the adoption, "The follow-up is not associated with the adoption" is shown.
  8. Only the veterinarian assigned to the adoption sees the edit option.
  9. Meets CT1 to CT4.

### HU50 – Delete a follow-up

* **Description:** As a veterinarian, I want to delete a follow-up registered by mistake so that the pet's record stays correct.
* **Acceptance criteria:**
  1. Pressing delete opens a confirmation with the follow-up's date that warns the action cannot be undone.
  2. If it is deleted (204), a confirmation is shown and the follow-up disappears from the adoption's list.
  3. If the adoption has been returned, "A follow-up of a returned adoption cannot be deleted, in order to maintain traceability" is shown. The front disables the action for those adoptions.
  4. If the follow-up or the adoption does not exist, "Follow-up not found" or "Adoption not found" is shown. If the ids are not valid, "Follow-up id is not valid" or "Adoption id is not valid" is shown. If the follow-up does not belong to the adoption, "The follow-up is not associated with the adoption" is shown.
  5. Only the veterinarian assigned to the adoption sees the delete option.
  6. Meets CT1 to CT4.

## Photo

### HU51 – Upload a pet photo

* **Description:** As a shelter administrator, I want to upload photos to a pet's profile so that adopters can see how the pet looks.
* **Acceptance criteria:**
  1. From the pet's profile (HU08) or the inventory (HU09), the form asks for the image file, which is required and marked as such. A short caption is optional.
  2. Only JPG and PNG images up to the allowed maximum size are accepted. The front checks both before sending. If the backend rejects the file, "Photo format is not valid" or "Photo exceeds the maximum allowed size" is shown next to the field.
  3. A preview of the image is shown before saving, and several photos can be added in one go.
  4. The photo is linked to the pet (the front sends `pet.id`). If the pet does not exist, the 404 "The pet with the given id was not found" is shown.
  5. If the file is missing, "Photo file cannot be null or empty" is shown.
  6. When created (201), a confirmation is shown and the photo appears in the pet's gallery (HU52).
  7. Only the administrator of the pet's shelter sees the upload option.
  8. Meets CT1 to CT4.
* **Mock ups:**
  1. Upload of a pet photo.
  2. Confirmation of upload.
  3. Error in upload.

### HU52 – View a pet's photo gallery

* **Description:** As an adopter, I want to view all the photos of a pet so that I can get to know it better before adopting.
* **Acceptance criteria:**
  1. The pet's photos are shown as a gallery, with the most recent one first and the option to open each one in a larger size.
  2. Each photo shows its caption, if it has one, and the upload date.
  3. If the pet has no photos, "This pet has no photos yet" is shown and the page does not break.
  4. If the pet does not exist, the 404 "The pet with the given id was not found" is shown. If the id is not valid, "Pet id is not valid" is shown.
  5. The administrator also sees the actions upload (HU51) and delete (HU55).
  6. Any role can view the gallery.
  7. Meets CT1 to CT4.

### HU53 – Update an adopted pet's photo

* **Description:** As an adopter, I want to upload updated photos of my adopted pet so that the shelter and the veterinarian can see how it is doing.
* **Acceptance criteria:**
  1. From the adoption detail (HU37), the form is the same as in HU51: image file required, caption optional, with the same format and size validations.
  2. The photo is linked to the adopted pet and marked as uploaded by the adopter, so it can be told apart from the shelter's photos in the gallery.
  3. Photos can only be uploaded for adoptions with the status "Active". Otherwise, "Photos can only be uploaded for an active adoption" is shown. The upload option is hidden for returned adoptions.
  4. An adopter can only upload photos for their own adopted pets. Otherwise, the backend message is shown.
  5. If the adoption does not exist, the 404 "Adoption not found" is shown. If the id is not valid, "Adoption id is not valid" is shown.
  6. When created (201), a confirmation is shown and the photo appears in the pet's gallery (HU52). The shelter and the assigned veterinarian can see it.
  7. Only the adopter of the adoption sees the upload option.
  8. Meets CT1 to CT4.

### HU54 – Upload shelter photos

* **Description:** As a shelter administrator, I want to upload photos of my shelter's premises so that visitors can get to know the facilities.
* **Acceptance criteria:**
  1. From the shelter's detail (HU03), the form is the same as in HU51: image file required, caption optional, with the same format and size validations.
  2. The photo is linked to the shelter (the front sends `shelter.id`). If the shelter does not exist, the 404 "Shelter not found" is shown. If the id is not valid, "Shelter id is not valid" is shown.
  3. When created (201), a confirmation is shown and the photo appears in a "Premises" section of the shelter's detail (HU03).
  4. If the shelter has no photos, that section shows "This shelter has no photos yet".
  5. Only the administrator of the shelter sees the upload option.
  6. Meets CT1 to CT4.

### HU55 – Delete a photo

* **Description:** As a shelter administrator, I want to delete a photo that is outdated or inappropriate so that only relevant images appear on the platform.
* **Acceptance criteria:**
  1. Pressing delete opens a confirmation with a preview of the photo that warns the action cannot be undone.
  2. If it is deleted (204), a confirmation is shown and the photo disappears from the gallery.
  3. If it is the only photo of a pet offered for adoption, "A pet offered for adoption must keep at least one photo" is shown.
  4. The administrator can delete any photo of their shelter or of its pets, including the ones uploaded by adopters (HU53).
  5. If the photo does not exist, the 404 "Photo not found" is shown. If the id is not valid, "Photo id is not valid" is shown.
  6. Only the shelter administrator sees the delete option.
  7. Meets CT1 to CT4.

## TrialCohabitation

> A trial cohabitation is created when the shelter approves a request (HU33). That is why this module has no create story. Its status can be "Scheduled", "Active", "Successful", "Returned" or "Cancelled".

### HU56 – View my trial cohabitations

* **Description:** As an adopter, I want to view my trial cohabitations, including their dates and status, so that I know what is pending.
* **Acceptance criteria:**
  1. Only the trial cohabitations of the authenticated adopter are listed. Each one shows the pet's name, the shelter, the start date, the end date and the status.
  2. The status is shown with text and not only color: "Scheduled", "Active", "Successful", "Returned" or "Cancelled".
  3. The list is sorted by start date, most recent first. An optional status filter is available.
  4. If the adopter has no trial cohabitations, "You have no trial cohabitations yet" is shown, with a link to my requests (HU30). If the filter matches none, "No trial cohabitations found with that status" and a button to clear it are shown.
  5. Selecting a trial cohabitation opens its detail (HU58).
  6. If the adopter does not exist, the 404 "Adopter not found" is shown.
  7. Only the adopter can access this view.
  8. Meets CT1 to CT4.

### HU57 – View my shelter's trial cohabitations

* **Description:** As a shelter administrator, I want to view the trial cohabitations of my shelter's pets, filtered by status and pet, so that I can follow them up.
* **Acceptance criteria:**
  1. Only the trial cohabitations of pets of the administrator's shelter are listed. Each one shows the adopter, the pet, the start date, the end date and the status.
  2. There are two optional filters, status (scheduled, active, successful, returned, cancelled or all) and pet, which can be combined. A trial cohabitation must meet every filter provided.
  3. Active ones are shown first, then the rest sorted by start date.
  4. If the shelter has no trial cohabitations, "Your shelter has no trial cohabitations yet" is shown. If the filters match none, "No trial cohabitations found with those filters" and a button to clear them are shown.
  5. Each row offers view detail (HU58) and, for the successful ones that do not have an adoption yet, register adoption (HU35).
  6. The screen needs to know which shelter belongs to the administrator from the authenticated user.
  7. Only the shelter administrator can access this view.
  8. Meets CT1 to CT4.

### HU58 – View trial cohabitation details

* **Description:** As an adopter or shelter administrator, I want to view a trial cohabitation's details so that I know the pet, the period and the conditions to follow.
* **Acceptance criteria:**
  1. The pet (with a link to its profile, HU08), the adopter, the shelter, the start date, the end date, the status and the originating request (link to HU32) are shown.
  2. The shelter's return policy is shown, because the pet can only be returned if it is observed. If the shelter has not defined one, "The shelter has not defined a return policy" is shown.
  3. If the trial cohabitation ended in a return, the return date and reason are shown, when they exist. If it ended successfully and an adoption was registered, a link to it (HU37) is shown.
  4. An adopter can only view their own trial cohabitations and an administrator only those of their shelter. Otherwise, the backend message is shown.
  5. If the trial cohabitation does not exist, the 404 "Trial cohabitation not found" is shown. If the id is not valid, "Trial cohabitation id is not valid" is shown.
  6. The adopter also sees the actions finish (HU59) and cancel (HU60) when the status allows them.
  7. Meets CT1 to CT4.

### HU59 – Finish a trial cohabitation

* **Description:** As an adopter, I want to decide at the end of the trial period whether to continue with the adoption or return the pet so that the process is formally closed.
* **Acceptance criteria:**
  1. The finish option is shown only for trial cohabitations with the status "Active". The form asks for the decision, which is required: "Continue with the adoption" or "Return the pet". A comment is optional, and the reason is required only if the pet is returned.
  2. The decision can only be registered once the end date has been reached. Otherwise, "The trial cohabitation period has not ended yet" is shown.
  3. If the adopter continues (200), the status becomes "Successful". The shelter's administrator receives a notification so that they can register the adoption (HU35).
  4. If the adopter returns the pet (200), the status becomes "Returned" and the pet's profile is updated automatically to be available for adoption again. The pet's history keeps this trial cohabitation and its return.
  5. If the shelter's return policy is not observed, "The return of the pet does not comply with the shelter's policy" is shown and the trial cohabitation stays active.
  6. If the trial cohabitation is not active, "Only active trial cohabitations can be finished" is shown and the list is refreshed.
  7. If the decision is missing, "Decision cannot be null or empty" is shown next to the field. If a return has no reason, "Return reason cannot be null or empty" is shown.
  8. If the trial cohabitation does not exist, the 404 "Trial cohabitation not found" is shown. If the id is not valid, "Trial cohabitation id is not valid" is shown.
  9. Only the adopter of the trial cohabitation sees the finish option, and both decisions ask for confirmation.
  10. Meets CT1 to CT4.
* **Mock ups:**
  1. Decision at the end of the trial cohabitation.
  2. Confirmation of the decision.
  3. Error when finishing.

### HU60 – Cancel a trial cohabitation

* **Description:** As an adopter, I want to cancel a trial cohabitation that has not started so that the pet becomes available for other adopters.
* **Acceptance criteria:**
  1. Pressing cancel opens a confirmation with the pet's name and the start date that warns the action cannot be undone.
  2. If it is cancelled (200), a confirmation is shown, the status becomes "Cancelled" and the trial cohabitation stays in the adopter's list (HU56) for traceability. The pet becomes available again.
  3. Only trial cohabitations with the status "Scheduled" can be cancelled. Otherwise, "Only scheduled trial cohabitations can be cancelled" is shown. The front hides the action for the rest, since an active one must be finished (HU59).
  4. The shelter's administrator is notified of the cancellation.
  5. If the trial cohabitation does not exist, the 404 "Trial cohabitation not found" is shown. If the id is not valid, "Trial cohabitation id is not valid" is shown.
  6. Only the adopter who owns the trial cohabitation sees the cancel option.
  7. Meets CT1 to CT4.


# Notification, Review, VaccinationRecord and Veterinarian

## Notification

| ID | Name | Description | Specified By | Reviewed By |
| --- | --- | --- | --- | --- |
| HU61 | View User Notifications with Date Filters | As a user, I want to view my notifications and filter them by date range so that I can quickly find relevant shelter announcements. | Andres Ardila | Luna Sandoval |
| HU62 | Schedule a User Notification | As a shelter user, I want to create notifications with a message, date, time, and delivery channel (email, SMS, or push notification) so that I can receive reminders through my preferred channel. | Andres Ardila | Luna Sandoval |
| HU63 | Edit or Delete a Pending Notification | As a user, I want to edit or delete a notification that has not yet been sent so that I can keep my notifications up to date. | Andres Ardila | Luna Sandoval |

## Review

| ID | Name | Description | Specified By | Reviewed By |
| --- | --- | --- | --- | --- |
| HU64 | View Reviews for a Pet | As a visitor or adopter, I want to view reviews for a pet and filter them by pet or adopter so that I can learn about other people's experiences before deciding to adopt. | Andres Ardila | Luna Sandoval |
| HU65 | Submit a Review for an Adopted Pet | As an adopter, I want to submit a review with a rating from 1 to 5 and a comment about a pet whose adoption process has been completed so that I can share my experience with the community. | Andres Ardila | Luna Sandoval |
| HU66 | Edit or Delete My Review | As the author of a review, I want to edit or delete my own review so that I can correct my opinion or remove it whenever necessary. | Andres Ardila | Luna Sandoval |

## VaccinationRecord

| ID | Name | Description | Specified By | Reviewed By |
| --- | --- | --- | --- | --- |
| HU67 | View a Pet's Vaccination Record | As an adopter or shelter staff member, I want to view a pet's vaccination record, including the vaccines administered, so that I can understand the pet's preventive health status. | Andres Ardila | Luna Sandoval |
| HU68 | Create a Pet's Vaccination Record | As a shelter staff member, I want to create a vaccination record for a registered pet so that I can track its vaccinations from the moment it enters the shelter. | Andres Ardila | Luna Sandoval |
| HU69 | Delete a Pet's Vaccination Record | As a shelter administrator, I want to delete a pet's vaccination record after adoption so that I can keep the shelter's information up to date. | Andres Ardila | Luna Sandoval |

## Veterinarian

| ID | Name | Description | Specified By | Reviewed By |
| --- | --- | --- | --- | --- |
| HU70 | View the List of Veterinarians with Filters | As a shelter user, I want to view veterinarians and filter them by specialization and availability so that I can choose the right professional for a pet. | Andres Ardila | Luna Sandoval |
| HU71 | Register a Veterinarian at the Shelter | As a shelter administrator, I want to register a veterinarian with their contact information, specialization, and availability so that they can provide care for the shelter's pets. | Andres Ardila | Luna Sandoval |
| HU72 | Update a Veterinarian's Specialization and Availability | As a shelter administrator, I want to update a veterinarian's specialization and availability so that users can access current information when scheduling appointments. | Andres Ardila | Luna Sandoval |




# User Stories

## Notification

| Element | Description |
| :--- | :--- |
| **HU61 - Consult a user's notifications filtered by date** | **As a** user, **I want to** check my notifications and filter them by date range **so that** I can quickly find the shelter notices that interest me. The screen displays the list with message, date, time, channel, and status (sent or pending). |
| **Acceptance criteria** | - **Given** the user exists, **when** they open the "My Notifications" section, **then** only the notifications belonging to them are displayed.<br>- **Given** the user enters a "From" and/or "To" date, **when** they click FILTER, **then** only notifications within that date range are displayed.<br>- **Given** no notifications match the filters, **when** the search is applied, **then** an empty list is displayed with an informative message.<br>- **Given** the user does not exist, **when** the list is queried, **then** the error message "User not found" is displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/f6a1ce4b-8614-4bf5-9e8e-17b55442c6c0" /> |

| Element | Description |
| :--- | :--- |
| **HU62 - Schedule a notification for a user** | **As a** shelter user, **I want to** create a notification by specifying the message, content, date, time, and channel (email, SMS, or push) **so that** I can receive reminders through my preferred method. Upon creation, its status is set to "not sent". |
| **Acceptance criteria** | - **Given** all required fields (message, content, date, time, and channel) are filled out, **when** the user clicks SCHEDULE, **then** the notification is created and associated with the user with a "not sent" status.<br>- **Given** a required field is missing or empty, **when** the user clicks SCHEDULE, **then** the corresponding error message is displayed and the notification is not created.<br>- **Given** the selected channel is not EMAIL, SMS, or PUSH, **when** the form is submitted, **then** the message "Notification channel is not valid" is displayed.<br>- **Given** the user does not exist, **when** attempting to create the notification, **then** the message "User not found" is displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/c2a66664-643b-4eef-88c9-18b0017afd45" /> |

| Element | Description |
| :--- | :--- |
| **HU63 - Modify or delete a pending notification** | **As a** user, **I want to** edit or delete a notification that has not been sent yet **so that** I can keep my notices updated and avoid unnecessary messages. |
| **Acceptance criteria** | - **Given** the notification belongs to the user, **when** they modify the fields and click UPDATE, **then** the changes are saved and the updated notification is displayed.<br>- **Given** the notification has already been sent, **when** the user attempts to change its channel, **then** the message "The channel cannot be modified once the notification has been sent" is displayed.<br>- **Given** the notification has not been sent yet, **when** the user clicks DELETE, **then** the notification is deleted and removed from the list.<br>- **Given** the notification has already been sent, **when** the user attempts to delete it, **then** the system prevents it and displays an error message.<br>- **Given** the notification does not belong to the user, **when** they attempt to view, edit, or delete it, **then** the message "The notification does not belong to the given user" is displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/b9d480df-aaed-4b24-a982-9cfb7ffe9a67" /> |

---

## Review

| Element | Description |
| :--- | :--- |
| **HU64 - Display reviews for a pet** | **As a** visitor or adopter, **I want to** check the reviews for a pet, filtering by pet or adopter, **so that** I can learn about other people's experiences before deciding on an adoption. Each review displays rating, comment, author, and date. |
| **Acceptance criteria** | - **Given** the pet has reviews, **when** the user opens its profile, **then** all reviews are listed with rating, comment, and date.<br>- **Given** the user selects an adopter in the filter and clicks SEARCH, **then** only reviews written by that adopter are displayed.<br>- **Given** no reviews match the filter, **when** the search is performed, **then** a message indicating that no reviews were found is displayed.<br>- **Given** the requested review does not belong to the specified pet, **when** viewing its details, **then** the message "Review not found" is displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/2b3b797d-e770-4b14-9a54-d0e222172e65" /> |

| Element | Description |
| :--- | :--- |
| **HU65 - Post a review for an adopted pet** | **As an** adopter, **I want to** post a review with a rating from 1 to 5 and a comment about a pet whose adoption has been completed **so that** I can share my experience with the community. |
| **Acceptance criteria** | - **Given** the adopter has a completed adoption with the pet, **when** they fill out the rating, date, and comment and click PUBLISH, **then** the review is created and appears in the pet's list.<br>- **Given** the rating is not between 1 and 5, **when** the form is submitted, **then** the message "Rating must be between 1 and 5" is displayed.<br>- **Given** the comment, date, or time is missing, **when** the form is submitted, **then** the error message for the missing field is displayed and the review is not created.<br>- **Given** the pet's adoption is not completed, **when** the adopter attempts to review it, **then** the system prevents it and displays an error message.<br>- **Given** the adopter has already reviewed that pet, **when** attempting to post another review, **then** the message "This adopter has already reviewed this pet" is displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/428ca118-d138-4d8a-a80d-d89b0dcc8304" /> |

| Element | Description |
| :--- | :--- |
| **HU66 - Edit or delete my review** | **As an** adopter who authored a review, **I want to** modify or delete my own review **so that** I can correct my feedback or remove it when necessary. |
| **Acceptance criteria** | - **Given** the adopter is the author of the review, **when** they change the rating or comment and click SAVE, **then** the review is updated and displayed with the new data.<br>- **Given** the adopter is the author of the review, **when** they click DELETE and confirm, **then** the review is removed from the pet's list.<br>- **Given** the user attempting to edit or delete is not the author, **when** they perform the action, **then** the message "Only the adopter who authored the review can perform this operation" is displayed.<br>- **Given** the new data is invalid (rating out of range or empty fields), **when** they click SAVE, **then** an error message is displayed and the review is not modified. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/62e1ede3-4a84-4a94-9ce3-39f1c0f17335" /> |

---

## VaccinationRecord

| Element | Description |
| :--- | :--- |
| **HU67 - Consult a pet's vaccination record** | **As an** adopter or shelter staff member, **I want to** view a pet's vaccination record along with its applied vaccines **so that** I can check its preventive health status. Each vaccine displays name, date of administration, next dose date, and status. |
| **Acceptance criteria** | - **Given** the pet has a record, **when** the user opens the card from the pet's profile, **then** all its vaccines are shown with name, application date, next dose date, and status.<br>- **Given** the pet does not have a record, **when** the user attempts to view it, **then** the message "Vaccination record not found for that pet" is displayed.<br>- **Given** the record identifier is invalid or non-existent, **when** queried, **then** the corresponding error message is displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/60ca7021-b42c-421f-bf67-2f2957c1978b" /> |

| Element | Description |
| :--- | :--- |
| **HU68 - Create a pet's vaccination record** | **As a** shelter staff member, **I want to** create a vaccination record for a registered pet **so that** I can track its vaccines from the moment it enters the shelter. |
| **Acceptance criteria** | - **Given** the pet exists and does not have a record, **when** the user selects it and clicks CREATE CARD, **then** the vaccination record is created and associated with the pet.<br>- **Given** the pet already has a record, **when** attempting to create another, **then** the message "This pet already has a vaccination record" is displayed.<br>- **Given** no pet is selected, **when** CREATE CARD is clicked, **then** the message "Vaccination record must be associated with an existing pet" is displayed.<br>- **Given** the selected pet does not exist, **when** attempting to create the record, **then** the message "Pet not found" is displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/8b8421ec-01d8-4321-bfe1-9bb2798877b0" /> |

| Element | Description |
| :--- | :--- |
| **HU69 - Delete a pet's vaccination record** | **As a** shelter administrator, **I want to** delete a pet's vaccination record once it has been adopted **so that** shelter information remains clean and up to date. |
| **Acceptance criteria** | - **Given** the pet has a completed adoption, **when** the administrator confirms deletion, **then** the record is deleted and no longer displayed.<br>- **Given** the pet is still active in the shelter (without a completed adoption), **when** attempting to delete the record, **then** the message "Vaccination record cannot be deleted while the pet is still active in the shelter" is displayed.<br>- **Given** the administrator clicks CANCEL in the confirmation modal, **then** the record is not modified and the dialog closes.<br>- **Given** the record does not exist, **when** attempting to delete it, **then** the message "Vaccination record not found" is displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/2ad95206-d07d-46ad-9c66-0995e4104c8f" /> |

---

## Veterinarian

| Element | Description |
| :--- | :--- |
| **HU70 - Display veterinarian list with filters** | **As a** shelter user, **I want to** view veterinarians and filter them by specialization and availability **so that** I can choose the right professional for a pet. |
| **Acceptance criteria** | - **Given** registered veterinarians exist, **when** the user opens the "Veterinarians" section, **then** all veterinarians are displayed with name, specialization, and availability.<br>- **Given** the user selects specialization and/or availability and clicks SEARCH, **then** only veterinarians matching the filters are displayed (case-insensitive).<br>- **Given** no veterinarian matches the filters, **when** searching, **then** a message indicating no results found is displayed.<br>- **Given** the user opens a veterinarian's profile, **then** their associated medical follow-ups and events are also displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/28c59c51-a368-44cb-a037-43063a3a6d03" /> |

| Element | Description |
| :--- | :--- |
| **HU71 - Register a veterinarian at the shelter** | **As a** shelter administrator, **I want to** register a veterinarian with contact details, specialization, and availability **so that** they can provide care to the shelter's pets. |
| **Acceptance criteria** | - **Given** all required fields (first name, last name, email, phone, specialization, availability) are filled, **when** the administrator clicks REGISTER, **then** the veterinarian is created and added to the list.<br>- **Given** a required field is missing, **when** REGISTER is clicked, **then** the error message for the missing field is displayed and no record is created.<br>- **Given** the email is already registered by another user, **when** REGISTER is clicked, **then** the system prevents registration and displays an error message.<br>- **Given** an associated shelter does not exist, **when** REGISTER is clicked, **then** the message "The shelter must be an existing shelter" is displayed. |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/0e6a590d-f436-4502-8344-c81b0e6c28fe" /> |

| Element | Description |
| :--- | :--- |
| **HU72 - Update a veterinarian's specialization and availability** | **As a** shelter administrator, **I want to** update a veterinarian's specialization and availability **so that** users see up-to-date information when scheduling appointments. |
| **Acceptance criteria** | - **Given** the veterinarian exists, **when** the administrator modifies specialization and/or availability and clicks SAVE, **then** changes are saved and updated in their profile.<br>- **Given** specialization or availability is left empty, **when** SAVE is clicked, **then** the corresponding error message is displayed and the record is not modified.<br>- **Given** the veterinarian does not exist, **when** attempting an update, **then** the message "Veterinarian not found" is displayed.<br>- **Given** other personal details are edited, **then** the form does not allow modifying them (only specialization and availability). |
| **Mockup** | <img width="813" height="528" alt="image" src="https://github.com/user-attachments/assets/fb8b83e6-2a09-4e73-ab55-1a57835cf610" /> |

---

# User Stories Definition: User, Message, AdoptionRequest, Return

## User

| ID | Name | Description | Specified By | Reviewed By |
| --- | --- | --- | --- | --- |
| HU73 | Register a New User | As a new visitor, I want to register an account with my personal information and secure password so that I can access the pet adoption platform. | Anggel Leal | Pendiente |
| HU74 | View and Update User Profile | As an authenticated user, I want to view and edit my personal contact information so that my profile remains accurate and up to date. | Anggel Leal | Pendiente |
| HU75 | Display User Directory with Filters | As a system administrator, I want to view all registered users and filter them by role or status so that I can manage platform accounts efficiently. | Anggel Leal | Pendiente |
| HU76 | Deactivate or Delete User Account | As a system administrator, I want to remove or deactivate an inactive user account so that platform records remain clean and secure. | Anggel Leal | Pendiente |

## Message

| ID | Name | Description | Specified By | Reviewed By |
| --- | --- | --- | --- | --- |
| HU77 | Send Message Between Users | As an adopter or shelter member, I want to send a direct message to another user so that I can communicate questions or updates about an adoption. | Anggel Leal | Pendiente |
| HU78 | View Conversation Inbox | As a user, I want to view my conversation history and inbox so that I can track all messages sent and received. | Anggel Leal | Pendiente |
| HU79 | Mark Message as Read | As a recipient of a message, I want to mark unread messages as read so that I can keep track of pending inquiries. | Anggel Leal | Pendiente |
| HU80 | Delete Message Logically | As a conversation participant, I want to delete a message from my conversation view so that it no longer clutters my chat history. | Anggel Leal | Pendiente |

## AdoptionRequest

| ID | Name | Description | Specified By | Reviewed By |
| --- | --- | --- | --- | --- |
| HU81 | Submit an Adoption Request | As an adopter, I want to submit an adoption request for an available pet including my justification so that the shelter can evaluate my application. | Anggel Leal | Pendiente |
| HU82 | View My Adoption Requests | As an adopter, I want to view the list and real-time status of all my submitted adoption requests so that I can track their review progress. | Anggel Leal | Pendiente |
| HU83 | Review and Process Adoption Request | As a shelter administrator, I want to approve or reject pending adoption requests so that the pet can proceed to the adoption or trial stage. | Anggel Leal | Pendiente |
| HU84 | Cancel Pending Adoption Request | As an adopter, I want to cancel a request that is still in pending status so that the shelter knows I will not proceed with the adoption. | Anggel Leal | Pendiente |

## Return

| ID | Name | Description | Specified By | Reviewed By |
| --- | --- | --- | --- | --- |
| HU85 | Register a Pet Return | As an adopter or shelter manager, I want to register the return of an adopted pet with a detailed justification so that the shelter can process its re-entry. | Anggel Leal | Pendiente |
| HU86 | Consult Pet Returns List | As a shelter administrator, I want to view all pet returns with filter options so that I can monitor return rates and animal welfare. | Anggel Leal | Pendiente |
| HU87 | View Pet Return Details | As a shelter staff member, I want to inspect the complete details and history of a return record so that I can evaluate the pet's condition. | Anggel Leal | Pendiente |
| HU88 | Update Return Reason and Finalize Re-entry | As a shelter administrator, I want to update the return reason and finalize the return process so that the pet becomes available for re-adoption. | Anggel Leal | Pendiente |

---

# User Stories Detail and Mock up: User, Message, AdoptionRequest, Return

## User

| Element | Description |
| :--- | :--- |
| **HU73 - Register a New User** | **As a** new visitor, **I want to** register an account with my personal information and secure password **so that** I can access the pet adoption platform. |
| **Acceptance criteria** | - **Given** all required fields (first name, last name, email, password, phone) are provided with valid formats, **when** the user clicks "Crear cuenta", **then** a new user record is created with HTTP 201 Created and the user is redirected.<br>- **Given** the email address is already registered in the system, **when** the user submits the registration form, **then** the system prevents creation and displays the error message "El correo ya está registrado".<br>- **Given** the entered password is shorter than 8 characters, **when** submitting the form, **then** an error message "La contraseña debe tener al menos 8 caracteres" is displayed.<br>- **Given** any mandatory field is missing, **when** the form is submitted, **then** validation errors are displayed for each missing field. |
| **Mockup** | <img width="2560" height="1664" alt="HU73" src="https://github.com/user-attachments/assets/b14e1cc4-7b3b-464f-a7fd-ef7fd3088f49" /> |

| Element | Description |
| :--- | :--- |
| **HU74 - View and Update User Profile** | **As an** authenticated user, **I want to** view and edit my personal contact information **so that** my profile remains accurate and up to date. |
| **Acceptance criteria** | - **Given** the user is authenticated, **when** they open their profile page, **then** their personal details (name, email, phone, role) are loaded and displayed.<br>- **Given** the user modifies valid contact information (phone, names) and clicks "Guardar Cambios", **then** the changes are saved and a confirmation message is shown.<br>- **Given** the user enters an invalid email format or empty required fields, **when** clicking "Guardar Cambios", **then** the system displays the corresponding validation error without saving.<br>- **Given** the user cancels the editing process, **then** all unsaved modifications are discarded. |
| **Mockup** | <img width="2560" height="1664" alt="HU74" src="https://github.com/user-attachments/assets/cecd8170-9ca9-404e-aca7-fa172fe2ddca" /> |

| Element | Description |
| :--- | :--- |
| **HU75 - Display User Directory with Filters** | **As a** system administrator, **I want to** view all registered users and filter them by role or status **so that** I can manage platform accounts efficiently. |
| **Acceptance criteria** | - **Given** registered users exist in the system, **when** the administrator accesses the user management directory, **then** all users are listed with their full name, email, phone, role, and status.<br>- **Given** the administrator filters by role (Adopter, Shelter Admin, Veterinarian) or searches by name/email, **when** applying the filter, **then** only matching user records are displayed.<br>- **Given** no users match the search criteria, **when** searching, **then** a message indicating that no users were found is displayed.<br>- **Given** the user lacks administrative privileges, **when** attempting to access the directory, **then** access is denied with an HTTP 403 Forbidden error. |
| **Mockup** | <img width="2560" height="1664" alt="HU75" src="https://github.com/user-attachments/assets/4e75f1f2-0b59-41f7-ad34-67e31c89eb5a" /> |

| Element | Description |
| :--- | :--- |
| **HU76 - Deactivate or Delete User Account** | **As a** system administrator, **I want to** remove or deactivate an inactive user account **so that** platform records remain clean and secure. |
| **Acceptance criteria** | - **Given** an existing user account with no active dependencies, **when** the administrator confirms deletion, **then** the account is removed with HTTP 204 No Content.<br>- **Given** the user has associated active messages or adoption processes, **when** attempting deletion, **then** the system prevents deletion and returns an HTTP 412 Precondition Failed explaining the dependency.<br>- **Given** the administrator clicks "Cancelar" in the confirmation modal, **then** the account is not deleted and remains active.<br>- **Given** the target user does not exist in the database, **when** attempting deletion, **then** an HTTP 404 Not Found error is returned. |
| **Mockup** | <img width="2560" height="1664" alt="HU76" src="https://github.com/user-attachments/assets/6c3e5ff4-ad6e-41df-8d2b-3ac0a87b47f5" /> |

---

## Message

| Element | Description |
| :--- | :--- |
| **HU77 - Send Message Between Users** | **As an** adopter or shelter member, **I want to** send a direct message to another user **so that** I can communicate questions or updates about an adoption. |
| **Acceptance criteria** | - **Given** valid sender, receiver, and content (1 to 1000 characters), **when** the user clicks "Enviar Mensaje", **then** the message is saved with timestamp, read status false, and returns HTTP 201 Created.<br>- **Given** the message text is empty or exceeds 1000 characters, **when** sending, **then** the system displays a validation error and prevents delivery.<br>- **Given** the recipient user does not exist, **when** attempting to send, **then** the system displays an error indicating the recipient was not found.<br>- **Given** a user attempts to send a message to themselves, **when** submitting, **then** the system rejects the operation with an error. |
| **Mockup** | <img width="2560" height="1664" alt="HU77" src="https://github.com/user-attachments/assets/81f23c97-d082-4f96-86e4-1dea5fd56ee9" /> |

| Element | Description |
| :--- | :--- |
| **HU78 - View Conversation Inbox** | **As a** user, **I want to** view my conversation history and inbox **so that** I can track all messages sent and received. |
| **Acceptance criteria** | - **Given** the authenticated user, **when** accessing the messages section, **then** all active conversations are displayed ordered by most recent message.<br>- **Given** unread messages exist in a conversation, **when** viewing the list, **then** an unread badge indicator is shown.<br>- **Given** the user selects a conversation, **when** opening the thread, **then** all messages exchanged between both users are displayed chronologically.<br>- **Given** the user has no conversations, **when** opening the section, **then** an empty state illustration with an informative notice is shown. |
| **Mockup** | <img width="1279" height="832" alt="HU78" src="https://github.com/user-attachments/assets/f1ef9a9d-88b4-4d79-9e0e-c9368635d5dc" /> |

| Element | Description |
| :--- | :--- |
| **HU79 - Mark Message as Read** | **As a** recipient of a message, **I want to** mark unread messages as read **so that** I can keep track of pending inquiries. |
| **Acceptance criteria** | - **Given** an unread message where the user is the recipient, **when** the user opens or views the message thread, **then** its status updates to read (`isRead: true`).<br>- **Given** the user is the sender of the message, **when** attempting to mark it as read, **then** the system does not allow changing the status.<br>- **Given** the message does not exist, **when** updating its read state, **then** an HTTP 404 Not Found error is returned.<br>- **Given** the message is already marked as read, **when** opened again, **then** its state remains read without throwing errors. |
| **Mockup** | <img width="1279" height="832" alt="HU79" src="https://github.com/user-attachments/assets/55957b26-57ba-4eb9-8b95-880fc179220c" /> |

| Element | Description |
| :--- | :--- |
| **HU80 - Delete Message Logically** | **As a** conversation participant, **I want to** delete a message from my conversation view **so that** it no longer clutters my chat history. |
| **Acceptance criteria** | - **Given** a message in the conversation, **when** the user clicks "Eliminar mensaje" and confirms, **then** the message is logically hidden for that user (`deletedBySender` or `deletedByReceiver: true`).<br>- **Given** both sender and receiver have logically deleted the message, **then** the message is permanently cleaned from the database.<br>- **Given** the user is neither the sender nor the recipient of the message, **when** attempting to delete it, **then** access is denied.<br>- **Given** the user cancels the deletion dialog, **then** the message remains unchanged in the conversation. |
| **Mockup** | <img width="1279" height="832" alt="HU80" src="https://github.com/user-attachments/assets/08bf0a5e-631a-41d6-9a8c-74ba9c5f5793" /> |

---

## AdoptionRequest

| Element | Description |
| :--- | :--- |
| **HU81 - Submit an Adoption Request** | **As an** adopter, **I want to** submit an adoption request for an available pet including my justification **so that** the shelter can evaluate my application. |
| **Acceptance criteria** | - **Given** an available pet and a registered adopter, **when** the adopter submits the form with motivation/justification, **then** a new request is created with status PENDING and HTTP 201 Created.<br>- **Given** the adopter already has an active pending request for the same pet, **when** submitting again, **then** the system prevents submission with an HTTP 412 Precondition Failed error.<br>- **Given** the justification field is empty, **when** submitting, **then** a validation error message is shown.<br>- **Given** the requested pet does not exist or is already adopted, **when** submitting, **then** the system rejects the request with an explanatory message. |
| **Mockup** | <img width="1279" height="832" alt="HU81" src="https://github.com/user-attachments/assets/8cda0bf6-07a4-4c78-8184-8aa4849b4eb1" /> |

| Element | Description |
| :--- | :--- |
| **HU82 - View My Adoption Requests** | **As an** adopter, **I want to** view the list and real-time status of all my submitted adoption requests **so that** I can track their review progress. |
| **Acceptance criteria** | - **Given** the authenticated adopter has submitted requests, **when** navigating to "Mis Solicitudes", **then** all their requests are listed with pet details, date, and current status (PENDING, APPROVED, REJECTED).<br>- **Given** a request is selected, **when** clicking on it, **then** full application details and shelter comments are shown.<br>- **Given** the adopter has not submitted any adoption requests, **when** accessing the view, **then** a message indicating no requests have been submitted is displayed.<br>- **Given** network or server connectivity issues occur, **when** querying the list, **then** an appropriate error feedback notification is displayed. |
| **Mockup** | <img width="1279" height="832" alt="HU82" src="https://github.com/user-attachments/assets/c67194bb-8b2b-41a9-9ae6-a62d59aea60a" /> |

| Element | Description |
| :--- | :--- |
| **HU83 - Review and Process Adoption Request** | **As a** shelter administrator, **I want to** approve or reject pending adoption requests **so that** the pet can proceed to the adoption or trial stage. |
| **Acceptance criteria** | - **Given** a request in PENDING status, **when** the administrator reviews the application and clicks "Aprobar", **then** the status updates to APPROVED and a notification is sent to the adopter.<br>- **Given** a request in PENDING status, **when** the administrator selects "Rechazar" and provides feedback, **then** the status updates to REJECTED.<br>- **Given** a request is already in APPROVED or REJECTED status, **when** attempting to revert it back to PENDING, **then** the system rejects the operation with an HTTP 412 Precondition Failed error.<br>- **Given** the request ID does not exist, **when** updating its status, **then** an HTTP 404 Not Found error is returned. |
| **Mockup** | <img width="1279" height="832" alt="HU83" src="https://github.com/user-attachments/assets/d0a530c8-5810-4676-a721-a63f231c4d99" /> |

| Element | Description |
| :--- | :--- |
| **HU84 - Cancel Pending Adoption Request** | **As an** adopter, **I want to** cancel a request that is still in pending status **so that** the shelter knows I will not proceed with the adoption. |
| **Acceptance criteria** | - **Given** an adoption request belonging to the adopter in PENDING status, **when** the user clicks "Cancelar Solicitud" and confirms, **then** the request is deleted or canceled with HTTP 204 No Content.<br>- **Given** the adoption request has already been APPROVED or REJECTED, **when** attempting cancellation, **then** the system prevents deletion with an HTTP 412 Precondition Failed error.<br>- **Given** the user cancels the confirmation modal, **then** the request remains intact in PENDING status.<br>- **Given** the user attempting cancellation is not the owner of the request, **then** access is denied with an HTTP 403 Forbidden error. |
| **Mockup** | <img width="1279" height="832" alt="HU84" src="https://github.com/user-attachments/assets/308b0338-5494-4435-b984-abc09cf7d565" /> |

---

## Return

| Element | Description |
| :--- | :--- |
| **HU85 - Register a Pet Return** | **As an** adopter or shelter manager, **I want to** register the return of an adopted pet with a detailed justification **so that** the shelter can process its re-entry. |
| **Acceptance criteria** | - **Given** an adoption in FINALIZED status and a valid justification, **when** the user submits the return form, **then** the return record is created with HTTP 201 Created and the pet status is updated for re-entry.<br>- **Given** the pet has already been registered as returned, **when** attempting to create another return for the same adoption, **then** the system rejects it with an HTTP 412 Precondition Failed error.<br>- **Given** the adoption is not yet FINALIZED (e.g. in trial or pending), **when** attempting to register a return, **then** the system returns an error.<br>- **Given** the justification field is empty, **when** submitting the form, **then** a validation error message is displayed. |
| **Mockup** | <img width="1279" height="832" alt="HU85" src="https://github.com/user-attachments/assets/6c57a270-24f0-491f-b385-4dfd3e22ce4d" /> |

| Element | Description |
| :--- | :--- |
| **HU86 - Consult Pet Returns List** | **As a** shelter administrator, **I want to** view all pet returns with filter options **so that** I can monitor return rates and animal welfare. |
| **Acceptance criteria** | - **Given** return records exist in the shelter, **when** the administrator accesses the returns section, **then** all return entries are displayed with pet name, adopter, return date, and reason.<br>- **Given** the administrator filters by pet name or date range, **when** applying the filter, **then** only matching return records are displayed.<br>- **Given** no return records match the applied filters, **when** searching, **then** an empty state with an informative message is displayed.<br>- **Given** the user does not have shelter administrator permissions, **when** requesting the list, **then** access is denied. |
| **Mockup** | <img width="1279" height="832" alt="HU86" src="https://github.com/user-attachments/assets/2cd63640-d35e-46d5-8ec3-a4c0e216188e" /> |

| Element | Description |
| :--- | :--- |
| **HU87 - View Pet Return Details** | **As a** shelter staff member, **I want to** inspect the complete details and history of a return record **so that** I can evaluate the pet's condition. |
| **Acceptance criteria** | - **Given** an existing return record, **when** the user selects it from the list, **then** complete information is displayed (adoption history, adopter profile, pet profile, detailed reason, and date).<br>- **Given** the return record identifier does not exist, **when** querying the details, **then** the system displays an HTTP 404 Not Found error.<br>- **Given** medical or behavioural notes are attached to the return, **when** viewing details, **then** those observations are presented clearly. |
| **Mockup** | <img width="1279" height="832" alt="HU87" src="https://github.com/user-attachments/assets/2339d71c-51fd-4a1f-8c44-a8168b38827a" /> |

| Element | Description |
| :--- | :--- |
| **HU88 - Update Return Reason and Finalize Re-entry** | **As a** shelter administrator, **I want to** update the return reason and finalize the return process **so that** the pet becomes available for re-adoption. |
| **Acceptance criteria** | - **Given** an existing return record and updated justification notes, **when** the administrator clicks "Guardar Cambios", **then** the record is updated with HTTP 200 OK.<br>- **Given** the administrator confirms the pet's physical re-entry, **when** finalizing the process, **then** the pet's shelter status updates to AVAILABLE for adoption.<br>- **Given** the user attempts to delete a return record, **when** sending the request, **then** the system prevents deletion with an HTTP 412 Precondition Failed to preserve historical audit traceability.<br>- **Given** the return record does not exist, **when** attempting an update, **then** an HTTP 404 Not Found error is returned. |
| **Mockup** | <img width="1279" height="832" alt="HU88" src="https://github.com/user-attachments/assets/7c6ab337-b1e6-47f4-97c3-d1562ff21eea" /> |
