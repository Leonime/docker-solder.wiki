# Setup

1. Create configuration file for PostgreSQL

    Create the folder and file:
    ```shell script
    $ mkdir -p ".configs/postgres/"
    $ touch .configs/postgres/.env
    ``` 

2. Setup the env file according to this

    | Variable name       | Description                        |
    | ------------------- | ---------------------------------- |
    | `POSTGRES_USER`     | The user to access the database    |
    | `POSTGRES_PASSWORD` | The password for the database user |
    | `POSTGRES_DB`       | The database to use                |

3. Create configuration file for solder

    Create the folder and file:
    ```shell script
    $ mkdir -p ".configs/solder/"
    $ touch .configs/solder/.env
    ``` 

4. Setup the env file according to this
    | Variable name       | Description                                             |
    | ------------------- | ------------------------------------------------------- |
    | `SOLDER_HOST`       | The hostname that solder app should have                |
    | `REPO_PASSWORD`     | The password used when uploading to the file repository |
    | `POSTGRES_USER`     | The user to access the database                         |
    | `POSTGRES_PASSWORD` | The password for the database user                      |
    | `POSTGRES_DB`       | The database to use                                     |
    | `POSTGRES_HOST`     | The database listening address                          |
    | `POSTGRES_PORT`     | The database listening port                             |

3. Create configuration file for gfs

    Create the folder and file:
    ```shell script
    $ mkdir -p ".configs/gfs/"
    $ touch .configs/gfs/.env
    ``` 

4. Setup the env file according to this
    | Variable name | Description                                             |
    | ------------- | ------------------------------------------------------- |
    | `REPO_HOST`   | The hostname the file repo should have                  |
    | `REPO_USER`   | The username used when uploading to the file repository |

5. Create the folder structure.

    ```shell script
    $ mkdir -p ".data/solder/repo"
    $ mkdir -p ".data/solder/public"
    $ mkdir -p ".data/solder/storage"
    $ mkdir -p ".data/postgres/data"
    ```

6. Now you can run it.
   
    ```shell script
    $ sudo -E docker-compose up -d
    ```

**Bear in mind that this steps are the bare minimum to run the solder server, but should not be used in production, you need to use https for proction.**