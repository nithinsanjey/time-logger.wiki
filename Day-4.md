# Day 4
Feb 17

It is Saturday, so i spent a considerable amount of time here. 

View the commit at [https://github.com/nithinsanjey/sample-servlet/commit/3becd04d7c7ea4de35490b8fbb342888df3a7483](https://github.com/nithinsanjey/sample-servlet/commit/3becd04d7c7ea4de35490b8fbb342888df3a7483)

So the main files changes are,
notes.html
Login.html - to redirect to Notes on successful login
Notes.java - servlet for NotesProcess
UserNotes.java - POJO/Bean
UserNotesDAO.java - DAO for UserNotesDAO

By this time the idea is to create a portal for adding notes with time logger so that we can just keep adding notes but my final aim is to show the time spent on each task by finding the time difference from the previous task note logged time. 

So to start with i have added some task at Todo file and completed it one by one.

I created a table with the following structure to store the user notes.
1. `+----------+--------------+------+-----+---------+-------+`
1. `| Field    | Type         | Null | Key | Default | Extra |`
1. `+----------+--------------+------+-----+---------+-------+`
1. `| username | varchar(30)  | NO   | MUL | NULL    |       |`
1. `| notes    | varchar(100) | NO   |     | NULL    |       |`
1. `| date     | date         | YES  |     | NULL    |       |`
1. `| time     | time         | YES  |     | NULL    |       |`
1. `+----------+--------------+------+-----+---------+-------+`

Created the [UserNotes.java](https://github.com/nithinsanjey/sample-servlet/blob/3becd04d7c7ea4de35490b8fbb342888df3a7483/src/session/UserNotes.java) POJO for referring to this table.

It has methods to call the UserNotesDAO for data access.

Created [UserNotesDAO.java](https://github.com/nithinsanjey/sample-servlet/blob/3becd04d7c7ea4de35490b8fbb342888df3a7483/src/session/UserNotesDAO.java) DAO class for accessing the user_notes table.
It has methods 
1. public static int saveNote(String username, String notes, Date date, Time time)
1. public static List<UserNotes> getAllNotes(String username)
which are called from UserNotes POJO.

Finally I created the [Notes.java](https://github.com/nithinsanjey/sample-servlet/blob/3becd04d7c7ea4de35490b8fbb342888df3a7483/src/session/Notes.java) servlet file to make use of the DAO methods and to produce the appropriate response. The Date and Time conversion stuff between java.util.Date and java.sql.Date was little tricky, but such conflicts was removed using googling :).

By this time the number of java files are increasing and I am maintaining them all in one folder which is bad. I should restructure the file logically by putting them in different folders.

By now I start testing the application by adding notes. My intent is to use this daily as I work so that I can know/track what I am doing. Inspired from ["set a watch upon your action"](https://www.edhelper.com/poetry/Wishing_by_Ella_Wheeler_Wilcox.htm) from Wilcox's inspiring poem.

So I need not have my notes in the application forever. I can just use if for a day or so and reset things after evaluating my day. So I needed another feature for "delete all notes". This feature is the next commit - [https://github.com/nithinsanjey/sample-servlet/commit/c52625fba6ffa0e96e523ead4cf8edd4eafa7647](https://github.com/nithinsanjey/sample-servlet/commit/c52625fba6ffa0e96e523ead4cf8edd4eafa7647).

Along with the delete feature I also made the notes to be displayed in a table. I also introduced logic to display the difference in time from the previous task in the table.

Major file modifications are,
header.html - to include the css for table design
notes.html - added a delete button
Notes.java - added the time difference calculation logic and table formatting html tags
Then the usual stuff for any feature introduction in servlet :)
NotesDelete.java - servlet for deleting the notes processing
UserNotes.java - To add delete function
UserNotesDAO.java - To access the database to make our updates, i.e to delete the notes inserted by that user

I think this application is almost complete now. Will wind up tomorrow with some tinkering or bug fixes if any, maybe. :)