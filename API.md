The API is developed with the fastAPI framework. The database `Postgres` is used in development. 

To initialize the program, you should go through this procedure.

1. Install Postgres and requirements.txt

2. configure a `.env` file.

```

MODE=development # or test
DEV_USERNAME=user1
DEV_PASSWORD=********
DEV_HOST=localhost
DEV_DB=volleyball_development
DEV_PORT=5432
DEV_DRIVER=postgresql
TEST_DB_URL=sqlite:///./vb.db

```


3. configure db_conf.

```
development:
  user: "user2"
  password: "*********"
  db: "VB1"
  host: "localhost"
  port: 5432
  dialect: 'postgresql'
  driver: 'psycopg2'
test:
  user: "user1"
  password: "********"
  db: "VB_test"
  host: "localhost"
  port: 5432
  dialect: 'postgresql'
  driver: 'psycopg2'

```

3. configure the `setup.yaml` file.
before running `main.py` we should assign a `match_id` to the game.

To get that court_json file, you should run `/home/masoud/Desktop/projects/volleyball_analytics/src/gui/court_annotation.py` which you are supposed to annotate the court.

`base_dir` is the base path to save the video outputs.  

```
match_id: 1
court_json: '/home/masoud/Desktop/projects/volleyball_analytics/conf/court.json'
base_dir: "/media/masoud/HDD-8TB/DATA/volleyball/"
```

4. configure `ml_models.yaml`.
This file holds the names of the models and their path to find them.

5. make install.

6, make test.



