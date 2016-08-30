# Tables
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
    feature_id integer
    dependency_feature_id integer

feature_files
    id integer
    feature_id integer optional
    files_id integer optional

feature_tags
    id integer
    feature_id integer optional
    tags_id integer optional

file
    id integer
    name varchar
    content_path varchar

tag
    id integer
    tag_name varchar
```