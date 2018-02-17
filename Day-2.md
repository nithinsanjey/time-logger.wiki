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
1.   `+-------+--------------+------+-----+---------+----------------+`
1.   `| Field | Type         | Null | Key | Default | Extra          |`
1.   `+-------+--------------+------+-----+---------+----------------+`
1.   `| id    | int(11)      | NO   | PRI | NULL    | auto_increment |`
1.   `| name  | varchar(100) | NO   |     | NULL    |                |`
1.   `+-------+--------------+------+-----+---------+----------------+`

I have created 4 java files for this.
src/session/Login.java  -  extends HttpServlet
src/session/Logout.java  -  extends HttpServlet
src/session/User.java  -  Bean 
src/session/UserDAO.java  -  DAO for database access

I will explain the reason for each of these files here.

### Login.java

This is the servlet file that processes our submitted input. It can be thought as a controller as well because gets our input and passes the control accordingly. It uses User and UserDAO classes.

### User.java

This format file is called a Bean. If you look at the [file](https://github.com/nithinsanjey/sample-servlet/blob/304c29ab6f1c5d1a541476826b47788a341f2bb2/src/session/User.java), it has only attributes and getter, Setter. It should also have a no-arg public constructor(which is default here). This class is used to represent my database user_tbl. Since id is auto-increment, i have skipped its properties. This class helps me to just create an object of User and use the set method(s) to set all the attributes and I can do operations like insert to database easily, which i am using in UserDAO class.

### UserDAO.java

DAO means Data Access Object. Its a design pattern too :) just like Controller(MVC). Design patterns are some tricks to solve some standard problem already faced. There are 100s of those. They were started by Gang of Four, but seriously when is the second edition of it coming? :).

UserDAO is used to make the database access. The file is [here](https://github.com/nithinsanjey/sample-servlet/blob/304c29ab6f1c5d1a541476826b47788a341f2bb2/src/session/UserDAO.java). Here i have actually used the web.xml file's connection data to connect to my database. 

setApplication() method is used to set the servletContext from [Login.java](https://github.com/nithinsanjey/sample-servlet/blob/304c29ab6f1c5d1a541476826b47788a341f2bb2/src/session/Login.java) line 32, this is done in Login.java because only there we can have access to web.xml and i am giving that access to my DAO by this set method (the word 'access' is used in an abstracted sense). 

OMG, i should have documented this on actual day2 itself, i found a mistake in my code. Its with the getConnection() method. This method creates a new connection object each time it is called for the same database. I could have actually make a connection static attribute for UserDAO and the getConnection can create object only when con == null, which happens when we call getConnection the first time. The next time onwards we need not create new object and just return the already created connection object, since it will not be null this time.

I have rectified this change with another good design pattern (Singleton) in my next day. 

The save(User u) method, note the use of User bean class, to insert the username into the database.

Now i recommend going to [Login.java](https://github.com/nithinsanjey/sample-servlet/blob/304c29ab6f1c5d1a541476826b47788a341f2bb2/src/session/Login.java) and to understand the flow of control and object allocations. It should all make sense now.

### Logout.java 

This is just to empty the session attribute and to invalidate it, so that another user can login.