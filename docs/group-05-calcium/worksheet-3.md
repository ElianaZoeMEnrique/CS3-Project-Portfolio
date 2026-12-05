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
| Student | Represents the specified student. | Each student has their own digital clearance, where they can monitor their pending requirements, required signatures, and overall clearance status. |
| Personnel | Represents the specified school personnel, not just a teacher. | School personnel are responsible for checking the student's pending clearance requirements and other applicable conditions before approving their clearance. |
| Clearance | Represents the clearance each student has. | Contains all the required signatures and keeps track of the student's pending clearance requirements and overall clearance status. |
| ClearanceRequirement | Represents the specific requirements that a student must fulfill before their clearance can be approved. | It allows the system to track the requirements assigned to a student and whether each one has been completed. |
| Signature | Represents the digital approval given by school personnel for a specific section of the student's clearance. | It records which personnel member approved a specific clearance section and indicates whether that section has been completed. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Student and Clearance (Composition) | Each student has their own clearance, which belongs specifically to them. |
| Student and ClearanceRequirement (Association) | A student must fulfill the requirements assigned to their clearance. |
| Personnel and ClearanceRequirement (Association) | School personnel check the student's requirements and update their status once completed. |
| Personnel and Clearance (Association) | School personnel check the student's requirements and sign their respective sections of the clearance. |
| Clearance and Signature (Composition) | The clearance contains the required signature records, which are part of a specific clearance. |
| Personnel and Signature (Association) | Each signature is associated with the school personnel responsible for signing the corresponding clearance section. |
| Clearance and ClearanceRequirement (Aggregation) | The clearance keeps track of the student's requirements, which can exist independently as records. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

In the proposed system, each student has their own digital clearance, where they can view the pending requirements, required signatures, and overall clearance status. School personnel can add and update clearance requirements so that students are informed of what they still need to complete.

Once the student has fulfilled the necessary requirements, the personnel in charge can digitally approve their respective sections of the clearance. Each approval is recorded in the student's clearance. Once all required signatures have been obtained, the clearance status will be marked as completed. This allows both students and school personnel to easily monitor the clearance process.

<img width="1376" height="768" alt="class_diagram" src="https://github.com/user-attachments/assets/39559af7-2f3a-4dee-b630-587a0ecc6085" />
