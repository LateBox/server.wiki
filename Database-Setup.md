Install the postgresql package.
`apt install postgres`

Check if postgres was installed and is runnning.
`systemctl status postgresql`

Switch to postgres user.
`sudo su - postgres `

Create a user for the database, not mandatory since postgres user is created by default.
`createuser --interactive`   

Create a database under name "lateboxDB".
`createdb lateboxDB`

Start postgresql service.
`sudo systemctl start postgresql`

Enable postgrsql service.
`sudo systemctl enable postgresql`


***

After the spring application is run for the first time.

Access the lateboxDB database shell using.  
`psql -d lateboxDB`

List users using.
`\du`  # list all users

List all tables using.
`\dt`  # list all tables

List table with name "table_name".
`\c table_name` # list table with "table_name" as a title

Note: MAKE SURE YOU ARE USING THE CORRECT DB CREDENTIALS IN THE SPRING APP.

url= jdbc:postgresql://localhost:5432/lateboxDB
username= postgres
password= 123