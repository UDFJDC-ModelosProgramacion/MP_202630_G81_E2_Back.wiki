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
  2. Conormation of Registration
  3. Error in Registration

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

### HU17 – Delete an event

* **Description:** As a shelter administrator, I want to delete an upcoming event that was cancelled so that it stops being shown in the calendar.
* **Acceptance criteria:**
  1. Pressing delete opens a confirmation with the event's name and date that warns the action cannot be undone.
  2. If it is deleted (204), a confirmation is shown and the event disappears from the shelter's agenda and the general calendar.
  3. An event whose date has already passed cannot be deleted. The front disables the action and, if the backend rejects it, shows "An event whose date has already passed cannot be deleted, in order to preserve the shelter's activity history".
  4. If the event or the shelter does not exist, "Event not found" or "Shelter not found" is shown. If the ids are not valid, "Event id is not valid" or "Shelter id is not valid" is shown. If the event does not belong to the shelter, "The event is not associated with the shelter" is shown.
  5. Only the shelter administrator sees the delete option.
  6. Meets CT1 to CT4.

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

### HU21 – Delete a vaccine

* **Description:** As a shelter administrator, I want to delete a vaccine registered by mistake so that I can correct the pet's vaccination record.
* **Acceptance criteria:**
  1. Pressing delete opens a confirmation with the vaccine's name and administration date that warns the action cannot be undone.
  2. If it is deleted (204), a confirmation is shown and the vaccine disappears from the record.
  3. If the pet has already been adopted, with a finalized adoption, "A vaccine that is part of the medical history of an already adopted pet cannot be deleted" is shown.
  4. If the vaccine or the record does not exist, "Vaccine not found" or "Vaccination record not found" is shown. If the ids are not valid, "Vaccine id is not valid" or "Vaccination record id is not valid" is shown. If the vaccine does not belong to the record, "The vaccine is not associated with the vaccination record" is shown.
  5. Only the shelter administrator sees the delete option.
  6. Meets CT1 to CT4.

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