# ER Diagrams

How to design a database with ER (Entity Relationship) diagrams, and how to map a diagram into real tables.

## What is an ER Diagram

**ER** = Entity Relationship
**ER Diagram** = A great way to let us know data storage requirements (like business requirements) and convert them into an actual database schema. It is a visual tool used to design databases (a blueprint for the database schema).

## Core Components

### **Entity**
> **Definition:** An object we want to model & store information about.

* **Example:** `Student`
* **Notation:** Represented by a **Rectangle**.

### **Attributes**
> **Definition:** Specific pieces of information about an entity.

* **Example:** `name`, `grade`, `gpa`
* **Notation:** Represented by **Ovals** connected to the entity.

### **Primary Key**
> **Definition:** An attribute that uniquely identifies an entry in the database table.

* **Example:** `student_id`
* **Notation:** Text is **Underlined** inside the oval.

## Attribute Types

### **Composite Attribute**
> **Definition:** An attribute that can be broken up into sub-attributes.

* **Example:** The attribute `name` can be broken down into `fname` (first name) and `lname` (last name).
* **Notation:** Ovals connected to another attribute oval.

### **Multi-valued Attribute**
> **Definition:** An attribute that can have more than one value.

* **Example:** `clubs` (A student can be in many clubs).
* **Notation:** Represented by a **Double Oval**.

### **Derived Attribute**
> **Definition:** An attribute that can be derived from the other attributes.

* **Example:** `has_honors` (Calculated based on GPA, not stored directly).
* **Notation:** Represented by a **Dashed Oval**.

## Relationships

### **Multiple Entities**
You can define more than one entity in the diagram.
* **Example:** `Student` entity and `Class` entity.

### **The Relationship**
> **Definition:** Defines a relationship between two entities.

* **Example:** A Student **Takes** a Class.
* **Notation:** Represented by a **Diamond** shape connecting two entities.

### **Participation**
* **Partial Participation:** Not all entities must partake in the relationship.
    * *Notation:* **Single Line** connection (e.g., Student side).
* **Total Participation:** All entities must partake in the relationship.
    * *Notation:* **Double Line** connection (e.g., Class side).

### **Relationship Attribute**
> **Definition:** An attribute specific to the relationship itself, not just one entity.

* **Example:** `grade` (The grade is specific to a student taking a specific class).
* **Notation:** Oval connected to the **Diamond**.

### **Relationship Cardinality**
> **Definition:** The number of instances of an entity from a relation that can be associated with the relation.

* **Types:**
    * **1 : 1** (One to One)
    * **1 : N** (One to Many)
    * **M : N** (Many to Many)

## Advanced Entities

### **Weak Entity**
> **Definition:** An entity that cannot be uniquely identified by its attributes alone. It depends on a strong entity (owner).

* **Example:** `Exam` (might share names like "Midterm" across different classes).
* **Notation:** Represented by a **Double Rectangle**.
* **Partial Key:** The attribute used to identify it locally (e.g., `exam_name`) is represented by a **Dashed Underline**.

### **Identifying Relationship**
> **Definition:** A relationship that serves to uniquely identify the weak entity.

* **Example:** `Has` (Class *Has* Exam).
* **Notation:** Represented by a **Double Diamond**.

## Summary: ER Diagram Template

A complete ER Diagram combines these elements to tell a story about the data:
1.  **Entities** (Rectangles) hold data.
2.  **Attributes** (Ovals) describe the data.
3.  **Relationships** (Diamonds) connect the data.
4.  **Lines** (Single/Double) show participation requirements.
5.  **Letters** (1, N, M) show cardinality constraints.

| Component | Symbol | Definition | Example |
| :--- | :--- | :--- | :--- |
| **Entity** | **Rectangle** | An object to store info about. | `Student` |
| **Attribute** | **Oval** | Information about an entity. | `name`, `gpa` |
| **Primary Key** | **Underlined** | Unique identifier attribute. | `<u>student_id</u>` |
| **Relationship** | **Diamond** | Connection between entities. | Student **Takes** Class |

