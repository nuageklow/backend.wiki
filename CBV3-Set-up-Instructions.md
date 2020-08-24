# [CodeBuddies V3 Backend Set-up Instructions]

This wiki page includes instructions on how to set up CBV3 on your local computer. For background details please visit [README.md]

## TOC
* [Getting Started](#getting-started)  
* [Steps to set up CBV3](#steps-to-set-up-cbv3)

## Getting Started  

We recommend you run CodeBuddies locally using Docker. We assume you have Docker installed, but if not head on over to the [Docker](https://www.docker.com/get-started).  

These instructions have been used on the following operating systems:
* Linux  
* Mac OS  
* Windows  
  * Windows 10 Pro can Docker using [Docker desktop](https://www.docker.com/products/docker-desktop)  
  * Windows 10 Home can Docker only on [Windows Subsystem Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/install-win10) with Docker Desktop installed  

## Steps to set up CBV3  

1. Fork this repository. This create a copy of the repository for you to work on. For more help see the Github guide [Fork a repo](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) for help if needed.

2. Clone your fork  
```plain
git clone https://github.com/codebuddies/backend cb-backend
```

3. Navigate into the project directory.  
```plain
cb cb-backend  
```

4. Start the local dsevelopment environment.  
```plain
docker-compose up -d
```

**Notes:** `-d` starts Docker in detached mode. See [logs](#debugging-with-docker-logs)

To stop the CBV3 application and remove all containers, run the following:  
```plain
docker-compose down
``
