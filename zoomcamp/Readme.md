# Data Engineering Zoomcamp Overview
![alt text](arch_v5_workshops.png)
Data Engineering Zoomcamp: A Free 9-Week Course on Data Engineering Fundamentals

### zoomcamp- free resource on Github
Link: https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main

### Notes
Workshop: https://github.com/alexeygrigorev/workshops/tree/main/

### Cohort- (mainly for homework and updated learning resources)
https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026

### Self-Paced Learning
All course materials are freely available for independent study. Follow these steps:

Watch the course videos.
Join the Slack community.
Refer to the FAQ document for guidance.
Syllabus Overview
The course consists of structured modules, hands-on workshops, and a final project to reinforce your learning.

## Prerequisites
To get the most out of this course, you should have:

Basic coding experience
Familiarity with SQL
Experience with Python (helpful but not required)
No prior data engineering experience is necessary.

## Modules

### Module 1: Containerization and Infrastructure as Code
Introduction to GCP
Docker and Docker Compose
Running PostgreSQL with Docker
Infrastructure setup with Terraform
Homework

### Module 2: Workflow Orchestration
Data Lakes and Workflow Orchestration
Workflow orchestration with Kestra
Homework
Workshop 1: Data Ingestion
API reading and pipeline scalability
Data normalization and incremental loading
Homework

### Module 3: Data Warehousing
Introduction to BigQuery
Partitioning, clustering, and best practices
Machine learning in BigQuery

### Module 4: Analytics Engineering
Analytics Engineering and Data Modeling
dbt (data build tool) with DuckDB & BigQuery
Testing, documentation, and deployment

### Module 5: Data Platforms
Building end-to-end data pipelines with Bruin
Data ingestion, transformation, and quality
Deployment to cloud (BigQuery)

### Module 6: Batch Processing
Introduction to Apache Spark
DataFrames and SQL
Internals of GroupBy and Joins

### Module 7: Streaming
Introduction to Kafka
Kafka Streams and KSQL
Schema management with Avro

### Final Project
Apply all concepts learned in a real-world scenario
Peer review and feedback process


## Community & Support
Getting Help on Slack
Join the #course-data-engineering channel on DataTalks.Club Slack for discussions, troubleshooting, and networking.

To keep discussions organized:

Follow our guidelines when posting questions.
Review the community guidelines.
Meet the Instructors
Alexey Grigorev
Michael Shoemaker
Will Russell
Anna Geller
Juan Manuel Perafan
Arsalan Noorafkan
Past instructors:

Victoria Perez Mola
Ankush Khanna
Sejal Vaidya
Irem Erturk
Luis Oliveira
Zach Wilson

## Asking questions

