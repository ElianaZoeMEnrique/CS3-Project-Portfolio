# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| Student | Represents the specified student | Each student has their own clearance, and thus their own signatures they have to get. |
| Personnel | Represents the specified school personnel, not just a teacher |  |
| Clearance | Represents the clearance each student has. | Contains all the signatures and/or missing assignments |
| MissingAssignment | Represents unfinished assessments and/or homework | Its associated personnel will not sign the clearance until the assignment is completed |
| Signature | Represents the signature of the staff, signifying that you are done for that category of the clearance. | Once added, the specified section of the clearance will be completed |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Student and Clearance | Each student has their own clearance. |
| Clearance, MissingAssignment, Signature | Clearance holds missing assignments and signatures |
| Personnel, Clearance | It is up to the staff to inform what stuff they have missed. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.
