### Tables
There are the following tables in DB:

```
feature
    id integer
    feature_name varchar
    docker_data varchar
    test_instruction varchar optional
    description varchar optional
    approved boolean

file
    id integer
    name varchar
    content_path varchar

tag
    id integer
    tag_name varchar

feature_dependency
    feature_id integer REFERENCES feature (id)
    dependency_feature_id integer REFERENCES feature (id)

feature_files
    id integer
    feature_id integer optional REFERENCES feature (id)
    files_id integer optional REFERENCES file (id)

feature_tags
    id integer
    feature_id integer optional REFERENCES feature (id)
    tags_id integer optional REFERENCES tag (id)
```
### Explanation
Every table among _feature_, _file_ and _tag_ corresponds to a class with the same name in the application.
The other three tables store relations between mentioned entities.
So far _feature-feature_, _feature-file_ and _feature-tag_ are all **many-to-many** relations.
In [this pull request](https://github.com/zalando/pazuzu-registry/pull/107) an attempt was made to change _feature-file_ relation to **one-to-many**.
### How to access
If you want to access the DB locally to get more insights into it, you can fire up both DB and app locally with _docker-compose up -d_ command. It will start up two containers, one with Postgres DB, and one with the application. Then you can connect to DB directly via _psql_ like this: _psql -h localhost -p 32769 -U postgres_