There are the following tables in the DB:

```
feature
    id integer
    feature_name varchar
    docker_data varchar
    test_instruction varchar optional
    description varchar optional
    approved boolean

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

file
    id integer
    name varchar
    content_path varchar

tag
    id integer
    tag_name varchar
```
