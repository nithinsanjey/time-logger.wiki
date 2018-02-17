# Day 3
Feb 16

This was a really productive day. Friday evening and I had more time to spend with this repo.

Commit is here - [https://github.com/nithinsanjey/sample-servlet/commit/4812df6f94049169216a0785f3e8debe373d11f3](https://github.com/nithinsanjey/sample-servlet/commit/4812df6f94049169216a0785f3e8debe373d11f3)

Added password field to [login page](https://github.com/nithinsanjey/sample-servlet/blob/4812df6f94049169216a0785f3e8debe373d11f3/WebContent/index.html). Create a new table user_login with structure, 
1. `+----------+-------------+------+-----+---------+-------+`
1. `| Field    | Type        | Null | Key | Default | Extra |`
1. `+----------+-------------+------+-----+---------+-------+`
1. `| USERNAME | varchar(30) | NO   | PRI | NULL    |       |`
1. `| PASSWORD | varchar(30) | NO   |     | NULL    |       |`
1. `+----------+-------------+------+-----+---------+-------+`

Added username and password for mysql to [web.xml](https://github.com/nithinsanjey/sample-servlet/blob/4812df6f94049169216a0785f3e8debe373d11f3/WebContent/WEB-INF/web.xml) as well.

The application now logins from database username and password validation. If the user is already logged in(we use sessions for saving the logged in user details) then he/she is taken to a newly created welcome page. Welcome page is empty as of now. 

Created and deleted certain java files for the updated application.

## Created/modified java files are:
ApplicationContext.java - 
DBConnection.java
UserLogin.java - POGO class
UserLoginDAO.java - for Database access
Login.java - Servlet
Logout.java - Servlet

### [ApplicationContext.java](https://github.com/nithinsanjey/sample-servlet/blob/4812df6f94049169216a0785f3e8debe373d11f3/src/session/ApplicationContext.java)
This class is solely created for the purpose of loading the web.xml(servlet context) details that is needed to connect to the database. I am setting the value of servlet context by using setServletContext() from the init method of Login.java servlet which is the place where we can access the web.xml.

I am using the details of web.xml in DBConnection which is another interesting new file created for connecting to database.

### [DBConnection.java](https://github.com/nithinsanjey/sample-servlet/blob/4812df6f94049169216a0785f3e8debe373d11f3/src/session/DBConnection.java)
DBConnection.java is an example of singleton design pattern usage. It allows only one Connection object creation that too in the getConnection method. It has a private constructor to make sure that we cant create any other instance of the class. So the only way to access Connection is to call the static method getConnection which return the created object if the object is not already created. I have used this getConnection method in UserLoginDAO.java. 

Note that I am using ApplicationContext.getServletContext() method in this class to use the database connection details.

### [UserLogin.java](https://github.com/nithinsanjey/sample-servlet/blob/4812df6f94049169216a0785f3e8debe373d11f3/src/session/UserLogin.java)
POGO/Bean class for user_login table. This is, as we know, used to refer to our database table. I have a validateLogin() function which calls UserLoginDAO to access the table to validate the login credentials.

[UserLoginDAO.java](https://github.com/nithinsanjey/sample-servlet/blob/4812df6f94049169216a0785f3e8debe373d11f3/src/session/UserLoginDAO.java)
DAO class to interact with our user_login table. Note that it uses our singleton class DBConnection.getConnection().

### [Login.java](https://github.com/nithinsanjey/sample-servlet/blob/4812df6f94049169216a0785f3e8debe373d11f3/src/session/Login.java)
Note that init() has ApplicationContext.setServletContext(getServletContext()) to set the ServletContext to access the web.xml content in other classes. The other part of the code have the Login servlet code as a controller. Ideally I should have named the file as LoginServletController.java.

### Logout.java
Not much of a modification in this file. It just resets the session attribute to resemble user logout.

## Deleted java files:
### Profile.java 
I no longer felt the need for this servlet as my idea gets around notes logging by this time
### User.java
 I could have updated this file instead of creating UserLogin.java. But since i stopped using user_tbl in place for user_login, similarly i was tempted towards creating UserLogin.
### UserDAO.java
Similar story for that of User.java