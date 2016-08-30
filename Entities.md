Main entities of the domain this service works with are: **feature**, **file**, **tag**.

**Feature** can be described as a docker image with all dependencies and all needed files included. Feature contains docker_data which is basically a Dockerfile describing what this feature consists of. Feature needs to be approved by an admin before getting available to everybody.

**File** is currently represented as a reference to a physical file by some kind of link. One feature can use many files, e.g. configuration files, data files, etc. There is an idea to store files' binaries directly in DB. You can read more about files on [this page](https://github.com/zalando/pazuzu-registry/wiki/File-attachments).

**Tag** is a docker tag of an image in the docker repository. Every new version of the feature requires a new tag. Tags are stored in the DB as well.