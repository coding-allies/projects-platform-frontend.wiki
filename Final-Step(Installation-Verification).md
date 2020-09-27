# Please follow these steps to check if you have installed all the apps.

#### ALL USERS: Startup and Create some databases

1. Login to psql.
  - For Mac, type `psql` from terminal.
    - If the response is, "Can't find database *yourUserName*", run `createdb -U yourUserName`, then run `psql` again.
  - For Linux, run `psql`.
  - For WSL, run `pgstart` and `psql` and enter your password if prompted.
2. You should be at a prompt that looks like `postgres=#` or `<your-username-here>=#`.
3. Create a new Database: Enter the following command: `CREATE DATABASE scproject;`. *Note the semicolon. If you forget it, your prompt will go to a new line and look like* `postgres-#`. *This means you have an unterminated command and the prompt will just keep going to new lines until you enter a semicolon*.
  - You should receive the feedback "CREATE DATABASE".
4. Since you already have the schema.sql in the project (under server/data), just need to create a .env file in the project with this variable (DATABASE_URL=postgres://your-psql-username:your-psql-password@LOCALHOST:5432/scproject) in the root. ) in there to link your node with psql.
5. Enter the following command: `psql -d scproject -f YOUR_FILE/PATH/TO/schema.sql;` to connect the schema.sql file to the `scproject` database. Note: DO NOT COPY PASTE THE PATH! Edit it first!
6. Verify that your databases were created by running `\l` (no semicolon). You should see a list of databases, including `scproject`. You should be able to connect to a database by running `\c DATABASE_NAME`, e.g. `\c scproject`.
> If running `\l` puts you into a view with the highlighted word `(END)` at the bottom of your terminal, you can type `q` to escape that view.
7. Verify the schema file is connected to the database, (run ```\c scproject;``` to go into db, then run ```\d;``` to see if tables are created, lastly run ```SELECT * FROM table-name;``` to check the contents in that table)

You can run `sudo services stop postgresql` to stop the psql server.

### Run the following commands in your terminal to make sure you have installed VScode(optional), Git, Node, Npm, Yarn:
- `code --version`(optional)
- `git --version`
- `node --version`
- `npm --version`
- `code`(optional)
  - should open VScode

#### Each command should report a version number of what’s installed (should look *similar* to below example). Should you run across any errors that give you trouble please let us know:

``` 
username@user $ code --version
1.40.2
f359dd69833dd8800b54d458f6d37ab7c78df520
x64
username@user $ git --version
git version 2.2.0
username@user $ node --version
v10.16.0
username@user $ npm --version
6.9.0
//should open VSCode
```


