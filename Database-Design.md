Database design of the project is as follows:

*Click on the image to enlarge.*

[[[images/diagram/DatabaseDiagram.png]]](images/diagram/DatabaseDiagram.png)

 * 'auth' and 'django' tables are created by Django and keep information related to the framework and its built-in authentication module.
 * auth_user table keeps all necessary account information.
 * healthtracker_userprofile keeps information about the user that is required by Fitster.
 * healthtracker_userrecipe keeps name and ID of any recipes created by users.
 * healthtracker_recipeitems relates food ndbno values to the created recipes.
 * healthtracker_userhistory keeps all the necessary information for anything (foods and activities) logged by the user.
