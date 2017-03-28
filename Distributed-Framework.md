# **Introduction**
The MLaaS Distributed Framework is an automated framework for scheduling tasks on a cluster of worker nodes. Certain tasks associated with MLaaS framework require async operations and hence cannot be implemented in a "blocking" manner and hence this needs to handled using a distributed framework.

# **Deploying/Running the MLaaS Distributed Framework**

> The MLaaS Distributed Framework has the following dependencies which **_need to be satisfied before using the following commands_**.

> 1. Docker
> 2. virtualbox (to run a docker machine locally for testing)
> 3. Cloud Provider keys (Currently AWS EC2 is supported)

The first step to building the distributed framework is to prepare the necessary configuration files for the services that will be compiled by the framework specifications.
 
* ## **Cloud Provider config**

    First create a file called "env" under server/distributedframework with the following content:

        export AWS_ACCESS_KEY_ID="<<YOUR_ACCESS_KEY_ID>>"
        export AWS_SECRET_ACCESS_KEY="<<YOUR_AWS_SECRET_ACCESS_KEY>>"
        export AWS_VPC_ID="<<YOUR_AWS_VPC_ID>>"

<<<<<<< HEAD
##**redis config**
=======
* ## **Gunicorn config**

    Next create the config file ("gunicorn_config.py") for gunicorn under server/distributedframework. The content of this config file needs to follow the specifications laid down by gunicorn. Refer to their website for documentation about that. The important thing to specify in this config file is to express the binding for gunicorn to '0.0.0.0:5000'. Make sure to include the following line in your config file.

        bind = os.getenv('GUNICORN_BIND', '0.0.0.0:5000')

* ## **Redis config**
>>>>>>> fb684cc35a2704b27da26dad565b649347d59f68

    The third step is to define the redis config file. Again, feel free to specify any custom settings and configuration as per your requirements. The important configuration to be specified is the binding of the process to all interfaces. Make sure to include the following line in your config file.

        bind 0.0.0.0

After preparation of the config files required for the platform, the next step is to build the multi-container docker application. Before doing that, it is important to provision for docker-machine instances to run the services. Currently, the distributed platform supports Amazon AWS only and consequently the following instructions are AWS specific **ONLY**.

    <<INSERT AWS INSTRUCTIONS HERE...>>
    cd server/distributedframework
    docker-compose up --build

***
## SOLVED ISSUES:
1. docker-compose runs successfully, but services exit throwing Error Message: `standard_init_linux.go:178: exec user process caused "no such file or directory"`
    * __SOLUTION__ `dos2unix run_*`