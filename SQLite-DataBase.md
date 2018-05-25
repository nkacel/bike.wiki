# How to get SQLite data ?

Working with the SQLite Database is fairly simple because you can use it as the file system database or in memory database.To be able to get started with SQLite, you will want to go to this web site [sqlite.org](https://www.sqlite.org/index.html) go to the [/download.html](https://www.sqlite.org/download.html) page and you can download the command line tools for you particular operating system.

# How to install sqlite command line tools ?
Once you have installed the command line tools for SQLite, go to the root of your project, which should be in your bike folder  where we have created the spring boot project and we can add the database there, before we can check to see if we have the right version or the tools installed by simply going to sqlite3 and than just passing in the -version switch **$sqlite3 -version**

![sqlite3 -version](https://github.com/nkacel/bike/blob/master/img/Capture%20d%E2%80%99%C3%A9cran%202018-05-25%20%C3%A0%2022.14.49.png)

. If you get a version reported back then your Sqlite command line are installed correctly.

# How to create a database ?
To create a new database you need to type on the sqlite3 command and give it a file name or database name  
  