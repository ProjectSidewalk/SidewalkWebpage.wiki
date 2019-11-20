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
    sed -i "s/\r//g" db/init.sh
    sed -i "s/\r//g" db/import-dump.sh
    ```
    If you are on Mac then you will want to run this instead:
    ```
    ex -bsc '%!awk "{sub(/\r/,\"\")}1"' -cx db/init.sh
    ex -bsc '%!awk "{sub(/\r/,\"\")}1"' -cx db/import-dump.sh
    ```
    You will then want to run `docker exec -it projectsidewalk-db sh -c "/opt/init.sh"` manually before running your `make import-dump` command again.

     For Windows:
     If you continue to get this error, run the following lines outside the Docker shell:
     ```
     (Get-Content -Raw "db\import-dump.sh").Endswith("`r`n")
     (Get-Content -Raw "db\init.sh").Endswith("`r`n")
     ```
     Which should both return `False`. 
     If they return `False` and you still receive the error, run the following lines:
     ```
     docker ps -a
     docker stop CONTAINER_ID
     docker rm CONTAINER_ID
     docker images
     docker rmi IMAGE_ID (Make sure to do the ID of projectsidewalk/web)
     docker rmi IMAGE_ID (Make sure to do the ID of projectsidewalk/db)
     ```
     And then run the `make dev` command again.

     If they return 'True' and you still receive the error, then the previous `sed` commands did not convert your line endings from Windows style to Unix style, so you should run:
     ```
     (Get-Content -Raw "db\import-dump.sh").Replace("`r`n","`n") | Set-Content "db\import-dump.sh" -Force -NoNewLine
     (Get-Content -Raw "db\init.sh").Replace("`r`n","`n") | Set-Content "db\init.sh" -Force -NoNewLine
     ```
     Which should fix the line endings in the case that the `sed` commands did not. Now run:
     ```
     (Get-Content -Raw "db\import-dump.sh").Endswith("`r`n")
     (Get-Content -Raw "db\init.sh").Endswith("`r`n")
     ```
     And make sure these are both False and continue as described above.

1. If it seems like commands that you run using `make` are just not working, first try reinstalling `make`. If the issue persists, one workaround has been to look at the `Makefile` and manually run each command that `make` is an alias for whenever you need to run something. For example, if you wanted to run `make ssh target=web`, you would instead run `docker exec -it projectsidewalk-web /bin/bash` (you can see where the comes from by looking at the `Makefile`).

1. If you are having trouble connecting to the database, one potential issue might be that your docker container for the database might not have the configs set correctly for listening addresses. `ssh` into the db container and edit the `/var/lib/postgresql/data/postgresql.conf` file, setting `listen_addresses = '*'`.