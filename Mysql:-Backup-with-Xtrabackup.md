## full backup
    sudo time innobackupex --user=root --password=root /home/norxiva/db_snapshot/backup/

## incremental backup
    sudo time innobackupex --user=root --password=root --incremental-basedir=/home/norxiva/db_snapshot/backup/2018-02-04_05-31-03 --incremental /home/norxiva/db_snapshot/backup/