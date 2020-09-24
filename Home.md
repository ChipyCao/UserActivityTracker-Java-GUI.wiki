/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
**This is a system in which we can view and manage data about the users' activity.**


/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
/// DATA ///
# The users can have the next characteristics: 
id, login_name, first_name, last_name 
(e.g. id: 1, login_name: hughes, first_name: James, last_name: Hughes). 

- For these users we will keep track of their activity in a certain app (e.g. Facebook). Therefore we have a definite list of actions, which I've called counters.
  These counters can be of 4 types:   SUM, MAX, SET, LAST 

# The counters will have the following characteristics: 
id, type, counter_name, counter_value, date_of_change, user_id 
(e.g. id: 1, type: 3, counter_name: version, counter_value: 11.03.235, date_of_change: 2020-07-01 00:00:00.0, user_id: 1). 

/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
/// JAVA GUI ///

# SECTION 1
-Lable1: "Month"
    -next to it: A field with the current month
-Label2: “Nb users in X”, where X is the current month, 
    -next to it: A field with the vlue of that number (e.g. 25) 
-Field + Label for “Days used” 
-Button called “Show users”.
       -> when pressed, triggers a pop-up of a table with all the users that were active in that month
         -> this pop-up has a button called "export" that, when pressed will export the displayed table into an excel file
-Button called "Switch to Section 2"
![](https://imgur.com/Vlb47ac)

    










