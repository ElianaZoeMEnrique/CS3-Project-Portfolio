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
| Student | Represents the specified student. | Each student has their own clearance, and thus their own signatures they have to get and missing assignments they have to complete. |
| Personnel | Represents the specified school personnel, not just a teacher. | School personnel are responsible for checking the student's missing assignments and other applicable requirements before signing their clearance. |
| Clearance | Represents the clearance each student has. | Contains all the required signatures and keeps track of missing assignments and the student's clearance status. |
| MissingAssignment | Represents unfinished assessments and/or homework. | Its associated personnel will not sign the clearance until the required assignments are completed. |
| Signature | Represents the signature of the staff, signifying that the student is done with that section of the clearance. | Once added, the specified section of the clearance will be marked as completed. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Student and Clearance (Composition) | Each student has their own clearance, which belongs specifically to them. |
| Student and MissingAssignment (Association) | A student may have missing assignments that need to be completed. |
| Personnel and MissingAssignment (Association) | School personnel inform students about their missing assignments and update their status once completed. |
| Personnel and Clearance (Association) | School personnel check the student's requirements and sign their respective sections of the clearance. |
| Clearance and Signature (Composition) | The clearance contains the required signature records, which are part of a specific clearance. |
| Personnel and Signature (Association) | Each signature is associated with the school personnel responsible for signing the corresponding clearance section. |
| Clearance and MissingAssignment (Aggregation) | The clearance keeps track of the student's missing assignments, which can exist independently as assignment records. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

In the proposed system, each student has their own clearance, where they can view their missing assignments, required signatures, and clearance status. School personnel can add and update missing assignments so that students are informed of the requirements they still need to complete.

Once the student has completed the necessary requirements, the personnel in charge can sign their respective section of the clearance. The signature is then recorded in the student's clearance. Once all required signatures have been obtained, the clearance status will be marked as completed. This allows both students and school personnel to easily keep track of the clearance process.
