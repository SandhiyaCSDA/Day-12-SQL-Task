# Day-12-SQL-Task
Day 12 SQL Task
# Date and Time
alter table students
ADD COLUMN Admission_Date DATE AFTER Marks,
ADD COLUMN Created_Date DATETIME AFTER Admission_Date,
ADD COLUMN Class_Time TIME AFTER Created_Date;
UPDATE students
SET Admission_Date = '2026-06-10',
Created_Date = '2026-06-10 09:30:00',
Class_Time = '09:00:00';
select * from students;
update students 
set admission_date=current_date(),
Created_Date = now(),
Class_Time = current_time();
select * from students;
