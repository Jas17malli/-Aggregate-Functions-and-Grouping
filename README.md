# -Aggregate-Functions-and-Grouping

Task 4: Aggregate Functions and Grouping

 Objective:Use aggregate functions and grouping to summarize data
 
 Deliverables:SQL queries using SUM, COUNT, AVG, GROUP BY
 
 Hints/Mini Guide:
 
 1.Apply aggregate functions on numeric columns
 
 2.Use GROUP BY to categorize
 
 3.Filter groups using HAVING.

Yesterday's table was used to practice aggregate functions and grouping in SQL.

create table Person( Person_id int Primary Key, Name varchar(100));

create table Passport( Passport_id int Primary key, Issue_date Date, Person_id int, FOREIGN key (person_id) REFERENCES Person(Person_id));

--How many passports does each person have?

SELECT Person_id, COUNT(*) AS Total_Passports
FROM Passport
GROUP BY Person_id;

--List persons who have more than one passport?

SELECT Person_id, COUNT(*) AS Total_Passports
FROM Passport
GROUP BY Person_id
Having count(person_id) = 1;

--What is the average passport ID number issued?

Select avg(passport_id) as Passport_AVG from passport

-- Which year had the most passports issued?

Select extract(year from issue_date) as year,count(*) from passport
group by passport_id
order by year desc;

--Total number of passports issued across all persons?

Select count(*) from passport;

--What is the earliest Issue_date of all passports?

Select min(issue_date) from passport;


--What is the latest Issue_date of all passports?

Select max(issue_date) from passport;
