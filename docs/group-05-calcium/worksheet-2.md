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
| 2 | School Personnel | |
| 3 | School Clearance | Contains a list of school personnel, where they sign each indiviudal section of it|
| 4 | Missing assignments | A list of missing or incomplete assignments. |
| 5 | Signature | Represents the approval given by authorized school personnel. |
| 6 | Clearance Status | Indicates whether the student's clearance is pending or completed. |
| 7 | Subject | Represents the subject associated with a missing assignment or requirement. |
| 8 | Department | Represents the school department responsible for certain clearance requirements. |
| 9 | | |
| 10 | | |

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
| 1 | School Personnel | signs | Clearance |
| 2 | School Personnel | views | Missing assignments|
| 3 | Student | has | Clearance |
| 4 | Student | views | Clearance |
| 5 | Student | views | Missing assigments |
| 6 | Clearance | records | School Personnel’s Signature |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 | Student | Represents the student(s) |
| 2 | Personnel | Represents school personnel that should have a signature of|

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Student

**Purpose:**  
Keeps track of and owns the Student's own clearance

#### Attributes

| Attribute | Description |
|---|---|
| Name | The student's name|
| Student_ID | The student’s identification number. |
| Status| |
| Missing Assignments | |
| Clearance | A list containing the signatures of school personnel from subjects or departments without missing assignments|

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

### Class No. 2

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
