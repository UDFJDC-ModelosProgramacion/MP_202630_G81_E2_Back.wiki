# Incorporation of the Strategy pattern

## Overview

Following the consolidated conceptual model from Cycle 1, the team reviewed each class looking for **real behavioral variation** rather than inserting design patterns for their own sake. Four points in the domain were identified where an operation's algorithm genuinely changes depending on context, making them suitable candidates for the **Strategy pattern**: how a trial cohabitation is evaluated, how adopter–pet compatibility is judged, how return eligibility is validated, and how a notification is delivered.

<img width="2842" height="1348" alt="PetAdoptionCompleteDIagram" src="https://github.com/user-attachments/assets/46c60176-0a82-4908-b5cc-ce099dff279f" />


## 1. `EvaluationStrategy`

**Applies to:** `TrialCohabition`

<img width="1276" height="527" alt="image" src="https://github.com/user-attachments/assets/6ad4369e-765d-4313-b0b0-d2c04f5a5503" />


`TrialCohabition` needs to determine whether a trial cohabitation was successful, but the evaluation criteria depend on who performs it: a `Veterinarian` may rely on clinical judgment about the pet's adaptation, while a `Shelter` may apply a formal checklist (minimum cohabitation days, absence of complaints, housing conditions). These represent two distinct algorithms for the same operation, not simple data variations.

## 2. `CompabilityLevel`

**Applies to:** `AdoptionRequest`

<img width="1107" height="384" alt="image" src="https://github.com/user-attachments/assets/7895e314-36bc-4b4b-a514-c9ce55669406" />

When evaluating an `AdoptionRequest`, the system must determine whether the adopter and the pet are compatible, comparing attributes such as `hasChildren`, `hasOtherPets`, and `housingType` (adopter) against `compabilityChildrens`, `compabilityOtherPets`, and `requiredSpace` (pet). How strict this comparison is can vary: a strict strategy (`StrictCompability`) might require every criterion to match, while a flexible one (`FlexibleCompability`) might tolerate a single mismatch.

## 3. `ReturnPolicy`

**Applies to:** `Return`

<img width="631" height="685" alt="image" src="https://github.com/user-attachments/assets/e5fde36e-4012-4452-9e89-b4a741bd53d6" />


The project statement explicitly states that a pet may be returned to the shelter *"provided that the shelter's policies are observed"* — confirming, directly from the domain, that return policies vary by shelter. Some may require a minimum time window since the adoption (`TimeWindowPolicy`); others may condition the return on the pet's health status (`HealthConditionPolicy`).

## 4. `NotificationChannel`

**Applies to:** `Notification`

<img width="712" height="255" alt="image" src="https://github.com/user-attachments/assets/db80079b-604d-459f-8366-05a4270af86c" />

The system must send automatic notifications about trial cohabitation appointments, vaccination record updates, and medical event follow-ups, and the requirements do not restrict delivery to a single mechanism. `NotificationChannel` encapsulates the sending algorithm, with concrete implementations for email (`EmailNotification`), SMS (`SMSNotification`), and push notifications (`PushNotification`).


## Summary

| Strategy | Client class | Concrete strategies | Basis for variation |
|---|---|---|---|
| `EvaluationStrategy` | `TrialCohabition` | `VeterinarianEvaluation`, `ShelterEvaluation` | Team inference |
| `CompabilityLevel` | `AdoptionRequest` | `StrictCompability`, `FlexibleCompability` | Team inference | 
| `ReturnPolicy` | `Return` | `TimeWindowPolicy`, `HealthConditionPolicy` | Explicit in requirements |
| `NotificationChannel` | `Notification` | `EmailNotification`, `SMSNotification`, `PushNotification` | Architectural decision |


> Last Modification: 08/22/2026