```mermaid
flowchart TD
    %% Entities
    Student[Student]
    Class[Class]
    Exam[[Exam]]:::weak

    %% Relationships
    Takes{Takes}
    Has{Has}:::weakRel

    %% Attributes for Student
    name([name])
    fname([fname])
    lname([lname])
    sid([student_id])
    gpa([gpa])
    clubs([clubs]):::multi
    honors([has_honors]):::derived

    %% Attributes for Class
    cid([class_id])

    %% Attributes for Exam
    ename([exam_name]):::dashedUnderline

    %% Relationship Attributes
    grade([grade])

    %% Connections
    Student ---|M| Takes
    Takes ---|N| Class
    Class ===|1| Has
    Has ===|N| Exam

    %% Attribute Connections
    Student --- name
    name --- fname
    name --- lname
    Student --- sid
    Student --- gpa
    Student --- clubs
    Student -.- honors

    Class --- cid
    
    Takes --- grade

    Exam --- ename

    %% Styling
    classDef weak fill:#f9f,stroke:#333,stroke-width:4px;
    classDef weakRel fill:#ff9,stroke:#333,stroke-width:4px,shape:diamond;
    classDef multi stroke:#333,stroke-width:4px;
    classDef derived stroke-dasharray: 5 5;
    classDef dashedUnderline stroke-dasharray: 0;
```

## Designing an ER Diagram (Company Database)

This designs the [Company Database](../055-Company-Database/README.md) used in the query topics.

**Goal:** Create an ER diagram based on a specific set of business requirements for a company.

### Company Data Storage Requirements

#### **Branch Information**

> "The company is organized into **branches**. Each branch has a **unique number**, and a **name**."

  * **Entity:** `Branch`
  * **Attributes:** `branch_id`, `branch_name`

#### **Client Information**

> "The company makes its money by selling to **clients**. Each client has a **name** and a **unique number** to identify it."

  * **Entity:** `Client`
  * **Attributes:** `client_id`, `client_name`

#### **Employee Information**

> "The foundation of the company is its **employees**. Each employee has a **name**, **birthday**, **sex**, **salary** and a **unique number** to identify it."

  * **Entity:** `Employee`
  * **Attributes:** `emp_id`, `name` (first\_name, last\_name), `birth_date`, `sex`, `salary`

#### **Supplier Information**

> "Many branches will need to work with **suppliers** to buy inventory. For each supplier we'll keep track of their **name** and the **type of product** they're selling the branch."

  * **Entity:** `Branch Supplier`
  * **Attributes:** `supplier_name`, `supply_type`

### Defining Relationships

#### **Branch & Employee Relationships**

1.  **Works For:** "An **employee** can *work for* one **branch** at a time."
      * *Cardinality:* Employee (N) to Branch (1).
2.  **Manages:** "Each **branch** will be *managed* by one of the **employees** that work there."
      * "We'll also want to keep track of when the current manager *started as manager*."
      * *Attribute:* `start_date` on the relationship.
3.  **Supervision:** "An **employee** can act as a *supervisor* for other **employees** at the branch... An employee can have at most one supervisor."
      * *Type:* Recursive Relationship (Employee relates to Employee).

#### **Client Relationships**

1.  **Handles:** "A **branch** may *handle* a number of **clients**... however a single **client** may only be handled by one **branch** at a time."
      * *Cardinality:* Branch (1) to Client (N).
2.  **Works With:** "Employees can *work with* **clients** controlled by their branch to sell them stuff... If necessary multiple employees can work with the same client."
      * *Cardinality:* Many-to-Many, Employee (M) to Client (N).
      * "We'll want to keep track of **how many dollars worth of stuff** each employee *sells* to each client they work with."
      * *Attribute:* `total_sales` (on the relationship).

#### **Supplier Relationships**

1.  **Supplies:** "A single **supplier** may *supply* products to multiple **branches**."
      * *Cardinality:* Supplier (M) to Branch (N).

