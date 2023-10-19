# System Description

Mister ED is a system designed to address the challenges faced by crowded and overloaded emergency departments. Its goal is to provide satisfactory service to patients while concurrently reducing stress and simplifying the tasks of emergency department staff. Patients, nurses, and doctors can register and log in to the system. Once logged in, patients are able to check the load of all emergency departments (EDs) in their area. Patients who feel unwell and believe they need to visit an ED can undergo a virtual triage as a quicker route to see whether an ED visit is necessary or if taking another path is more suitable, such as going to a regular clinic (GP), taking over the counter medication or contacting the nurse/clinician hotline over the phone or internet. This saves time for both the patient and the emergency departments. 

However, if the virtual triage still indicates the need to visit the ED, patients can book an appointment online from their homes, rather than spending hours in the ED, and wait until they are notified it is time for their appointment. For some patients, virtual triage may not be sufficient enough, and they need to go for an in-person triage. During the in-person triage, a nurse can assess whether the patient should take an alternative course of action or if a an ED visit is necessary. If it is determined that the patient must visit the ED, an appointment will be booked for them and they can return home until it is time to see them.

# Use Case View



## Use Case Diagram
![UML Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/UML_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2FUML_Diagram.drawio.png)

***

## Use Cases

***

### **Use Case #1: A patient completes a virtual triage and checks ED loads for an in person triage** 

**Description:**
A patient undergoes a virtual triage which results in the need of an in-person triage, so the patient checks the ED loads to see which of the nearby ED's are available

**Actors:**
Patient 

**Assumptions:**
1. Patient has a device, Internet and a Mister ED account.
2. Available transportation to reach ED

**Steps:**
1. Patient opens Mister ED website.
2. Patient logs in.
a. IF patient doesn’t have a Mister ED account THEN patient creates a new account and logs in.
3. Patient goes through virtual triage.
a. Patient answers virtual triage questions.
4. It is determined that the patient needs to go through an in-person triage at the ED.
5. Patient is directed to see nearby ED’s and their loads and choose one of them.


**Variations:**

4. After the virtual triage, if the patient's case is very urgent then they might be asked to come to a specific ED right away without having to check for ED loads

**Non-function: (optional)**

**Issues:**
1. would the in-person triage situation be similar to visiting the ED in which the patient would still have to wait for to log before it is decided on what path they should take?

***

### **Use Case #2: Patient logs in, completes a virtual triage, checks the ED loads and books an appointment** 

**Description:**
An end to End use case in which the user logs in and completes a virtual triage and then it is decided that the patient needs to visit the ED so they check the ED loads and book an books an appointment

**Actors:**
Patient

**Assumptions:**
1. Patient can use MISTER ED
2. Patient would be classified as CTAS3 by MISTER ED

**Steps:**
1. Patient enters MISTER ED site
2. Patient Logs into their account: If no account exists, patient registers one then logs in
3. Patient enters the Virtual Triage
4. Patient is asked questions about their condition
5. Patient answers questions
6. Virtual Triage determines the Patient needs to visit ED
7. MISTER ED routes Patient to ED process
8. Patient is shown the best ED to visit
9. Patient chooses an ED
10. Patient uses Book Appointment Online for the chosen ED
11. Patient is given confirmation of their appointment
12. Patient can now visit the ED at the appointed time

**Variations:**

For a more serious CTAS 3 Patient:

7. Patient Is told to report to the chosen ED for an in person triage, ED is sent data from virtual triage session
8. MISTER ED is not used after this point
9. Patient can be admitted directly to the ED after their in person triage

**Non-function: (optional)**

**Issues:**
1. Would a more serious case Patient be better served by referring them to call 911? 

***

###  **Use Case #3: Patient logs in, undergoes a virtual triage but doesn't need to visit the ED after** 

**Description:**
Patient uses Mister ED, goes through virtual triage, and the result shows that they don't need to visit the ED. They might just need an on counter medication, etc.

**Actors:**
Patient

**Assumptions:**
1. Patient has a device and can connect to the internet.

**Steps:**
1. Patient enters Mister ED site
2. Patient Logs into their account: If no account exists, patient creates one then logs in
3. Patient enters the Virtual Triage
4. Patient is asked questions about their condition
5. Patient answers questions
6. Virtual Triage determines the Patient is to take over the counter medication

**Variations: (optional)**

**Non-function: (optional)**

**Issues:**
1. Can a patient be told that they need to urgently come to the ED, and then it is discovered that this was an incorrect system interpretation of their case?
***

###  **Use Case #4: Patient contacts nurse/clinician** 

**Description:**
Patient uses Mister ED, goes through triage, and contacts nurse/clinician.

**Actors:**
Patient, Nurse

**Assumptions:**
1. Patient and nurse have a device and can connect to the internet.

**Steps:**
1. Patient enters Mister ED site
2. Patient Logs into their account: If no account exists, patient creates one then logs in
3. Patient enters the Virtual Triage
4. Patient is asked questions about their condition
5. Patient answers questions
6. Virtual Triage determines the Patient is to contact nurse/clinician
7. Nurse connects virtually to the Patient: if the nurse is not already logged into Mister ED, nurse will log in. 

**Variations: (optional)**

**Non-function: (optional)**

**Issues:**
1. If Mister ED has a long queue to contact nurse/clinician, can the patient schedule a call time for later? 
***

###  **Use Case #5: Patient books an ED appointment without a Mrs. ED account** 

**Description:**
A patient goes onto Mrs ED website and books an appointment to the ED.

**Actors:**
Patient

**Assumptions:**
1. Patient has a device, and Internet access
2. Transportation to reach ED

**Steps:**
1. Patient accesses Mrs ED website as a guest user.
2. Patient inputs their location to Mrs ED.
3. Patient selects their desired ED.
4. Patient selects their appointment time and enters their information (name, email, etc).
5. Patient receives an appointment confirmation email.
6. Patient waits for their planned appointment time.
7. Patient goes to the ED for planned time.

**Variations: (optional)**

**Non-function: (optional)**

**Issues:**
If the condition worsens while at home, the patient is far away from care.
***

###  **Use Case #6: CTAS2 Patient uses Virtual Triage** 

**Description:**
A Patient who requires emergent care and immediate medical intervention uses MISTER ED, the Patient is told to call 911 or go to an ED immediately

**Actors:**
Patient

**Assumptions:**
1. Patient can use MISTER ED
2. Patient would be classified as CTAS2 by MISTER ED

**Steps:**
1. Patient enters MISTER ED site
2. Patient Logs into their account: If no account exists, patient registers one then logs in
3. Patient enters the Virtual Triage
4. Patient is asked questions about their condition
5. Patient answers questions
6. Virtual Triage determines the Patient is CTAS2
7. MISTER ED directs Patient to call 911 immediately
8. IF this is not possible, MISTER ED routes Patient to ED process
9. Patient is shown the best ED to visit
10. Patient chooses an ED
8. Patient Is told to report to the chosen ED for an in person triage, ED is sent data from virtual triage session
9. MISTER ED is not used after this point
10. Patient can be admitted directly to the ED after their in person triage

**Variations: (optional)**

**Non-function: (optional)**

**Issues:**
1. Can MISTER ED call 911 for the patient if needed through VOIP?

***

# Contributions

Salma: Use case diagram, System description, Use case 1

Emila: Use case diagram, Use case 3, Use case 4

Oliver: Use case diagram, Use case 2, Use case 6

Kai: Use case diagram and integration, Repo/wiki setup

Julian: Use case 5