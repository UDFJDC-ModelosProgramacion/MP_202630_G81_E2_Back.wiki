# Incorporation of the Observer Pattern

## Summary

Building on the Strategy pattern incorporated in the previous stage, our team reviewed the model, looking for points where an object's state change should propagate to several independent objects without them being tightly coupled, thus enabling the implementation of the Observer design pattern. Four Subject-Observer pairs were identified in two subsystems: how a request's state change reaches the parties that sent or manage it, how a pet's availability reacts to a return, and how medical follow-up information reaches the responsible individuals. In all cases, the Subject notifies through a generic interface, allowing new observers to be added later without modifying the Subject itself.

<img width="3911" height="1693" alt="petadoptioncouple Class diagram" src="https://github.com/user-attachments/assets/b45b0a20-3bb8-4e6e-8097-1659a564d80c" />

<img width="1592" height="668" alt="image" src="https://github.com/user-attachments/assets/600ed1d1-a60c-4baa-8f89-249e40afb84f" />

<img width="775" height="876" alt="image" src="https://github.com/user-attachments/assets/4a6aaf2a-e2ee-43f2-bba0-7aad029d2194" />


## 1. `Request` → `Adoptor` / `Shelter`

**Applicable to:** `TrialFosteringRequest`, `AdoptionRequest`

<img width="965" height="506" alt="FirstDiagram" src="https://github.com/user-attachments/assets/dcf2761b-1958-44b6-ac7e-df8eb05c9c45" />

Both `Adoptor` and `Shelter` need to know when the status of a request changes, but for different reasons: `Adoptor` submitted the request and is waiting for a decision, while `Shelter` manages the pet inventory and pending requests. Instead of `Request` calling methods specific to each interested class—which would tightly couple it to both—`Request` implements `Subject`, and both observers implement a generic `update()` method. Therefore, `Request` notifies without knowing what each observer does with the information.


## 2. `Return` → `Pet`

**Applicable to:** `Return`

<img width="574" height="486" alt="SecondDiagram" src="https://github.com/user-attachments/assets/1226199b-b228-440d-bd7b-8a41476e0266" />


The project statement explicitly indicates that when a pet is returned, *"its profile will automatically update to indicate that it is available for adoption again."*. This reaction is explicitly stated, not implied: `Pet` must react automatically whenever a `Return` is registered, without `Return` needing to know how `Pet` internally updates its availability.

## 3. `MedicalEvent` → `Veterinarian`

**Applicable to:** `MedicalEvent`

<img width="599" height="486" alt="ThirdDiagram" src="https://github.com/user-attachments/assets/6903fbd5-d4ea-4239-af7b-4867636b81a0" />

The requirements state that the veterinarian assigned to a pet *"will have access to updates provided by the adopter, such as additional medical events or changes in the pet's condition."*. The veterinarian must be notified every time a new medical event is recorded, regardless of whether it was created by the adopter or the shelter. Therefore, the medical event notification system uses the observer interface instead of requiring the veterinarian to check for changes.

## 4. Follow-up → Veterinarian / Adopter

**Applicable to:** Follow-up

<img width="681" height="601" alt="FourDiagram" src="https://github.com/user-attachments/assets/6337fa76-1535-484b-a693-956a515aa5ba" />

Post-adoption follow-up observations are relevant to both the veterinarian, responsible for regular check-ups, and the adopter, who lives with the pet daily. Both must be informed when a new observation is recorded in the follow-up system, without requiring separate logic for each.

## Summary

| Subject | Observer(s) | Reason for notification |
|---|---|---|
| Application (Trial Foster Care Application, Adoption Application) | Adopter, Shelter | Team Inference |
| Return | Pet | Explicit Requirements |
| Medical Event | Veterinarian | Explicit Requirements |
| Follow-up | Veterinarian, Adopter | Team Inference |


> Last modified: 08/23/2026