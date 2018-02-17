## Day 2
Feb 15

Did not commit anything for valentine's day. Was too tired of doing nothing. Glad for that!!

Coming back, by this time I needed an idea to implement in the project. The project that i chose to commit first was a sample project that created a login for user with HttpSession and it did not even use database. I never have even created a proper login feature before with database connection with session. 

So the idea I conceived was to make a login application that should validate username and password from my database. If the credentials are correct then I should redirect them to an empty profile page, as of now. And to implement a parallel Logout feature as well. I even created a ToDo file to keep track of my tasks. I have discussed the design idea in the next heading which i think i the purpose of this journal.

This feature takes some time to develop. But now, for today, what I wanted to do was to use web.xml to save my configuration details. I know that database connectivity task, when done for the first time, has some hiccups. So I wanted to do that out for my future progress.

One of the main uses of web.xml is to save our configuration details at one place and access it from any place at our project. I am using MySql database, so I have connection url, database driver class name, database username and password which needs to be used when I have to connect to the database. So instead of hardcoding these details into java code. I can save them in web.xml and use it whenever i need them from web.xml. So, it goes like this:

1. > `` <context-param>``
1. >   	``<param-name>MysqlUrl</param-name>``
1. >   	``<param-value>jdbc:mysql://localhost:3306/mydb?autoReconnect=true&amp;useSSL=false</param-value>``
1. >   ``</context-param>``
1. >   ``<context-param>``
1. >   	``<param-name>MysqlDriver</param-name>``
1. >   	``<param-value>com.mysql.jdbc.Driver</param-value>``
1. >   ``</context-param>``

I set up a basic database connectivity with a sample table and checked it out. It works.

## Design Ideology

The aim is to connect to db with web.xml config details and to insert username entered. 

The webpage, as of now, just has a textbox with username, and any name typed in will make that username login and take to empty profile page. I am trying to add that username typed in to database as well, just to make an interaction to the database to test connectivity.

I have a database with a table name user_tbl, which is like,
+-------+--------------+------+-----+---------+----------------+
| Field | Type         | Null | Key | Default | Extra          |
+-------+--------------+------+-----+---------+----------------+
| id    | int(11)      | NO   | PRI | NULL    | auto_increment |
| name  | varchar(100) | NO   |     | NULL    |                |
+-------+--------------+------+-----+---------+----------------+

I have created 4 java files for this.
src/session/Login.java  -  extends HttpServlet
src/session/Logout.java  -  extends HttpServlet
src/session/User.java  -  POJO 
src/session/UserDAO.java  -  DAO for database access

I will explain the reason for each of these files here.

### Login.java

