To run OBS Development environment you have two ways:

- Run on Windows 10 using docker and docker-compose for Windows
- Run on WSL using WSL2, openSUSE-Leap-15.2 and docker

Requirements for both solutions:

- Running Windows 10 and have Docker installed

To run native on Windows 10:

- You will need `docker-compose`for Windows using https://docs.docker.com/compose/install/
- Follow the document: https://github.com/openSUSE/open-build-service/blob/master/CONTRIBUTING.md, git checkout, submodule init and update
- If you don't have ruby installed in your windows machine, then you will have to run the commands from `rake docker:build`manually
- After that `docker compose up`should work

To run on WSL2:

- Enable WSL2 
- Install openSUSE-Leap-15.2 from the Microsoft Store
- go to your Terminal (Best using the https://github.com/microsoft/terminal) and run `wsl -d openSUSE-Leap-15.2`, you should get a shell on your Linux. After that you should run `zypper in -t pattern devel_basis` and `zypper in docker docker-compose git which` and after that you can follow https://github.com/openSUSE/open-build-service/blob/master/CONTRIBUTING.md

To be able to use docker and docker-compose inside your WSL you need to allow it on the Docker for Windows. To do that, you should start the docker manager for Windows, go to Settings and enable the "Expose daemon on tcp://localhost:2375" and under Resources, enable the WSL integration, and after that, enable the integration with the openSUSE-Leap-15.2 distro. From that point on you are able to run `docker` and `docker-compose` inside your WSL environment

