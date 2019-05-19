## MySQL

Yes, i know what you are thinking, a factions plugin with MySQL support? and the answer is: YES 
This has been always wanted by users (included me) since using YML & JSON files can end up in a huge folder full of MB.

## How to set it up?

Just toggle on this option in the Main-Config.yml file  (it is the first option)
```yaml
use-mysql-mode: true

´´´

And then configure your database details in the MySQL.yml file and restart your server:

```yaml
host: yourhost
port: yourport
database: databasename
username: yourusername
password: yourpassword

```