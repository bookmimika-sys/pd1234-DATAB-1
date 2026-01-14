# pd1234-DATAB-1
**Schema (MySQL v5.7)**

    
    CREATE TABLE patients (
        id INT PRIMARY KEY,
        name VARCHAR(255),
      date_of_birth DATE,
      email Varchar(255),
      phone_number varchar(12),
      weight double,
      height int
    );
    
    INSERT INTO patients (id, name, date_of_birth, email, phone_number, weight, height)
    VALUES (1, 'John Doe', '1985-06-15', 'john.doe@gmail.com', '1234567890', 72.50, 180),
    (2, 'Jane Smith','1990-03-20','jane.smith@gmail.com','987654321',60.00,165),
    (3,'Maria Garcia','1978-12-05','NULL','1122334455',68.00,170),
    (4,'James Brown','2000-07-15','james.brown@yahoo.com','5566778899',80.25,175),
    (5,'Emily Davis','1995-02-10','emily.davis@outlook.com','6677889900',55.50,160);
    
    select * from patients

---

**Query #1**

    select * from patients;

| id  | name         | date_of_birth | email                   | phone_number | weight | height |
| --- | ------------ | ------------- | ----------------------- | ------------ | ------ | ------ |
| 1   | John Doe     | 1985-06-15    | john.doe@gmail.com      | 1234567890   | 72.5   | 180    |
| 2   | Jane Smith   | 1990-03-20    | jane.smith@gmail.com    | 987654321    | 60     | 165    |
| 3   | Maria Garcia | 1978-12-05    | NULL                    | 1122334455   | 68     | 170    |
| 4   | James Brown  | 2000-07-15    | james.brown@yahoo.com   | 5566778899   | 80.25  | 175    |
| 5   | Emily Davis  | 1995-02-10    | emily.davis@outlook.com | 6677889900   | 55.5   | 160    |

---
**Query #2**

    
    
    select * from patients where weight > 65;

| id  | name         | date_of_birth | email                 | phone_number | weight | height |
| --- | ------------ | ------------- | --------------------- | ------------ | ------ | ------ |
| 1   | John Doe     | 1985-06-15    | john.doe@gmail.com    | 1234567890   | 72.5   | 180    |
| 3   | Maria Garcia | 1978-12-05    | NULL                  | 1122334455   | 68     | 170    |
| 4   | James Brown  | 2000-07-15    | james.brown@yahoo.com | 5566778899   | 80.25  | 175    |

---
**Query #3**

    
    
    select * from patients order by height desc;

| id  | name         | date_of_birth | email                   | phone_number | weight | height |
| --- | ------------ | ------------- | ----------------------- | ------------ | ------ | ------ |
| 1   | John Doe     | 1985-06-15    | john.doe@gmail.com      | 1234567890   | 72.5   | 180    |
| 4   | James Brown  | 2000-07-15    | james.brown@yahoo.com   | 5566778899   | 80.25  | 175    |
| 3   | Maria Garcia | 1978-12-05    | NULL                    | 1122334455   | 68     | 170    |
| 2   | Jane Smith   | 1990-03-20    | jane.smith@gmail.com    | 987654321    | 60     | 165    |
| 5   | Emily Davis  | 1995-02-10    | emily.davis@outlook.com | 6677889900   | 55.5   | 160    |

---

[View on DB Fiddle](https://www.db-fiddle.com/)

**Schema (MySQL v5.7)**

    
    CREATE TABLE patients (
        id INT PRIMARY KEY,
        name VARCHAR(255),
      date_of_birth DATE,
      email Varchar(255),
      phone_number varchar(12),
      weight double,
      height int
    );
    
    INSERT INTO patients (id, name, date_of_birth, email, phone_number, weight, height)
    VALUES (1, 'John Doe', '1985-06-15', 'john.doe@gmail.com', '1234567890', 72.50, 180),
    (2, 'Jane Smith','1990-03-20','jane.smith@gmail.com','987654321',60.00,165),
    (3,'Maria Garcia','1978-12-05','NULL','1122334455',68.00,170),
    (4,'James Brown','2000-07-15','james.brown@yahoo.com','5566778899',80.25,175),
    (5,'Emily Davis','1995-02-10','emily.davis@outlook.com','6677889900',55.50,160);
    
    update patients set email = 'john.updated@gmail.com'
    where name = 'John Doe';
    
    delete from patients where id = 3;
    
    alter table patients add column blood_type char(3);
    
    update patients 
    set 
    blood_type = '0+'
    where name = 'John Doe';
    
    update patients 
    set 
    blood_type = 'AB+'
    where name = 'Jane Smith';
    
    update patients 
    set 
    blood_type = 'A-'
    where name = 'James Brown';
    
    update patients 
    set 
    blood_type = 'B+'
    where name = 'Emily Davis';
    

---

**Query #1**

    select * from patients;

| id  | name        | date_of_birth | email                   | phone_number | weight | height | blood_type |
| --- | ----------- | ------------- | ----------------------- | ------------ | ------ | ------ | ---------- |
| 1   | John Doe    | 1985-06-15    | john.updated@gmail.com  | 1234567890   | 72.5   | 180    | 0+         |
| 2   | Jane Smith  | 1990-03-20    | jane.smith@gmail.com    | 987654321    | 60     | 165    | AB+        |
| 4   | James Brown | 2000-07-15    | james.brown@yahoo.com   | 5566778899   | 80.25  | 175    | A-         |
| 5   | Emily Davis | 1995-02-10    | emily.davis@outlook.com | 6677889900   | 55.5   | 160    | B+         |

---
**Query #2**

    
    
    select * from patients 
    limit 2 offset 2;

| id  | name        | date_of_birth | email                   | phone_number | weight | height | blood_type |
| --- | ----------- | ------------- | ----------------------- | ------------ | ------ | ------ | ---------- |
| 4   | James Brown | 2000-07-15    | james.brown@yahoo.com   | 5566778899   | 80.25  | 175    | A-         |
| 5   | Emily Davis | 1995-02-10    | emily.davis@outlook.com | 6677889900   | 55.5   | 160    | B+         |

---

[View on DB Fiddle](https://www.db-fiddle.com/)
