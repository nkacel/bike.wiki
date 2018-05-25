# How to get SQLite data ?

Working with the SQLite Database is fairly simple because you can use it as the file system database or in memory database.To be able to get started with SQLite, you will want to go to this web site [sqlite.org](https://www.sqlite.org/index.html) go to the [/download.html](https://www.sqlite.org/download.html) page and you can download the command line tools for you particular operating system.

For Mac OSX download sqlite-autoconf-*.tar.gz from source code section

# How to install SQLite command line tool ?

### Run the following command :

> $ tar xvfz sqlite-autoconf-3071502.tar.gz

> $ cd sqlite-autoconf-3071502

> $ ./configure --prefix=/usr/local

> $ make

> $ make install


Once you have installed the command line tools for SQLite, go to the root of your project, which should be in your bike folder  where we have created the spring boot project and we can add the database there, before we can check to see if we have the right version or the tools installed by simply going to sqlite3 and than just passing in the -version switch **$sqlite3 -version**

![sqlite3 -version](https://github.com/nkacel/bike/blob/master/img/Capture%20d%E2%80%99%C3%A9cran%202018-05-25%20%C3%A0%2022.14.49.png)

. If you get a version reported back then your Sqlite command line are installed correctly.

# How to create a database ?
To create a new database you need to type on the sqlite3 command and give it a file name or database name. I'am going to call the name **sqlite3 bike.db** 
![create db](https://github.com/nkacel/bike/blob/master/img/Capture%20d%E2%80%99%C3%A9cran%202018-05-25%20%C3%A0%2022.29.10.png)

When you hit enter it's going to take you in the command prompt for SQLite and you can view some of the tools thats available by taping **.help**

![help](https://github.com/nkacel/bike/blob/master/img/Capture%20d%E2%80%99%C3%A9cran%202018-05-25%20%C3%A0%2022.35.22.png)

and that to show you that there are not table currently in here, you can do the **.tables** command line and currently we have not tables.

![tables](https://github.com/nkacel/bike/blob/master/img/Capture%20d%E2%80%99%C3%A9cran%202018-05-25%20%C3%A0%2022.35.40.png)

To make creating the tables structure easy for this project I hav created an sql folder on bike repository of this github and you can see that we have a [bike.sql](https://raw.githubusercontent.com/nkacel/bike/master/sql/bike.sql) file here. If I click on that, we have some commands to create a bike table, create a sequence for that table and insert some registration into it.

So samply I can copy this commands, I can go back to my sqlite prompt, entrer this commands to create my database

![create db](https://github.com/nkacel/bike/blob/master/img/Capture%20d%E2%80%99%C3%A9cran%202018-05-25%20%C3%A0%2022.48.59.png)

  