### The Final Diagram

Here is the complete ER Diagram based on the requirements above, rendered using Mermaid.js.

```mermaid
flowchart TD
    %% --- Entities ---
    Branch[Branch]
    Employee[Employee]
    Client[Client]
    Supplier[Branch Supplier]

    %% --- Relationships ---
    Works_For{Works For}
    Manages{Manages}
    Handles{Handles}
    Works_With{Works With}
    Supplies{Supplies}
    Supervision{Supervision}

    %% --- Attributes for Branch ---
    branch_name([branch_name])
    branch_id([<u>branch_id</u>])

    %% --- Attributes for Employee ---
    emp_id([<u>emp_id</u>])
    emp_name([name])
    fname([first_name])
    lname([last_name])
    dob([birth_date])
    sex([sex])
    salary([salary])

    %% --- Attributes for Client ---
    client_id([<u>client_id</u>])
    client_name([client_name])

    %% --- Attributes for Supplier ---
    sup_name([<u>supplier_name</u>])
    sup_type([supply_type])

    %% --- Relationship Attributes ---
    start_date([start_date])
    sales([total_sales])

    %% --- Connections: Entities to Relationships ---
    %% Employee Works For Branch
    Employee ---|N| Works_For
    Works_For ---|1| Branch

    %% Employee Manages Branch
    Employee ---|1| Manages
    Manages ---|1| Branch
    Manages --- start_date

    %% Employee Supervises Employee (Recursive)
    Employee ---|1| Supervision
    Supervision ---|N| Employee

    %% Branch Handles Client
    Branch ---|1| Handles
    Handles ---|N| Client

    %% Employee Works With Client
    Employee ---|M| Works_With
    Works_With ---|N| Client
    Works_With --- sales

    %% Branch Supplier Supplies Branch
    Supplier ---|M| Supplies
    Supplies ---|N| Branch

    %% --- Connecting Attributes to Entities ---
    Branch --- branch_id
    Branch --- branch_name

    Employee --- emp_id
    Employee --- emp_name
    emp_name --- fname
    emp_name --- lname
    Employee --- dob
    Employee --- sex
    Employee --- salary

    Client --- client_id
    Client --- client_name

    Supplier --- sup_name
    Supplier --- sup_type
```

### Simplified Diagram (Branch Supplier as a Weak Entity)

```mermaid
flowchart TD
    %% Entities
    Branch[Branch]
    Employee[Employee]
    Client[Client]
    Supplier[Branch Supplier]:::weak

    %% Relationships
    Works_For{Works For}
    Manages{Manages}
    Handles{Handles}
    Works_With{Works With}
    Supplies{Supplies}:::weakRel
    Supervision{Supervision}

    %% Connections
    Employee ---|N| Works_For ---|1| Branch
    Employee ---|1| Manages ---|1| Branch
    Branch ---|1| Handles ---|N| Client
    Employee ---|M| Works_With ---|N| Client
    Supplier ---|N| Supplies ---|1| Branch
    Employee ---|1| Supervision ---|N| Employee

    %% Attributes (Simplified)
    Branch --- bid([<u>branch_id</u>])
    Employee --- eid([<u>emp_id</u>])
    Client --- cid([<u>client_id</u>])
    Supplier --- sname([<u>supplier_name</u>]):::dashedUnderline

    %% Styling
    classDef weak fill:#f9f,stroke:#333,stroke-width:4px;
    classDef weakRel fill:#ff9,stroke:#333,stroke-width:4px,shape:diamond;
    classDef dashedUnderline stroke-dasharray: 0;
```

## ER Diagram Mapping

**Goal:** Take the conceptual ER Diagram we designed and convert it into a logical **Relational Schema** (actual database tables).

### Step 1: Mapping of Regular Entity Types

