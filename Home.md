An open-source project for a supervisory control and data acquisition system is a Kubernetes-based, multi-platform solution that simulates a SCADA environment.

![GitHub release (latest by date including pre-releases)]() ![GitHub Release Date]()![GitHub]()  
![Docker]()![Docker Image Size (tag)]()  

# Quick start
Works on:

## Booting the application
- **IMPORTANT**  
    If you decide to use docker in production, you need to configure volumes to permanently store data: https://docs.docker.com/storage/volumes/

The easiest way to start with V-ICS is to launch the Kubernetes environment. It would be best to install a Kubernetes engine and helm on your machine. Then you can download this repository, unzip and in the directory where you save that file, you can type:

```shell
make all
```

That command will start the "database" and "scadalts" docker containers, and then you can access the application at the following address from your browser: `localhost:8080/Scada-LTS`. Default user: admin/admin.

- **IMPORTANT NOTE!**  
    Sometimes, the "scadalts" docker container is loaded faster than the "database," so you can see that the application is not available. To fix that problem, you can start them manually in the following order:
    
    ```
    docker-compose up database
    docker-compose up scadalts
    ```
    

That script downloads the latest stable version of V-ICS from our official [Docker Hub repository](). Our [Docker tutorial]() provides more details on configuring the application.


### Local deployment


### Navigation within application


#### 📚 Example scenario

**Are you new to the V-ICS?** 

# Social channels

![Youtube]()


# Development
![GitHub]()![Java]()![Spring]()![MySQL]()

Are you new to our project? Do you want to start adding some awesome stuff? First, you have to install all required libraries and dependencies. To make it easier, we prepared a [step-by-step tutorial](https://github.com/bondlegend4/V-ICS/wiki#booting-the-application). Then, if your application has been built successfully, you can start developing new features. For people who do not know what to do at the beginning, we prepared instructions for VSCodium [to be written].

## Preparing the environment


## Code Documentation

## Quick tips
- [Helm - relationship between charts and packages](https://helm.sh/docs/intro/using_helm/#creating-your-own-charts)

# Rules

One rule to rule them all!  
To keep our project clean, we introduced some rules that should be obeyed. They are described in the following sections:

- [Contribution rules]()
- [Merge conflicts]()
- [Unit test rules]()

# Authors
