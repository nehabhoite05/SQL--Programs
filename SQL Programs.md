* #### **Student Records Database Using INSERT INTO**

CREATE TABLE student5 (

&#x20;   stu\_id INT PRIMARY KEY,

&#x20;   name VARCHAR(10),

&#x20;   phone VARCHAR(15),

&#x20;   city VARCHAR(50),

&#x20;   marks INT

);



INSERT INTO student5 (stu\_id, name, phone,city, marks)

VALUES

(1, 'name', '7410704056', 'Jalgaon', 90),

(2, 'uvdii', '7532155265', 'Mumbai', 85),

(3, 'samu', '7456981230', 'Nashik', 80),

(4,'sans', '753254169', 'pune', 99),

(5, 'yadnesh','7569841336','malkapur',88);





SELECT \* FROM student5;





* #### **Student Course Database with INNER JOIN**

CREATE TABLE student8 (

&#x20;   stu\_id INT PRIMARY KEY,

&#x20;   name VARCHAR(10),

&#x20;   phone VARCHAR(15),

&#x20;   city VARCHAR(50),

&#x20;   marks INT

);



INSERT INTO student8 (stu\_id, name, phone, city, marks)

VALUES

(1, 'name', '7410704056', 'Jalgaon', 90),

(2, 'uvdii', '7532155265', 'Mumbai', 85),

(3, 'samu', '7456981230', 'Nashik', 80),

(4, 'sans', '753254169', 'Pune', 99),

(5, 'yadnesh', '7569841336', 'Malkapur', 88);



CREATE TABLE student8\_course (

&#x20;   course\_id INT PRIMARY KEY,

&#x20;   stu\_id INT,

&#x20;   course\_name VARCHAR(50),

&#x20;   FOREIGN KEY (stu\_id) REFERENCES student8(stu\_id)

);



INSERT INTO student8\_course (course\_id, stu\_id, course\_name)

VALUES

(101, 1, 'Python'),

(102, 2, 'Java'),

(103, 3, 'SQL'),

(104, 4, 'HTML'),

(105, 5, 'CSS');



SELECT

&#x20;   s.stu\_id,

&#x20;   s.name,

&#x20;   s.phone,

&#x20;   s.city,

&#x20;   s.marks,

&#x20;   sc.course\_name

FROM student8 AS s

INNER JOIN student8\_course AS sc

ON s.stu\_id = sc.stu\_id;







* #### **Student Course Database Using LEFT JOIN**

DROP TABLE IF EXISTS student9\_course;



CREATE TABLE student9\_course (

&#x20;   course\_id INT PRIMARY KEY,

&#x20;   stu\_id INT,

&#x20;   course\_name VARCHAR(50),

&#x20;   FOREIGN KEY (stu\_id) REFERENCES student9(stu\_id)

);



INSERT INTO student9\_course (course\_id, stu\_id, course\_name)

VALUES

(101, 1, 'Python'),

(102, 2, 'Java'),

(103, 3, 'SQL'),

(104, 4, 'HTML'),

(105, 5, 'CSS');



SELECT

&#x20;   s.stu\_id,

&#x20;   s.name,

&#x20;   sc.course\_name

FROM student9 AS s

left JOIN student9\_course AS sc

&#x20;   ON s.stu\_id = sc.stu\_id;

