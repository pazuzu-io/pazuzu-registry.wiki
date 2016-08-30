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
Every table among feature, file and tag corresponds to a class with the same name in the application.
The other three tables store relations between mentioned entities.
So far feature-feature, feature-file and feature-tag are all many-to-many relations.
In [this pull request](https://github.com/zalando/pazuzu-registry/pull/107) an attempt was made to change feature-file relation to one-to-many.