**Rule:** For each regular (strong) entity type, create a relation (table) that includes all the simple attributes of that entity.

  * **Employee Table:** Created with `emp_id` (Primary Key), `first_name`, `last_name`, `birth_day`, `sex`, `salary`.
  * **Branch Table:** Created with `branch_id` (Primary Key), `branch_name`.
  * **Client Table:** Created with `client_id` (Primary Key), `client_name`.

### Step 2: Mapping of Weak Entity Types

**Rule:** For each weak entity type, create a relation (table) that includes all simple attributes of the weak entity.

  * **Primary Key:** The PK of this new table is the **Partial Key** of the weak entity + the **Primary Key** of its owner.

**Example:** `Branch Supplier` (Weak Entity)

  * It belongs to `Branch`.
  * **New Table:** `Branch_Supplier`
  * **Columns:** `branch_id` (from Owner), `supplier_name` (Partial Key), `supply_type`.
  * **PK:** (`branch_id`, `supplier_name`)

### Step 3: Mapping of Binary 1:1 Relationship Types

**Rule:** Include the Primary Key from one side of the relationship as a **Foreign Key** in the other.

  * **Tip:** Favor the side with **Total Participation** (the side that *must* exist).

**Example:** `Manages` (Relationship between `Employee` and `Branch`)

  * A Branch *must* have a manager (Total Participation).
  * **Action:** Add `mgr_id` (which is the `emp_id`) to the **Branch** table.
  * **Attributes:** Add any relationship attributes (like `mgr_start_date`) to this same table.

### Step 4: Mapping of Binary 1:N Relationship Types

**Rule:** Include the **"1" side's** Primary Key as a Foreign Key on the **"N" side** relation (table).

**Example 1:** `Works_For` (Employee works for Branch)

  * **1 Side:** Branch | **N Side:** Employee
  * **Action:** Add `branch_id` to the **Employee** table.

**Example 2:** `Supervision` (Employee supervises Employee)

  * **1 Side:** Supervisor | **N Side:** Supervisee
  * **Action:** Add `super_id` (Recursive Foreign Key) to the **Employee** table.

**Example 3:** `Handles` (Branch handles Client)

  * **1 Side:** Branch | **N Side:** Client
  * **Action:** Add `branch_id` to the **Client** table.

### Step 5: Mapping of Binary M:N Relationship Types

**Rule:** Create a **new relation** (table).

  * **Primary Key:** A combination of both entities' Primary Keys (a composite primary key).
  * **Attributes:** Include any relationship attributes here.

**Example:** `Works_With` (Employee sells to Client)

  * **New Table:** `Works_With`
  * **Columns:** `emp_id` (FK), `client_id` (FK), `total_sales`.
  * **PK:** (`emp_id`, `client_id`)

### Final Company Database Schema

Here is the final result of the mapping process represented as a schema diagram.

```mermaid
erDiagram
    EMPLOYEE {
        int emp_id PK
        string first_name
        string last_name
        date birth_day
        string sex
        int salary
        int super_id FK "Recursive FK"
        int branch_id FK
    }

    BRANCH {
        int branch_id PK
        string branch_name
        int mgr_id FK
        date mgr_start_date
    }

    CLIENT {
        int client_id PK
        string client_name
        int branch_id FK
    }

    BRANCH_SUPPLIER {
        int branch_id PK, FK
        string supplier_name PK
        string supply_type
    }

    WORKS_WITH {
        int emp_id PK, FK
        int client_id PK, FK
        int total_sales
    }

    %% Relationships
    BRANCH ||--|{ EMPLOYEE : "employs"
    EMPLOYEE ||--o| BRANCH : "manages"
    BRANCH ||--|{ CLIENT : "handles"
    BRANCH ||--|{ BRANCH_SUPPLIER : "has"
    EMPLOYEE }|--|{ CLIENT : "works_with (sales)"
```

## Sources

- [SQL Tutorial - Full Database Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=HXV3zeQKqGY&ab_channel=freeCodeCamp.org), [mikedane.com](https://www.mikedane.com/databases/sql/), using PopSQL
