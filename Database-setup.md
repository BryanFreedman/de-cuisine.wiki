# Setting Up Your Database

1. Open a terminal 

2. Go to the project database folder

3. Run: 

`cd <project-root>/database/`
`./create.sh`

4. Open pgAdmin 

5. Go to the database “final-capstone”

6. Right click on database and open Query Tool

7. Database is updated!! To fully use test data please do the following steps:

* a. Git pull

* b. In PgAdmin open query tool:

* c. Run schema_step1.sql

* d. Run data_step2.sql

* e. In Postman please manually create 'user2024'

* f. POST: localhost:9000/register

* g. Insert this into your json body:

> * `{`
> *   `"username": "user2024",`
> *   `"password": "user2024",`
> *   `"confirmPassword": "user2024",`
> *   `"role": "ROLE_ADMIN"`
> * `}`

* h. Login to get AuthToken to test in Postman if needed:
> *  `{`
> *   `"username": "user2024",`
> *   `"password": "user2024"`
> * `}`
* i. Run demotestdata_step3.sql

* j. Run user_step4.sql

8. Refresh your tables/final_capstone db

9. In pgAdmin: Run step_4 again
a. Make sure you are running the 'grant permissions' for all of the tables

10. Refresh/rerun java server

11. Run vue.js

12. Your database should have ‘user2024’ to utilize for demo purposes 


# Troubleshooting Common Issues
 
## If you want to reset your data within your tables 

1. Go to the file “droptables_USE_THIS_TO_RESET_DATA.sql” and run it

2. Run creatingdb_step4.sql 

## 500 error: Authentication Permission Denied

1. Go to user_step2.sql 

2. Run the following scripts ONLY and do not run the CREATE USER: 

* The issue is you are not able to get authorization to access all of the tables. The script below allows direct access for all tables within the database for you to access. 

* If you have run the script before, deleting the data from the tables does not fully delete the previous data for final_capstone_owner and final_capstone_appuser as they are already created. You need to grant the permissions again for the roles. 

-- GRANT ALL ON ALL TABLES IN SCHEMA public TO final_capstone_owner;
-- GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO final_capstone_owner;
-- GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO final_capstone_appuser;
-- GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO final_capstone_appuser;

