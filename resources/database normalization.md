#database #sql 

# Database Normalization: 1NF, 2NF and 3NF

  

Database normalization is the process of organizing data into tables so

that we reduce unnecessary duplication and avoid problems when

inserting, updating or deleting records.

  

The three normal forms covered here are:

  

-   **1NF (First Normal Form):** Each cell contains one value.

-   **2NF (Second Normal Form):** Remove partial dependencies.

-   **3NF (Third Normal Form):** Remove transitive dependencies.

  

> Important: 2NF and 3NF build on the rules of the previous normal form.

> A table must satisfy 1NF before it can satisfy 2NF, and it must

> satisfy 2NF before it can satisfy 3NF.

  

------------------------------------------------------------------------

  

## 1. First Normal Form (1NF)

  

### Simple meaning

  

A table is in **1NF** when:

  

1.  Each cell contains a single, atomic value---not a list of values.

2.  Each row can be uniquely identified.

3.  Each column contains values of the same kind.

  

The easiest way to remember 1NF:

  

**One cell = One value.**

  

### Before applying 1NF

  

Suppose we store students and the courses they take:

  

  StudentID   StudentName   Courses

  ----------- ------------- --------------

  101         Rahul         SQL, Java

  102         Priya         Python, HTML

  103         Amit          Java

  

The problem is that the `Courses` cell contains more than one value for

Rahul and Priya.

  

That violates 1NF.

  

### After applying 1NF

  

Put each course in its own row:

  

  StudentID   StudentName   Course

  ----------- ------------- --------

  101         Rahul         SQL

  101         Rahul         Java

  102         Priya         Python

  102         Priya         HTML

  103         Amit          Java

  

Now each cell contains only one value.

  

For this example, the combination of `StudentID` and `Course` can

identify each student-course record.

  

### What changed?

  

-   Before: One cell could contain multiple courses.

-   After: Each row contains one student-course combination.

-   The table now satisfies the atomic-value rule of 1NF.

  

------------------------------------------------------------------------

  

## 2. Second Normal Form (2NF)

  

### Simple meaning

  

A table is in **2NF** when:

  

1.  It is already in 1NF.

2.  Every non-prime attribute depends on the **whole candidate key**,

    not just part of a composite candidate key.

  

A **composite key** is a key made from two or more columns.

  

A **partial dependency** happens when a non-prime attribute depends on

only part of a composite candidate key.

  

The easiest way to remember 2NF:

  

**1NF + No partial dependency.**

  

### Before applying 2NF

  

Suppose employees can be assigned to different projects. A row records

which employee is assigned to which project.

  

Assume the combination `(EmployeeID, ProjectID)` is the candidate key.

  

  EmployeeID   ProjectID   EmployeeName   ProjectName

  ------------ ----------- -------------- -------------

  E01          P01         Rahul          Website

  E01          P02         Rahul          Mobile App

  E02          P01         Priya          Website

  E03          P03         Amit           Database

  

The functional dependencies are:

  

-   `EmployeeID → EmployeeName`

-   `ProjectID → ProjectName`

  

The full key is `(EmployeeID, ProjectID)`, but:

  

-   `EmployeeName` depends only on `EmployeeID`.

-   `ProjectName` depends only on `ProjectID`.

  

Both are partial dependencies. Therefore, the table violates 2NF.

  

### What problems can this cause?

  

**1. Data redundancy**

  

Rahul's name is repeated for every project assigned to him. The project

name Website is also repeated for every employee assigned to it.

  

**2. Update anomaly**

  

If Rahul changes his name, every row containing Rahul must be updated.

Missing a row can leave inconsistent data.

  

**3. Insertion anomaly**

  

If we want to add a new project before any employee is assigned to it,

the original table may not let us store the project on its own.

  

**4. Deletion anomaly**

  

If the only employee assigned to a project is removed, deleting that

assignment could also remove the only stored details about the project.

  

### After applying 2NF

  

Separate employee details and project details from the employee-project

assignments.

  

**Employee table**

  

  EmployeeID (PK)   EmployeeName

  ----------------- --------------

  E01               Rahul

  E02               Priya

  E03               Amit

  

**Project table**

  

  ProjectID (PK)   ProjectName

  ---------------- -------------

  P01              Website

  P02              Mobile App

  P03              Database

  

**EmployeeProject table**

  

  EmployeeID (PK, FK)   ProjectID (PK, FK)

  --------------------- --------------------

  E01                   P01

  E01                   P02

  E02                   P01

  E03                   P03

  

In `EmployeeProject`, the combination `(EmployeeID, ProjectID)` is the

composite primary key. Each of its two columns is also a foreign key

referencing its respective table.

  

### What changed?

  

-   Employee names are stored once in the Employee table.

-   Project names are stored once in the Project table.

-   EmployeeProject stores only the relationship between employees and

    projects.

-   The partial dependencies have been removed.

  

The design now satisfies 2NF, assuming the stated keys and dependencies.

  

> Note: This example assumes employees can work on multiple projects and

> projects can have multiple employees. If each employee could belong to

