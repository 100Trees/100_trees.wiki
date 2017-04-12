# PostGIS
PostGIS is an extension to Postgres that makes it easier to store and query spacial data. I think we should use it.

# Installation
##Install postgres and postgis.

#### Linux:
```
sudo apt-get install posgresql postgis postgis postgresql-9.3-postgis postgresql-9.3-postgis-scripts 
```
#### Mac:
Hasn't been verified on a mac, [goodluck](http://postgis.net/install/).
```
brew install postgresql postgis
```
##Create postgres user and database.
```
sudo -u postgres psql
CREATE USER <your account username> PASSWORD 'password';  # Skip if you already have a user
CREATE DATABASE trees with owner <your account username> ;
```
##Enable PostGIS
```
\connect trees;
CREATE EXTENSION postgis; # only need this first one really
CREATE EXTENSION postgis_topology;
CREATE EXTENSION postgis_sfcgal;
CREATE EXTENSION fuzzystrmatch;
CREATE EXTENSION address_standardizer;
CREATE EXTENSION address_standardizer_data_us;
CREATE EXTENSION postgis_tiger_geocoder;
```
## Celebrate!
![Celebrate!](https://media.tenor.co/images/2eba60994a448aa45aec4eb6e2214813/tenor.gif)