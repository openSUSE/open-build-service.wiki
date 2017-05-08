    rcapache2 stop
    zypper up obs-api obs-common obs-factory-engine
    run_in_api rails.ruby2.4 db:migrate
    rcapache2 start
    run_in_api rake hoptoad:deploy TO=production USER=$YOU