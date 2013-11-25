### PostgreSQL

$ sudo apt-get install postgresql-9.1
$ sudo pico /usr/share/postgresql/9.1/postgresql.conf
Add: PORT=5432
Press: <Ctrl>+<X> ; <Shift>+<Y> ; <Enter>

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