If you have any questions, ask them 
in the [`#course-data-engineering`](https://app.slack.com/client/T01ATQK62F8/C01FABYF2RG) channel in [DataTalks.Club](https://datatalks.club) slack.

To keep our discussion in Slack more organized, we ask you to follow these suggestions:

* First, review How to troubleshoot issues listed below.
* Before asking a question, check the [FAQ](https://datatalks.club/faq/data-engineering-zoomcamp.html).
* Before asking a question review the [Slack Guidelines](#Ask-in-Slack).
* If somebody helped you with your problem and it's not in [FAQ](https://datatalks.club/faq/data-engineering-zoomcamp.html), please add it there.
  It'll help other students.
* Zed Shaw (of the Learn the Hard Way series) has [a great post on how to help others help you](https://learncodethehardway.com/blog/03-how-to-ask-for-help/)
* Check [Stackoverflow guide on asking](https://stackoverflow.com/help/how-to-ask)
  
### How to troubleshoot issues

The first step is to try to solve the issue on you own; get used to solving problems. This will be a real life skill you need when employed.

1. What does the error say? There will often be a description of the error or instructions on what is needed, I have even seen a link to the solution. Does it reference a specific line of your code?
2. Restart the application or server/pc. 
3. Google it. It is going to be rare that you are the first to have the problem, someone out there has posted the issue and likely the solution. Search using: **technology** **problem statement**. Example: `pgcli error column c.relhasoids does not exist`. 
    * There are often different solutions for the same problem due to variation in environments. 
4. Check the tech’s documentation. Use its search if available or use the browser's search function. 
5. Try uninstall (this may remove the bad actor) and reinstall of application or re-implementation of action. Don’t forget to restart the server/pc for reinstalls.
    * Sometimes reinstalling fails to resolve the issue but works if you uninstall first.
6. Ask in Slack
7. Take a break and come back to it later. You will be amazed at how often you figure out the solution after letting your brain rest. Get some fresh air, workout, play a video game, watch a tv show, whatever allows your brain to not think about it for a little while or even until the next day. 
8. Remember technology issues in real life sometimes take days or even weeks to resolve

### Asking in Slack

* Before asking a question, check the [FAQ](https://datatalks.club/faq/data-engineering-zoomcamp.html).
* DO NOT use screenshots, especially don’t take pictures from a phone.
* DO NOT tag instructors, it may discourage others from helping you.
* Copy and paste errors; if it’s long, just post it in a reply to your thread. 
* Use ``` for formatting your code.
* Use the same thread for the conversation (that means replying to your own thread). 
* DO NOT create multiple posts to discuss the issue.
* You may create a new post if the issue reemerges down the road. Be sure to describe what has changed in the environment.
* Provide additional information in the same thread of the steps you have taken for resolution.
  

## Getting your certificate

Congratulations on finishing the course!

You can find your certificate in your enrollment profile (you need to be logged in):

* For the 2025 edition, it's https://courses.datatalks.club/de-zoomcamp-2025/enrollment

If you can't find a certificate in your profile, it means you didn't pass the project.
If you believe it's a mistake, write in the course channel in Slack.


## Adding to LinkedIn

You can add your certificate to LinkedIn:

* Log in to your LinkedIn account, then go to your profile.
* On the right, in the "Add profile" section dropdown, choose "Background" and then select the drop-down triangle next to "Licenses & Certifications".
* In "Name", enter "Data Engineering Zoomcamp".
* In "Issuing Organization", enter "DataTalksClub".
* (Optional) In "Issue Date", enter the time when the certificate was created.
* (Optional) Select the checkbox This certification does not expire. 
* Put your certificate ID.
* In "Certification URL", enter the URL for your certificate.

[Adapted from here](https://support.edx.org/hc/en-us/articles/206501938-How-can-I-add-my-certificate-to-my-LinkedIn-profile-)

## Datasets

[Medium article](https://medium.com/@NYCTLC/what-makes-a-city-street-smart-23496d92f60d)

[Trip record user guide](https://www1.nyc.gov/assets/tlc/downloads/pdf/trip_record_user_guide.pdf)

The data set is divided into 4 parts:

- Yellow cabs
- Green cabs
- For Hire Vehicles
- High volume for hire vehicles



Below I am only concentrating on Yellow and green cabs

### Yellow and green cabs

,

| Columns               | Definition | Example             |
| --------------------- | ---------- | ------------------- |
| VendorID              |            | 2                   |
| lpep_pickup_datetime  |            | 2021-01-01 00:15:56 |
| lpep_dropoff_datetime |            | 2021-01-01 00:19:52 |
| store_and_fwd_flag    |            | N,                  |
| RatecodeID            |            | 1                   |
| PULocationID          |            | 43                  |
| DOLocationID          |            | 151                 |
| passenger_count       |            | 1                   |
| trip_distance         |            | 1.01                |
| fare_amount           |            | 5.5                 |
| extra                 |            | 0.5                 |
| mta_tax               |            | 0.5                 |
| tip_amount            |            | 0                   |
| tolls_amount          |            | 0                   |
| ehail_fee             |            |                     |
| improvement_surcharge |            | 0.3                 |
| total_amount          |            | 6.8                 |
| payment_type          |            | 2                   |
| trip_type             |            | 1                   |
| congestion_surcharge  |            | 0                   |



### Taxi zone Lookup

| Columns      | Definition | Example        |
| ------------ | ---------- | -------------- |
| LocationID   |            | 1              |
| Borough      |            | EWR            |
| Zone         |            | Newark Airport |
| service_zone |            | EWR            |

[Shapefile from S3](https://s3.amazonaws.com/nyctlc/misc/taxi_zones.zip)

[Taxi zones](https://data.cityofnewyork.us/Transportation/NYC-Taxi-Zones/d3c5-ddgc)
