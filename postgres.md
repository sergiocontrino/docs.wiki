# PostgreSQL

N.B. 9.1 needs patching
Example with 9.3


##Install:
$ sudo apt-get install postgresql-9.3

##Set the database as SQL_ASCII
Note: it was easier with 8.x

run psql as postgres

`sudo -u postgres psql`

and issue these commands:

`update pg_database set datallowconn = TRUE where datname = 'template0';`

`\c template0`

`update pg_database set datistemplate = FALSE where datname = 'template1';`

`drop database template1;`

`create database template1 with template = template0 encoding = 'SQL_ASCII' LC_COLLATE='C' LC_CTYPE='C';`

`update pg_database set datistemplate = TRUE where datname = 'template1';`

`\c template1`

 `update pg_database set datallowconn = FALSE where datname = 'template0';`

screen shot:
<pre>
postgres=# update pg_database set datallowconn = TRUE where datname = 'template0';
UPDATE 1
postgres=# \c template0
You are now connected to database "template0" as user "postgres".
template0=# update pg_database set datistemplate = FALSE where datname = 'template1';
UPDATE 1
template0=# drop database template1;
DROP DATABASE
template0=# create database template1 with template = template0 encoding = 'SQL_ASCII' LC_COLLATE='C' LC_CTYPE='C';
CREATE DATABASE
template0=# update pg_database set datistemplate = TRUE where datname = 'template1';
UPDATE 1
template0=# \c template1
You are now connected to database "template1" as user "postgres".
template1=# update pg_database set datallowconn = FALSE where datname = 'template0';
UPDATE 1
</pre>


Edit configuration, usually in /etc/postgresql/9.3/main/postgresql.conf

$ sudo pico /usr/share/postgresql/9.3/postgresql.conf
Add: PORT=5432
Press: <Ctrl>+<X> ; <Shift>+<Y> ; <Enter>

sudo su - postgres
/etc/init.d/postgresql restart


$ sudo mv /usr/share/postgresql/9.1/pg_hba.conf.sample /usr/share/postgresql/9.1/pg_hba.conf
$ sudo pico /usr/share/postgresql/9.1/pg_hba.conf
Add: host    all         all         0.0.0.0/0             password
Press: <Ctrl>+<X> ; <Shift>+<Y> ; <Enter>

$ sudo adduser sql
Follow steps adding password `sql`

$ sudo su
$ su postgres
$ createdb userprofile
$ psql userprofile
$ CREATE USER sql WITH PASSWORD 'sql';
$ GRANT ALL PRIVILEGES ON DATABASE userprofile to sql;
$ \q
$ exit
