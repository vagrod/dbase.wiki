Database must be [initialized to work with dbase](https://github.com/vagrod/dbase/wiki/Initialising-database-to-work-with-dbase) first.

## Running a set of patches

If you want to execure patches located in a particular folder, run:

`dbase -run database_name config_name path_to_patches [/silent]`

`/silent` is optional. If set, `dbase` won't be asking for user input after the process is over.

`dbase -run test_database testConfig /home/user/dbase/patches/`
`dbase -run test_database testConfig /home/user/dbase/patches/ \silent`

## Running a single patch file

Just pass a full path to a patch file

`dbase -run test_database testConfig /home/user/dbase/patches/01.26.sql`
`dbase -run test_database testConfig /home/user/dbase/patches/01.26.yaml \silent`

If all patches are already applied, and there is nothing for `dbase` to do, it will return success.