Here are some common problems we've encountered with potential solutions.

1. If you see an error like:
    ```
    Execution exception[[NoSuchElementException: None.get]]
    ```

    This is because the data from the database is missing and you'd need to import the sql dump. The schema import that's a part of init script only sets the schema and does not import the data.

1. If you see an error like:
    ```
    sh: 1: grunt: not found
    ```

    This is a known problem ([#1517](https://github.com/ProjectSidewalk/SidewalkWebpage/issues/1517)). You can fix it by running `npm install grunt` from inside the Docker shell.

1. If you see an error like:
    ```
    sh: 1: /opt/import-dump.sh: not found
    ```

    This is a known problem ([#1527](https://github.com/ProjectSidewalk/SidewalkWebpage/issues/1527)). The issue is your files somehow have Windows style line endings, which breaks the shell scripts. If you are on Linux or Windows, you can fix it by running the following lines from outside the Docker shell:
    ```
    sed -i 's/\r//g' db/init.sh
    sed -i 's/\r//g' db/import-dump.sh
    ```
    If you are on Mac then you will want to run this instead:
    ```
    ex -bsc '%!awk "{sub(/\r/,\"\")}1"' -cx db/init.sh
    ex -bsc '%!awk "{sub(/\r/,\"\")}1"' -cx db/import-dump.sh
    ```
    You will then want to run `docker exec -it projectsidewalk-db sh -c "/opt/init.sh"` manually before running your `make import-dump` command again.