Starting issue [#32](/zalando/pazuzu-registry/issues/32)

Overview
========
1. We want to add external files to Docker images with ADD or COPY instructions.
2. Feature definitions are stored on server
3. Docker images are build on client's machine with pazuzu CLI.
4. To make builds reproducible, source files should be stored on server also (or at least be accessible via same interface).

Implementation
==============

Note that COPY command allows using a URL as source therefore if user is willing to maintain own file repository this could be a solution. However this complicates maintenance of Pazuzu builds (backups, ensuring necessary files are available and are the right ones) and makes it hard to have UI hints/autocompletion when adding files. Also COPY command does not work well with docker caching - docker does not check whether file added with COPY is outdated.

Since images are built on client machine source files should be made available locally to Pazuzu CLI before build. Possible soulution could be to mount registry's file storage locally but this might be not feasible due to lacking user rights or unavailable software.

[Suggested implementation](https://github.com/PetrGlad/pazuzu-registry/tree/32-attachments) stores files on registry's server while CLI is supposed to fetch all files linked to a feature to local FS before build. 

The file linking works by parsing Dockerfile fragment and extracting any source files that might be needed for build. When feture is updated list of linked files become available in REST API so CLI can obtain them.

_Suggested change_: Currently files are stored on file system (storage directory can be mounted to AWS S3, for example), however I think that just storing them as BLOBS in PostgreSQL is sufficient (no very large files, files number will unlikely be more than thousands), simplifies deployment (no need for separate backups, Docker volumes for pazuzu-registry container) and improves data integrity (files change in transaction, single backup).

Missing parts
-------------

These changes are required to complementary projects CLI and UI:
* [Pazuzu CLi](/zalando/pazuzu-registry): fetch required files to local fs before build (and, optionally, update source paths in Docker config if files are not in current directory).
* [Pazuzu web UI](/zalando/pazuzu-ui)
    * File upload UI
    * Filename autocompletion or other help with finding existing files and ensuging the name is correct.
    * Highlighting of properly linked files in feature snippets (and maybe in test commands). As an initial simpler solution we might show list of linked files separately next to Dockerfile fragment.
    * Help ensuring file names are correct (highlight errors in Dockerfile or showing meaningful error description).
* Server side: To support file editing we need registry's support to parse Docker file for files and return "file present/file missing" annotations. Such call can be made as-you-type to change highlighting and maybe provide controls to add actually missing files.