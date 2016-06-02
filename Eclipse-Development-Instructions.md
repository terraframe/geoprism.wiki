Here is what you need to know to setup Eclipse for GeoPrism development

# Install PostgreSQL

As of this writing, the version of Postgres to download for Runway SDK development is PostgreSQL 9.3

# Download and configure Eclipse

As of this writing, the latest version of Eclipse to support AJDT, which is the AspectJ visual development toolkit, is Luna. Since support for Java 6 is being abandoned for Runway, you will need to download the version of Kepler that supports Java 8.

Download: http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/lunasr2

Modify the eclipse.ini file and change the following properties:

`-Xms40m
-Xmx512m` 

to 

`-Xms256m
-Xmx1536m` 

### Mac OSX

Locate the eclipse.ini file by right clicking on the "eclipse.app" file and select "Show Package Contents". Navigate to "Contents->MacOS->eclipse.ini".

# Download Plugins

### EGit
EGit should be included with Eclipse Luna

### Maven Integration for Eclipse - m2e (aka m2eclipse)
m2e should be included with Eclipse Luna

### Maven Integration for Eclipse - WTP (AKA m2e-wtp)
m2e-wtp should be included with Eclipse Luna

### Maven Integration for AJDT 
    Help -> Install New Software

Enter the site URL: http://dist.springsource.org/release/AJDT/configurator/

### M2E connector, buildhelper

Mac OSX

    Eclipse -> Preferences ->

Windows
    
    Window -> Preferences -> 

and then

    Maven -> Discovery -> Open Catalog. Search for buildhelper (by Sonatype)

# Download and Configure GeoPrism

In Eclipse:

    File -> Import -> Git -> Projects From Git -> Clone URI

Set:

    URI: git@github.com:terraframe/geoprism.git
    Host: github.com
    Repository path: terraframe/geoprism.git
    User: git

Click "Next". Follow the wizard, and when asked to select projects to import select the following (at a minimum):

* dev
* master

Click to download the repository

Select "Import existing projects"

Select all of the projects to import and make sure that "Search for nested projects" is checked.


# Configure Projects

### Configure the database properties

For running the test suite in the geoprism-server project, modify the file

    server.properties

And modify the properties

    user=geoprism
    password=geoprism
    databaseName=geoprism

Log into the database as the root user, which is probably "postgres" in your development database.

    psql -U postgres -d postgres -h localhost -p 5432

Create the database

    create database geoprism;

Switch to the new database

    \connect geoprism

Upgrade the database to support PostGIS

    create extension postgis

Create the geoprism database user

    CREATE USER geoprism ENCRYPTED PASSWORD 'geoprism';


### Configure maven build

Create a new maven build and define the following

    goals: clean install -P geoprism-cargo-run-debug
    params: configuration.dir

Define the base directory

    ${workspace_loc:/geoprism}

Add a new parameter

    Name: configuration.dir
    Value: ${workspace_loc:/geoprism-platform}/Customer_projects/<Project Config Directory>


    