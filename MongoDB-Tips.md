
## create database and authorize

    use <dbname>
    db.createUser({user: "<username>", pwd:"<password>", roles: [{role:"readWrite", db: "<dbname>"}]})

## import & export

    mongoimport --host <ip> --port <port> --username <username> --password <password> --collection <table_name> --db <dbname> --file <json_file>

    mongoexport --host <ip> --port <port> --username <username> --password <password> --collection <table_name> --db <dbname> --out <json_file>

## export with query

    mongoexport --host 172.16.6.58 --port 27017 --username user --password admin --collection mockApiDefinition --db mock-server --query "{name: 'CHECK_PASSWORD'}" --out mockApiDefinition.json

## remove document

    db.getCollection('mockApiDefinition').remove({name: 'RECHARGE'})

## execute js by mongo command

    mongo 127.0.0.1:27017/test userfindone.js