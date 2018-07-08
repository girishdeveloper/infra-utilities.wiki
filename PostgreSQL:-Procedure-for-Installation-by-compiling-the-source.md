 PostgreSQL: Procedure for Installation by compiling the source

--------------------------------------------------------------
PostgreSQL is one of the most robust RDBMS in open-source. Here is an illustration on installation of PostgreSQL.
This document explains in source compile and installation w.r.t. CentOS 6.8.
Download the source from the below url.

https://ftp.postgresql.org/pub/source/v9.6.1/postgresql-9.6.1.tar.gz

I downloaded postgresql-9.6.1.tar.gz of 24MB in size.

UNDERSTANDING THE ARCHITECTURAL FUNDAMENTALS
--------------------------------------------
PostgreSQL is a client/ server model. A PostgreSQL session consists of the following processes/ programs.
- A server process => This process is called postmaster. Its functions are-
- Manages database files;
- accepts connections to the database from client applications; and
- perform actions on the database on behalf of client process(es).
- A client process => Frontend Application. These can be of diverse nature:
- textual/ console tool;
- GUI;
- web application; or
- a specialized database maintenance tool.

The client and server can be on same or different hosts. The communication between client and server is done over TCP/IP.
The port which PostgreSQL server process (postmaster) listen by default is 5432; this is stored in the environment variable PGPORT.
All client process should communicate through the port that is listened by the server process.
The maximum connections that can be simultaneously catered by the server process is set to 100, by default.
By default, the server process listens to `loopback`. This value can be:
- comma-separated hostnames
- comma-separated ip addresses
- 0.0.0.0 => all IPv4 addresses
- :: => all IPv6 addresses
- * => all available IP interfaces.

------------------------------------------------------------------------------------------------------------------------------------

Before starting our source compilation, we need to resolve the package dependencies.

# install dependency for compiling postgresql from source

# required packages are readline-devel and ncurses-devel(the latter will be installed along with readline-devel as it required for readline package too)

sudo yum install -y readline-devel

Start process for compiling the source package for PostgreSQL 9.3.1
--------------------------------------------------------------------
Extract the tar.gz package downloaded to a separate folder.
Switch user to root user or a sudo user as I have done in this illustration.
Change your directory to that folder. Now, compile within this folder.

Start by executing configure script with required parameters.
Then, execute make command for installation.

#compile source downloaded

sudo ./configure --prefix=/usr/local/pgsql --datadir=/usr/local/pgsql/data --with-openssl

sudo make

sudo make install

As in the above commands, you may create the directory if required by the configure script to execute successfully.
PostgreSQL source is compiled and installed.

Now, we need to make it workable, up and running.

Create a new user postgres. This user will be the owner for PostgreSQL processes.
This user will be used for configuring, running and maintaining PostgreSQL.

#Create a user postgres

sudo useradd postgres

#set password for user postgres

sudo passwd postgres

You need to change the ownership of the either the data directory or the entire installation, whichever suits you.

#Change the ownership of the data directory.

chown -Rf postgres /usr/local/pgsql/data

OR

#better change the ownership of the entire installation to user postgres

chown -Rf postgres /usr/local/pgsql

Switch to the new user for created for PostgreSQL.

sudo su - postgres

You are now at the home directory of user postgres. For PostgreSQL to run the server process (postmaster), you need to create a database cluster.

What is a database cluster?
---------------------------
Before you can do anything, you must initialize a database storage area on disk. We call this a database cluster or catalog cluster.
A database cluster is a collection of databases that is managed by a single instance of a running database server.
In file system terms, a database cluster is a single directory under which all data will be stored. We call this the data directory or data area.
There is no default location for the data directory; you will specify this on initialization of the database cluster.
---------------------------------------------------------------------------------------------------------------------------------------
Till now, we have seen the data directory /usr/local/pgsql/data. If you are thinking that this directory will contain the database cluster, you are mistaken.
Instead, PostgreSQL will use the content of this directory to make a database cluster in the folder path specified by you.
Here, let use create a PostgreSQL database cluster at /usr/local/pgsql/data1 directory. This directory is non-existent.

#create a postgresql database cluster

/usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data1

OR

/usr/local/pgsql/bin/pg_ctl initdb -D /usr/local/pgsql/data1

NOTE: The above command will only run under the user owning the PostgreSQL installation.

Your PostgreSQL database cluster is ready.
NOTE: Only your database cluster setup is ready and not the database. Database you will have to create separately. To create one, you must have the server process up and running.

Starting the database server
----------------------------
Now, we need to up the server process of PostgreSQL so that, the installation is able to listen to any client process.
Here, specify the folder path of your database cluster just created.

#start server process

/usr/local/pgsql/bin/postmaster -D /usr/local/pgsql/data1 >> path_to_logfile &

Alternatively, you may execute the below command. Remember, the logs directory and server.log should be owned by the user owning the PostgreSQL installation.

/usr/local/pgsql/bin/pg_ctl -D /usr/local/pgsql/logs -l /usr/local/pgsql/logs/server.log start


You may check if the server is up and running.

#check the process

[postgres@girish ~]$ ps -elf | grep -i post | grep -v -e postfix -e grep

0 S postgres 30519 1 0 80 0 - 72571 poll_s 12:29 ? 00:00:00 /usr/local/pgsql/bin/postmaster -D /usr/local/pgsql/data1

1 S postgres 30521 30519 0 80 0 - 72571 ep_pol 12:29 ? 00:00:00 postgres: checkpointer process

1 S postgres 30522 30519 0 80 0 - 72571 ep_pol 12:29 ? 00:00:00 postgres: writer process

1 S postgres 30523 30519 0 80 0 - 72571 ep_pol 12:29 ? 00:00:00 postgres: wal writer process

1 S postgres 30524 30519 0 80 0 - 72648 ep_pol 12:29 ? 00:00:00 postgres: autovacuum launcher process

1 S postgres 30525 30519 0 80 0 - 36321 ep_pol 12:29 ? 00:00:00 postgres: stats collector process

4 S root 30987 30882 0 80 0 - 41532 - 13:01 pts/2 00:00:00 su - postgres

4 S postgres 31000 30987 0 80 0 - 27104 wait 13:02 pts/2 00:00:00 -bash

0 R postgres 31099 31000 0 80 0 - 27565 - 13:07 pts/2 00:00:00 ps -elf

---------------------------------------------------------------------------------------------------------------------------------------

Creating a new database
--------------------------
The database cluster and server process both are set and up. You may now create the database you want in postgresql.

#Create database by the following command.

/usr/local/pgsql/bin/createdb test

Launch PostgreSQL client
------------------------
So, the database also is created. You may use the client process, namely, /usr/local/pgsql/bin/psql
This will launch the client process where you may query for outputs. psql is a command shell for PostgreSQL.

#launch the client process

[postgres@girish ~]$ /usr/local/pgsql/bin/psql -h localhost -p 5432 test

OR

[postgres@girish ~]$ /usr/local/pgsql/bin/psql test

psql (9.6.1)

Type "help" for help.

test=#

HOLA!! But how to function in this shell? Any ideas!?
Well, the psql command shell has a message at the start. It says 'Type "help" for help.

#Type help command in the psql shell prompt.

test=# help

You are using psql, the command-line interface to PostgreSQL.
Type: \copyright for distribution terms
\h for help with SQL commands
\? for help with psql commands
\g or terminate with semicolon to execute query
\q to quit

test=#

Congratulations for your successful PostgreSQL installation!
Further, you may change the settings of PostgreSQL to make it more secure. 