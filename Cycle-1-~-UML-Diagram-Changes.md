# UML Diagram Changes

The UML diagram was updated to resolve the ambiguities and inconsistencies identified in the previous version, while also adding some missing business-related details.

<img width="3911" height="1693" alt="petadoptioncouple Class diagram" src="https://github.com/user-attachments/assets/676b83e6-39ba-4ff5-8745-c5725a42c52c" />


## 1. Removed duplicated attributes from `TrialCohabitionRequest` and `AdoptionRequest`

The attributes `requestId`, `status`, `date`, and `description` were removed from both `TrialCohabitionRequest` and `AdoptionRequest`.

These attributes were previously declared again in the subclasses even though they are already inherited from `Request`. The updated diagram therefore leaves both classes without their own attributes and relies on inheritance from `Request`.

This avoids unnecessary duplication and keeps the inheritance relationship cleaner.

> **Implementation note:** If `AdoptionRequest` has already been implemented, its class should not redeclare these attributes. They should be inherited from `Request`.


## 2. Added explicit multiplicity to `Request.observers`

The association previously displayed only:

`ObserverRequest&Adoption`

It now explicitly specifies the multiplicity:

`ObserverRequest&Adoption [1..*]`

This indicates that a `Request` must have **at least one registered observer**. The previous version did not make it clear whether zero observers were allowed.


## 3. Resolved the ambiguity around `Photo`

The previous diagram contained a manually added red question mark around the `Photo` relationship, indicating an unresolved ambiguity.

The updated diagram now shows two explicit associations:

* `Photo` → `Pet`: for photos associated with a pet's profile.
* `Photo` → `Shelter`: for photos and videos of the shelter's facilities, as required by the project specification.

This resolves the ambiguity regarding which entities can be associated with a `Photo`.


## 4. Expanded the `Notification` class

The `Notification` class was made more explicit.

Previously, `notificationChannel` appeared only as a standalone association label. It is now represented as an explicit class attribute:

`+ channel : NotificationChannel`

Additionally, the following attribute was added:

`+ sent : boolean`

This allows the system to distinguish between a notification that was created and one that was actually sent.


## 5. Added read-status tracking to `Message`

The `Message` class now includes:

`- isRead : string`

This attribute provides information about whether a message has been read.

> **Note:** The attribute is currently typed as `string`. It may be worth confirming with Leal whether this was intentional or a mistake, since semantically `isRead` would normally be represented as a `boolean`, similarly to `sent` in `Notification`.


## 6. Corrected a typo in `Pet`

The following attribute name was corrected:

`Pet.requeriedSpace` → `Pet.requiredSpace`

If the previous name has already been used in any getter, setter, or other implementation code, it should be reviewed and updated accordingly.


## Summary

Overall, the new UML version resolves the main issues that were identified in the previous diagram:

* Removed duplicated attributes from `Request` subclasses.
* Clarified the minimum number of observers for a `Request`.
* Resolved the ambiguity around `Photo`.
* Corrected the `requiredSpace` typo.
* Added additional business details to `Notification` and `Message`.



