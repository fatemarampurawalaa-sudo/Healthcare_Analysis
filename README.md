# Healthcare_Analysis
Sql base AI data analyst agent on snowflake that stimulates intelligent query generation and healthcare analytics using structured intent mapping.
create or replace database Healthcare_db;
use database Healthcare_db;

create or replace schema Analytics;
use schema Analytics;

create or replace warehouse Health_wh
with warehouse_size ='xsmall'
auto_suspend = 60
auto_resume =True;

use warehouse Health_wh;


create or replace table healthcare_data(
Name string,
Age number,
Gender string,
Blood_type string,
Medical_condition string,
Admission_date date,
Doctor string,
Hospital string,
Insurance_provider string,
Billing_amount number,
Room_number string,
Admission_type string,
Discharge_date date,
Medication string,
Test_results string
);

create or replace stage health_stage;
list @health_stage;

create or replace table healthcare_raw(raw_line string
);

copy into healthcare_data
from @health_stage
file_format = (
type = csv
field_optionally_enclosed_by = '"'
skip_header = 1
)
on_error = 'continue';


select* from healthcare_data
limit 10;


-- which doctor treated the most patients?
select Doctor, count(*) as patient_count
from healthcare_data
group by Doctor
order by patient_count desc
limit 1;

create or replace table query_library(
query_name string,
query_text string
);

insert into query_library values

('avg_billing',
'select hospital,avg(billing_amount) as avg_bill
from healthcare_data
group by hospital'),

('common_disease',
'select medical_condition,count(*) as cnt
from healthcare_data
group by medical_condition
order by cnt desc'),

('gender_analysis',
'select gender,count(*) as total
from healthcare_data
group by gender'),

('doctor',
'select Doctor, count(*) as patient_count
from healthcare_data
group by Doctor
order by patient_count desc');


select query_text
from query_library
where query_name = 'avg_billing';


select query_text
from query_library
where 'which doctors was most busy'
like'%doctors%';
