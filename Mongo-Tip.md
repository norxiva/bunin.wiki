
## create database and authorize

    use <dbname>
    db.createUser({user: "<username>", pwd:"<password>", roles: [{role:"readWrite", db: "<dbname>"}]})

## import & export

    mongoimport --host <ip> --port <port> --username <username> --password <password> --collection <table_name> --db <dbname> --file <json_file>

    mongoexport --host <ip> --port <port> --username <username> --password <password> --collection <table_name> --db <dbname> --out <json_file>