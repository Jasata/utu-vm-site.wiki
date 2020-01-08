*This page will discuss backend tasks required by this site.*

# SHA1 Checksum Calculation

Cron job, every 5 minutes. Written and works, to be described.

# Stale Upload Cleaner

To be designed and created.

# Statistics

Assigned to Ari and Timo, under work.

# How to assign Cron jobs to www-data

System does not allow assuming `www-data` session like normal users (perhaps related to non-existent shell, don't know, don't care). At any rate, you can edit crontab for `www-data`: `sudo su -c "crontab -e" www-data -s /bin/bash`.

# Logging and Monitoring Practises

Using syslog... what about email alerts? Not yet thought...