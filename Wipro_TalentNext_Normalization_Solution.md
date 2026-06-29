# Wipro TalentNext -- Normalization Assignment Solutions

## 1. Convert to First Normal Form (1NF)

### Original Issue

The **Hobbies** column contains multiple values in a single cell.

### 1NF Table

  Member_Id   First_Name   Last_Name   Hobby
  ----------- ------------ ----------- ----------
  101         Jayson       Mark        Cricket
  101         Jayson       Mark        Swimming
  101         Jayson       Mark        Football
  102         Ram          Ganesh      Swimming
  102         Ram          Ganesh      Running
  102         Ram          Ganesh      Music
  103         Raj          Kishore     Dancing
  103         Raj          Kishore     Singing
  103         Raj          Kishore     Running

------------------------------------------------------------------------

## 2. Convert to Second Normal Form (2NF)

Composite Key = (EmpNo, Training)

Functional Dependencies: - (EmpNo, Training) → Training_Date - EmpNo →
Dept

### Employee Table

  EmpNo   Dept
  ------- ------
  101     TT
  102     TT

### Training Table

  EmpNo   Training     Training_Date
  ------- ------------ ---------------
  101     Oracle SQL   12-Aug-2015
  101     Java         21-Aug-2015
  102     Oracle SQL   18-Sep-2014

------------------------------------------------------------------------

## 3. Convert to Third Normal Form (3NF)

Assumption: Sports determines Fees (Sports → Fees), creating a
transitive dependency.

### Member Table

  Member_Id   First_Name   Last_Name   Sports
  ----------- ------------ ----------- ----------
  101         Rajesh       Chand       Cricket
  102         Jayesh       Raj         Hockey
  103         Mark         Dorson      Football

### Sports Table

  Sports     Fees
  ---------- ------
  Cricket    100
  Hockey     80
  Football   90
