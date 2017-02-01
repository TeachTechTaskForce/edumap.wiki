## In an ideal world
i.e. Linux or Mac OS, rails + PostgreSQL are installed and running...

*(the gem JSON is not compatible with Ruby 2.4.0 so stick with 2.3.X)*

    git clone https://github.com/TeachTechTaskForce/edumap.git
    cd edumap/edumap
    gem install bundler
    bundle install
    rake db:create
    rake db:migrate
    rake db:seed
    rails s

And visit http://localhost:3000/

### Extra steps for getting Edumap up and running on Windows
Thanks to Hiram Abraham!
- Install Postgres to keep the app from screaming about that
  - you might get an error like `[could not connect to server: Permission denied. Is the server running locally and accepting connections on Unix domain socket "/var/pgsql_socket/.s.PGSQL.5432"?]`
- If you want to set up initial databases with passwords (notes from Windows 8.1)
  - Likely to see error: `fe_sendauth: no password supplied.`
  - This is resolved by changing the pg_hba.conf file with a text editor. The changes should look something like this:
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD
# IPv4 local connections:
host    all             all             127.0.0.1/32            trust
# IPv6 local connections:
host    all             all             ::1/128                 trust (edited)
```
  - If the part under METHOD says anything but trust (i.e. mine said md5 because of password requirement) change it to trust.
- error "FATAL: role <username> does not exist". This has to be resolved by creating a role in Postgres with the current username.
  - Start by running the command psql -h localhost -U postgres in your terminal. Something like this should pop up:
```
postgres=#
```
  - then enter `CREATE ROLE <username> superuser;`
- All rakes should work after the above.
- You may get an error viewing the Edumap page on localhost
  - have to add the following line to assets.rb in config/initializers:
```
Rails.application.config.assets.precompile += %w( filterrific/filterrific-spinner.gif )
```
- you may actually need to create a database with the username. So if the rakes still don't work after the above, go back into postgres with the above terminal command and add this command:
```
CREATE DATABASE <username>;
```