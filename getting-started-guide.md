## In an ideal world
    git clone https://github.com/andyras/edumap.git
    cd edumap/edumap
    gem install bundler
    bundle install
    rake db:create
    rake db:migrate
    rake db:seed
    rails s

And visit http://localhost:3000/

### Extra steps for getting Edumap up and running on Windows
- Install Postgres to keep the app from screaming about that
  - you might get an error like `[could not connect to server: Permission denied. Is the server running locally and accepting connections on Unix domain socket "/var/pgsql_socket/.s.PGSQL.5432"?]`