> only one project, the key and normalization analysis would be

> different.

  

------------------------------------------------------------------------

  

## 3. Third Normal Form (3NF)

  

### Simple meaning

  

A table is in **3NF** when:

  

1.  It is already in 2NF.

2.  It has no transitive dependency of non-prime attributes on a

    candidate key.

  

A **transitive dependency** occurs when a key determines one non-key

attribute, and that non-key attribute determines another non-key

attribute.

  

The easiest way to remember 3NF:

  

**2NF + No transitive dependency.**

  

### Before applying 3NF

  

Suppose we have an employee table:

  

  EmployeeID (PK)   EmployeeName   DepartmentID   DepartmentName

  ----------------- -------------- -------------- ----------------

  E01               Rahul          D01            IT

  E02               Priya          D02            HR

  E03               Amit           D01            IT

  E04               Sneha          D03            Finance

  

Assume each employee belongs to one department.

  

The functional dependencies are:

  

-   `EmployeeID → EmployeeName, DepartmentID`

-   `DepartmentID → DepartmentName`

  

Follow the dependency:

  

`EmployeeID → DepartmentID → DepartmentName`

  

This means EmployeeID determines DepartmentName indirectly through

DepartmentID.

  

So `DepartmentName` is transitively dependent on EmployeeID.

  

The table violates 3NF.

  

### What problems can this cause?

  

**1. Data redundancy**

  

The department name IT is repeated for every employee in that

department.

  

**2. Update anomaly**

  

If IT is renamed to Technology, we must update every employee row

belonging to that department. Missing a row causes inconsistent data.

  

**3. Insertion anomaly**

  

We may be unable to add a new department until at least one employee

belongs to it, because department details are stored in the employee

table.

  

**4. Deletion anomaly**

  

If Sneha is the only employee in Finance and we delete her row, we also

lose the stored information about the Finance department.

  

### After applying 3NF

  

Move department details into a separate table.

  

**Employee table**

  

  EmployeeID (PK)   EmployeeName   DepartmentID (FK)

  ----------------- -------------- -------------------

  E01               Rahul          D01

  E02               Priya          D02

  E03               Amit           D01

  E04               Sneha          D03

  

**Department table**

  

  DepartmentID (PK)   DepartmentName

  ------------------- ----------------

  D01                 IT

  D02                 HR

  D03                 Finance

  

Now:

  

-   `EmployeeID → EmployeeName, DepartmentID`

-   `DepartmentID → DepartmentName`

  

Employee details stay in Employee, and department details stay in

Department. The Employee table stores `DepartmentID` as a foreign key to

connect the two tables.

  

The transitive dependency has been removed from the Employee table, so

this design satisfies 3NF, assuming the stated dependencies.

  

### What changed?

  

-   DepartmentName is stored only once in the Department table.

-   Employee stores the DepartmentID instead of repeating the department

    name.

-   Renaming a department requires changing only one row.

-   Department information can exist even when no employees are assigned

    to it.

  

------------------------------------------------------------------------

  

## Quick comparison: 1NF vs 2NF vs 3NF

  

  -----------------------------------------------------------------------

  Normal Form             Main rule               What it removes

  ----------------------- ----------------------- -----------------------

  1NF                     Each cell contains one  Multiple values in a

                          atomic value            cell / repeating groups

  

  2NF                     1NF + no partial        Partial dependencies

                          dependency              

  

  3NF                     2NF + no transitive     Transitive dependencies

                          dependency              

  -----------------------------------------------------------------------

  

### Remember with one line each

  

-   **1NF:** One cell should contain one value.

-   **2NF:** Every non-prime attribute must depend on the whole

    candidate key, not just part of a composite key.

-   **3NF:** Non-key attributes should not depend on other non-key

    attributes through a transitive dependency.

  

------------------------------------------------------------------------

  

## Quick revision: How to identify the problem

  

Ask these questions when you inspect a table:

  

1.  **1NF:** Does any cell contain a list or multiple values?

2.  **2NF:** Is there a composite candidate key? Does a non-prime

    attribute depend on only part of it?

3.  **3NF:** Does a non-prime attribute depend on another non-prime

    attribute rather than directly on a candidate key?

  

If you can answer these three questions, you have the basic idea behind

1NF, 2NF and 3NF.

  

------------------------------------------------------------------------

  

## Important terminology

  

-   **Primary key (PK):** The chosen key that uniquely identifies each

    row.

-   **Candidate key:** A minimal set of column(s) that can uniquely

    identify each row.

-   **Composite key:** A key made up of more than one column.

-   **Foreign key (FK):** A column (or set of columns) that references a

    key in another table.

-   **Prime attribute:** An attribute that is part of at least one

    candidate key.

-   **Non-prime attribute:** An attribute that is not part of any

    candidate key.

-   **Functional dependency (`A → B`):** If two rows have the same value

    of A, they must have the same value of B.

  

> **Final reminder:** Normalization is not simply splitting tables

> randomly. You identify the keys and functional dependencies first,

> then split tables in a way that preserves the relationships and avoids

> losing information.