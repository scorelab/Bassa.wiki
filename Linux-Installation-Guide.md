# Installation Guide (Linux)
### Open Terminal and Execute the following commands
1) Change Directory to the folder where you want to install Bassa
2) To clone the project, type: ` https://github.com/scorelab/Bassa.git`
3) Go into the project directory by `cd Bassa`
4) To start installation, run the command: `./setup.sh`
5) If you don't have a SQL Client installed, step 4 will have already started the installation of it for you. After the installation has finished, you'll be prompted to enter a password, remember the password that you type as you will require it later in the setting up process.
6) Now you need to setup the database for Bassa,run the following commands in the terminal:
   a) `mysql -u root -p` 
   b) Enter the password for your SQL client 
   c) `use bassa;`
   d) `set autocommit=0; source Bassa.sql; Commit;` (This imports data into the database from the .sql file)
   e)  Open components/core/DBCon.py in the project folder and setup database username and password.
7) To test the server, run the following commands: 
```
   $ cd components/core
   $ python Main.py
```
8) For setting up the UI, change directory to 'Bassa' and run the following commands:
```
   $ cd ui
   $ npm install
```
9) To run Bassa, execute the following command in terminal:  `gulp serve`

### Troubleshooting
1) While testing the servers, you can get a potential error of Flask directory not being found. To resolve this, execute the following commands: 
```
   $ sudo apt install python-pip
   $ pip install Flask
```
2) While giving the command `npm install` in step 9, you can get an error that says npm is not installed. To resolve this, execute the following commands:
```
   $ sudo apt install npm
```

### Now you're all set to run Bassa on your Linux system. 