1. Put apache into maintenance mode in `/etc/sysconfig/apache2`
```
APACHE_SERVER_FLAGS="STATUS MAINTENANCE"
```
2. Restart apache
```
rcapache2 restart
```
3. Update the packages
```
zypper up obs-api obs-common obs-factory-engine
```
4. Migrate the database
```
run_in_api rails.ruby2.4 db:migrate
```
5. Put apache out of maintenance mode in `/etc/sysconfig/apache2`
```
APACHE_SERVER_FLAGS="STATUS"
```
6. Restart apache
```
rcapache2 restart
```
7. Tell errbit that we have deployed
```
run_in_api rake hoptoad:deploy TO=production USER=$YOU
```