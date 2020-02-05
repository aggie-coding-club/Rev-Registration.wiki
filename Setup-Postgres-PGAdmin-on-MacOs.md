# Setup Postgres/PGAdmin on MacOS
  - `brew install postgresql`
  - `brew services start postgresql`
    - these two commands would install and run the postgressql server, you can check by running `psql postgres` and seeing a postgres command prompt
  - `brew cask install brew pgadmin4`
    - This installs PGAdmin, which is a GUI for managing PostgresQL databases
  - If you get an error `role "XXX" does not exist`, run the following commands in terminal:
    - `initdb /usr/local/var/postgres`
    - `/usr/local/opt/postgres/bin/createuser -s postgres`