1. Please check its [website](https://www.postgresql.org/download/linux/ubuntu/) `sudo apt-get install postgresql-12 postgresql-client-12`
2. Check the port number in `/etc/postgresql/12/main/postgresql.conf`, if it's `port = 5433`, you may change it to `port = 5432` if you like.
3. Edit `/etc/postgresql/12/main/pg_hba.conf`, set the auth mode to `trust` instead of the default `md5`.
4. Run `sudo service postgresql restart`.
5. Try to connect to the database using `psql -h localhost -p 5432 -U postgres`.
6. If you see the `postgres=#` prompt, then you're in. Then, use the SQL query `ALTER USER postgres PASSWORD '[mynewpassword]';` to change the password. Use `\q` to quit.
7. Edit `/etc/postgresql/12/main/pg_hba.conf`, set the auth mode back to the default `md5`.
8. Run `sudo service postgresql restart`.

Finally, you can fill in the database connection info in `config/database.yml` under the project.