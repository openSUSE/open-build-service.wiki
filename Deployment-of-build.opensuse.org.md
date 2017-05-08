    # rcapache2 stop
    # zypper up obs-api obs-common obs-factory-engine ruby2.4-rubygem-rantly
    # run_in_api rails.ruby2.4 db:migrate
    # cd /srv/www/obs/api/
    # mv db/migrate/20170103132257_change_project_package_name_to_string.rb .
    # run_in_api rails.ruby2.4 db:migrate
    # rcapache2 start
    # run_in_api rake hoptoad:deploy TO=production USER=eduardo