This page contains the discovered solutions to certain problems that may not be obvious at a glance.

## Reinitializing the Database

#### Reson:
Database has become corrupt and needs to be cleaned up. Manually making changes in the auto-generated tables and fields may cause errors.

#### Symptoms:
Inconsistent system operation.


#### Solution:
1. Stop the web server.
2. Delete the web application's schema from database.
3. In your django project folder, go to <PROJECT_ROOT>\<APPLICATION>\migraitons\ (_for this project it is fitster\healthtracker\migrations_).
4. Delete everythin except "\_\_init\_\_.py" file and "\_\_pychache\_\_" folder.
5. Go to "\_\_pycache\_\_" folder and delete everything.
6. Go back to the <PROJECT_ROOT> folder. This this the folder that contains "manage.py" file. (_for this project it is the fitster folder_).
7. Run the following commands:
```
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
``` 

System should now have a clean database schema reinitialized with all the new configurations and models.


## Changing the Hashing Algorithm

#### Reason:
The system does not automatically register the new hashing algorithm to be used during authentication when it is changed in the "settings.py".

#### Symptoms:
The new hashing algorithm is used when the password is written into database. But it is not used to check the validity of the password during authentication. Further investigation may reveal that the old hashing algorithm is still being used during authentication.

#### Solution:
After editing the "settings.py", [reinitialize the database](https://github.com/TalatCikikci/Fall2016Swe573_HealthTracker/wiki/Troubleshooting/_edit#reinitializing-the-database).

**NOTE:** This will delete any data that is in the database, before rebuilding with initial data.