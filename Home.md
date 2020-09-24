**This is a system in which we can view and manage data about the users' activity.**

#  DATA 
###  The users can have the next characteristics: 
id, login_name, first_name, last_name 
(e.g. id: 1, login_name: hughes, first_name: James, last_name: Hughes). 

- For these users we will keep track of their activity in a certain app (e.g. Facebook). Therefore we have a definite list of actions, which I've called counters.
  These counters can be of 4 types:   SUM, MAX, SET, LAST 

###  The counters will have the following characteristics: 
id, type, counter_name, counter_value, date_of_change, user_id 
(e.g. id: 1, type: 3, counter_name: version, counter_value: 11.03.235, date_of_change: 2020-07-01 00:00:00.0, user_id: 1). 

# JAVA GUI

###  SECTION 1
<a href="https://imgur.com/t1btq8b"><img src="https://i.imgur.com/t1btq8b.png" title="source: imgur.com" /></a>
- Label1: "Month"
    - next to it: A field with the current month
- Label2: “Nb users in X”, where X is the current month, 
    - next to it: A field with the vlue of that number (e.g. 25) 
- Field + Label for “Days used” 
- Button called “Show users”.
       - when pressed, triggers a pop-up of a table with all the users that were active in that month
       - this pop-up has a button called "export" that, when pressed will export the displayed table into an excel file
<a href="https://imgur.com/p3AGHcc"><img src="https://i.imgur.com/p3AGHcc.png" title="source: imgur.com" /></a>

- Button called "Switch to Section 2"

###  SECTION 2
<a href="https://imgur.com/5jISOoO"><img src="https://i.imgur.com/5jISOoO.png" title="source: imgur.com" /></a>

- Two JDateChoosers called "Start Date" and "End Date" which we can modify, and which, by default have the current date.
- A table which displays the users who were active between the 2 specified dates.
    - In the event of a date being changed, the code executes a query which brings all the users who have been active between the new dates.
- Two JLists:  Available counters and Selected counters.
    - Available counters: A list containing all the possible counters that we have.
    - Selected counters: A list in which we can add counters by selecting them from the previous list and pressing the "Add" button. We can also remove counters by selecting them and pressing the "Remove" button.
- A checkbox called: "All Users"
- Two buttons:
    - Show selected counters: 
        - If "All Users" is ticked, then we will display in the second table, all the counters registered between the start and end date, for all users;
        - If "All Users" is unticked, then we will display in the second table, all the counters from the "selected counters" list that have been 
          registered between the start and end date, for the user selected in the previous table;
    - Show all counters
        - If "All Users" is ticked, then the button is disabled;
        - If "All Users" is unticked, then we will display in the second table, all the counters registered between the start and end date, for the 
          selected user.

# MySQL DATABASE - MySQL Workbench
### Table of Counters
<a href="https://imgur.com/lBCK9vs"><img src="https://i.imgur.com/lBCK9vs.png" title="source: imgur.com" /></a>
### Table of Users
<a href="https://imgur.com/8eOn6yS"><img src="https://i.imgur.com/8eOn6yS.png" title="source: imgur.com" /></a>










