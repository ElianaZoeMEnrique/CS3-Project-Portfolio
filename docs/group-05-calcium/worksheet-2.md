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
| 3 | Clearance | Contains the required personnel signatures and keeps track of the student's missing assignments and unsigned clearance sections. |
| 4 | Missing Assignment | A student's missing or incomplete assignment that must be completed in order for the personnel in charge to sign the student's clearance. |
| 5 | Signature | Represents the approval given by authorized school personnel. |
| 6 | Clearance Status | Indicates whether the student's clearance is pending or completed. |
| 7 | Subject | Represents the subject associated with a missing assignment or requirement. |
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
| 2 | Personnel | views | Missing Assignment |
| 3 | Student | has | Clearance |
| 4 | Student | views | Clearance |
| 5 | Student | views | Missing Assignment |
| 6 | Clearance | records | Signature |
| 7 | Personnel | updates | Missing Assignment |
| 8 | Student | checks | Clearance Status |
| 9 | Missing Assignment | belongs to | Subject |
| 10 | Personnel | belongs to | Department |
| 11 | Clearance | tracks | Missing Assignment |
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
| 4 | MissingAssignment | Represents the student's missing or incomplete assignments. |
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
| Status | Indicates whether the student is cleared or not cleared, based on the clearance status. |
| Missing_assignments | A list of the student's missing or incomplete assignments. |
| Clearance | Contains the required personnel signatures and unsigned clearance sections. |

#### Methods

| Method Name | What does it do? |
|---|---|
| view_clearance() | Displays the student's clearance. |
| view_missingassignments() | Displays the student's missing assignments. |
| check_clearancestatus() | Checks the student's clearance status. |
| view_pendingsignatures() | Displays the remaining signatures needed. |

---

### Class No. 2

**Class Name:** Personnel

**Purpose:**  
Checks the student's missing assignments and other applicable requirements and signs their clearance.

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
| view_missingassignments() | Views the student's missing assignments. |
| add_missingassignment() | Adds a missing assignment to the student's record. |
| update_assignmentstatus() | Marks an assignment as missing or completed. |
| sign_clearance() | Signs the student's clearance once the applicable requirements are completed. |

---

### Class No. 3

**Class Name:** Clearance

**Purpose:**  
Keeps track of the required signatures, missing assignments, and clearance status.

#### Attributes

| Attribute | Description |
|---|---|
| Clearance_ID | The clearance's identification number. |
| Student_ID | The identification number of the student who owns the clearance. |
| Signatures | A list of signed and unsigned clearance sections. |
| Missing_assignments | A list of the student's missing or incomplete assignments. |
| Status | Indicates whether the clearance is pending or completed. |

#### Methods

| Method Name | What does it do? |
|---|---|
| record_signature() | Records the school personnel's signature. |
| view_signatures() | Displays the required signatures. |
| view_missingassignments() | Displays the student's missing assignments. |
| check_completion() | Checks whether all required signatures are present. |
| update_status() | Updates the clearance status. |

---

### Class No. 4

**Class Name:** MissingAssignment

**Purpose:**  
Keeps track of the student's missing or incomplete assignments.

#### Attributes

| Attribute | Description |
|---|---|
| Assignment_ID | The assignment record's identification number. |
| Student_ID | The identification number of the student with the missing assignment. |
| Personnel_ID | The identification number of the personnel responsible for the missing assignment. |
| Assignment_Name | The name of the missing assignment. |
| Subject | The subject to which the assignment belongs. |
| Status | Indicates whether the assignment is missing or completed. |

#### Methods

| Method Name | What does it do? |
|---|---|
| view_assignmentinfo() | Displays the assignment's information. |
| updatestatus() | Updates the assignment's status. |
| checkstatus() | Checks whether the assignment is missing or completed. |

---

### Class No. 5

**Class Name:** Signature

**Purpose:**  
Records the school personnel's approval of a clearance section.

#### Attributes

| Attribute | Description |
|---|---|
| Signature_ID | The signature record's identification number. |
| Personnel_ID | The identification number of the school personnel responsible for signing. |
| Clearance_ID | The identification number of the associated clearance. |
| Date_Signed | The date when the clearance section was signed, if already signed. |
| Status | Indicates whether the section is signed or unsigned. |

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
| 2 | Student | Association | MissingAssignment | The student has missing assignments to complete. |
| 3 | Personnel | Association | MissingAssignment | School personnel check and update missing assignments. |
| 4 | Personnel | Association | Clearance | School personnel review and sign the student's clearance. |
| 5 | Clearance | Composition | Signature | Signature records are part of a specific clearance. |
| 6 | Personnel | Association | Signature | School personnel provide the required signatures. |
| 7 | Clearance | Aggregation | MissingAssignment | The clearance keeps track of missing assignments, which can exist independently as assignment records. |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
