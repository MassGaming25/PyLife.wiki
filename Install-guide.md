## Intro
Welcome to the install guide for Pylife!
In this guide i will guide you through the complex installation of the Pylife game.

Firstly download the source code via the releases tab.

## Chapter 1: Getting the database ready
Firstly you will need a database to store all data regarding pysims, their relations and the in game date.
For this i recommend mySQL 8.0 with a graphical interface like PHPmyadmin or SQL workbench.

When the database server is up and running, get the sql file from the downloaded files and run it.
After the script is done running, verify if the you have the following schemas:
- Pysims: The main schema, contains all Pysims and some relations.
- friendship: Contains all friendship data.
- date: Stores the in game date

## Chapter 2: Setting database connection info
First, open the pysims_connect.py file in any editor. After this, fill in the following information:
- the IP address of the db or localhost
- The SQL username (You can use root for this if you are not experienced with SQL)
- The SQL password (When installing mySQL you will be asked to set one)
- The name of the database (pylife by default when created from sql script)
Once this is filled in you shoulf be able to play Pylife

## Chapter 3: Starting Pylife for the first time
For this, simply run the pylife.py script, this will start the game and show you the main menu.

## Outro
You have reached the end of this guide. 
If there are any problems, please start an issue on the issues page.
Otherwise, enjoy the game :)