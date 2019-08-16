Specific instructions for upgrading different containers.

# PostgreSQL

There are two containers running PostgreSQL, one on server2 and one on server3. Start out by configuring some environment variables for your working environment

| command | argument - server2 | argument - server3 |
|---------|--------------------|--------------------|
|`export PSQL_VOL=` | `/srv/postgresql` | `/srv/storage/postgresql` |
|`export PSQL_NAME=` | `pgsql` | `postgresql` |
|`export LOG_DIR=` | `/srv/var/log` | `/srv/log` |

For both, set `export VERSION=` whatever version you're upgrading to, e.g. `10`.

To upgrade postgresql database, follow the desired version's [upgrade instructions](https://www.postgresql.org/docs/10/upgrading.html). 
For existing installation,
1. Exec into the existing container with `docker exec -ti $PSQL_NAME /bin/bash --login`

   1. export the correct database name:

      | command | argument - server2 | argument - server3 |
      |---------|--------------------|--------------------|
      |`export PSQL_USERNAME=` | `postgres` | `owncloud` |
      
   2. Run `sudo -u $PSQL_USERNAME pg_dumpall >
   "var/lib/postgresql/pgsql_backup_$(date)"` to create a backup of the entire
   database within the volume accessible from outside the container. You can
   check the name of the created file by listing files sorted by date with `ls
   -lhat`, either from `/var/lib/postgresql` inside the container or
   `$PSQL_VOL` on the host. The most recent file will be at the top of the
   list. (Note: the filename doesn't actually have to follow any particular
   format, I've just suggested a command that will generate unique names.)
2. Test out the postgresql container for the new version, by running it with the
   following:
       `docker run -d --restart=always --name="$PSQL_NAME-new" --hostname="$PSQL_NAME-new" -v
       "$LOG_DIR/$PSQL_NAME-new":"/var/log/postgresql" -v
       "$PSQL_VOL":"/var/lib/postgresql" clonm/postgresql:$VERSION`
   This will start a new container running the new version. WARNING: the line
   above has it use the same storage directory as the existing $PSQL container.
   This is fine as long as the containers are running different versions, but
   will create a race condition if you try to run two containers with the same
   version of postgresql. If the database keeps crashing with `lock file
   "postmaster.pid" contains wrong PID` and `The postmaster has commanded this
   server process to roll back the current transaction and exit`, that is
   probably why.
3. In the `"$PSQL_NAME-new"` container, **set $PSQL_USERNAME as above** and
   import the backup file you exported:
    `sudo -u $PSQL_USERNAME psql -d postgres -f
    "/var/lib/postgresql/pgsql_backup_TIMESTAMP_HERE"`. See step 1 for how to get
    the file name.
4. Stop the `$PSQL_NAME-new` container with `docker stop "$PSQL_NAME-new"`.
5. Update the tag in pillars/serverX/docker/postgresql.sls to $VERSION
6. comment out everything but `postgresql` in pillars/serverX/docker/init.sls,
   and then follow the steps [here](https://github.com/cloyne/servers/blob/master/README.md) for syncing server2.

## OwnCloud only

7. update `/srv/storage/owncloud/www/config.php` database version