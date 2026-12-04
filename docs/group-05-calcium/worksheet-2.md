# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 | Student | A learner who needs to complete the school clearance. |
| 2 | Personnel | Authorized school personnel responsible for checking requirements and signing clearances. |
| 3 | Clearance | Contains the required personnel signatures and keeps track of the student's pending clearance requirements and overall clearance status. |
| 4 | Clearance Requirement | A requirement that a student must fulfill before the personnel responsible can approve their clearance. |
| 5 | Signature | Records the approval given by authorized school personnel for a specific section of the student's clearance. |
| 6 | Clearance Status | Indicates whether the student's clearance is pending or completed. |
| 7 | Subject | Represents the subject associated with a clearance requirement, if applicable. |
| 8 | Department | Represents the school department responsible for certain clearance requirements. |

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 | Personnel | signs | Clearance |
| 2 | Personnel | views | Clearance Requirement |
| 3 | Student | has | Clearance |
| 4 | Student | views | Clearance |
| 5 | Student | views | Clearance Requirement |
| 6 | Clearance | records | Signature |
| 7 | Personnel | updates | Clearance Requirement |
| 8 | Student | checks | Clearance Status |
| 9 | Clearance Requirement | belongs to | Subject |
| 10 | Personnel | belongs to | Department |
| 11 | Clearance | tracks | Clearance Requirement |
| 12 | Personnel | provides | Signature |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 | Student | Represents the student(s). |
| 2 | Personnel | Represents school personnel whose signatures are required for clearance. |
| 3 | Clearance | Represents the student's school clearance. |
| 4 | ClearanceRequirement | 	Represents the specific requirements that a student must fulfill before their clearance can be approved by the corresponding school personnel. |
| 5 | Signature | Represents the approval given by school personnel. |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Student

**Purpose:**  
Owns and keeps track of the student's clearance.

#### Attributes

| Attribute | Description |
|---|---|
| Name | The student's name. |
| Student_ID | The student's identification number. |
| Status | Indicates whether the student's clearance is pending or completed. |
| Pending_requirements | A list of the specific clearance requirements that the student must fulfill. |
| Clearance | Contains the required personnel signatures and unsigned clearance sections. |

#### Methods

| Method Name | What does it do? |
|---|---|
| view_clearance() | Displays the student's clearance. |
| view_requirements() | Displays the student's pending clearance requirements. |
| check_clearancestatus() | Checks the student's clearance status. |
| view_pendingsignatures() | Displays the remaining signatures needed. |

---

### Class No. 2

**Class Name:** Personnel

**Purpose:**  
Checks the student's pending clearance requirements and other applicable conditions before providing digital approval.

#### Attributes

| Attribute | Description |
|---|---|
| Name | The school personnel's name. |
| Personnel_ID | The school personnel's identification number. |
| Subject | The subject handled by the school personnel, if applicable. |
| Department | The department to which the school personnel belongs. |

#### Methods

| Method Name | What does it do? |
|---|---|
| view_requirements() | Views the student's pending clearance requirements. |
| add_requirement() | Adds a clearance requirement to the student's record. |
| update_requirementstatus() | Updates a student's clearance requirement's status. |
| sign_clearance() | Signs the student's clearance once the applicable requirements are completed. |

---

### Class No. 3

**Class Name:** Clearance

**Purpose:**  
Keeps track of the required signatures, pending clearance requirements, and overall clearance status.

#### Attributes

| Attribute | Description |
|---|---|
| Clearance_ID | The clearance's identification number. |
| Student_ID | The identification number of the student who owns the clearance. |
| Signatures | A list of signed and unsigned clearance sections. |
| Pending_requirements | A list of the student's pending or incomplete clearance requirements. |
| Status | Indicates whether the clearance is pending or completed. |

#### Methods

| Method Name | What does it do? |
|---|---|
| record_signature() | Records the school personnel's signature. |
| view_signatures() | Displays the required signatures. |
| view_requirements() | Displays the student's pending clearance requirements. |
| check_completion() | Checks whether all clearance requirements have been completed and all required signatures have been obtained. |
| update_status() | Updates the clearance status. |

---

### Class No. 4

**Class Name:** ClearanceRequirement

**Purpose:**  
Represents and keeps track of the specific requirements that a student must fulfill before the corresponding school personnel can approve their clearance.

#### Attributes

| Attribute | Description |
|---|---|
| Requirement_ID | The unique identification number of the clearance requirement. |
| Student_ID | The identification number of the student who needs to fulfill the requirement. |
| Personnel_ID | The identification number of the personnel responsible for checking the requirement. |
| Requirement_Name | The name or description of the specific clearance requirement. |
| Subject | The subject associated with the requirement, if applicable. |
| Status | Indicates whether the clearance requirement is pending or completed. |

#### Methods

| Method Name | What does it do? |
|---|---|
| view_requirementinfo() | Displays the details of the clearance requirement. |
| update_status() |	Updates the completion status of the clearance requirement. |
| check_status() | Checks whether the clearance requirement is pending or completed. |

---

### Class No. 5

**Class Name:** Signature

**Purpose:**  
Records the digital approval given by school personnel for a specific section of the student's clearance.

#### Attributes

| Attribute | Description |
|---|---|
| Signature_ID | The signature record's identification number. |
| Personnel_ID | The identification number of the school personnel responsible for signing. |
| Clearance_ID | The identification number of the associated clearance. |
| Date_Signed | The date when the clearance section was signed, if already signed. |
| Status | Indicates whether the section is signed or unsigned. |
| Section_Name | Identifies the specific clearance section approved by the personnel member. |

#### Methods

| Method Name | What does it do? |
|---|---|
| record_signature() | Records the school personnel's signature. |
| view_signature() | Displays the signature's information. |
| check_status() | Checks whether the section is signed or unsigned. |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 | Student | Composition | Clearance | The clearance belongs to a specific student. |
| 2 | Student | Association | ClearanceRequirement | The student must fulfill the requirements assigned to their clearance. |
| 3 | Personnel | Association | ClearanceRequirement | Personnel check the student's requirements and update their completion status. |
| 4 | Personnel | Association | Clearance | School personnel review and sign the student's clearance. |
| 5 | Clearance | Composition | Signature | Signature records are part of a specific clearance. |
| 6 | Personnel | Association | Signature | School personnel provide the required signatures. |
| 7 | Clearance | Aggregation | ClearanceRequirement | The clearance keeps track of the student's requirements, which can exist independently as records. |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
