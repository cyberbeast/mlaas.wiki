# **Introduction**
The MLaaS Distributed Framework is an automated framework for scheduling tasks on a cluster of worker nodes. Certain tasks associated with MLaaS framework require async operations and hence cannot be implemented in a "blocking" manner and hence this needs to handled using a distributed framework.

# **Deploying/Running the MLaaS Distributed Framework**

> The MLaaS Distributed Framework has the following dependencies which **_need to be satisfied before using the following commands_**.

> 1. Docker
> 2. virtualbox (to run a docker machine locally for testing)
> 3. Cloud Provider keys (Currently AWS EC2 is supported)

## **env file**

First create a file called "env" under server/distributedframework with the following content:

    export AWS_ACCESS_KEY_ID="<<YOUR_ACCESS_KEY_ID>>"
    export AWS_SECRET_ACCESS_KEY="<<YOUR_AWS_SECRET_ACCESS_KEY>>"
    export AWS_VPC_ID="<<YOUR_AWS_VPC_ID>>"

## **gunicorn_config**

Next create the config file ("gunicorn_config.py") for gunicorn under server/distributedframework. The content of this config file needs to follow the specifications laid down by gunicorn. Refer to their website for documentation about that. The important thing to specify in this config file is to express the binding for gunicorn to '0.0.0.0:5000'. Make sure to include the following line in your config file.

    bind = os.getenv('GUNICORN_BIND', '0.0.0.0:5000')

## **redis config**

The third step is to define the redis config file. Again, feel free to specify any custom settings and configuration as per your requirements. The important configuration to be specified is the binding of the process to all interfaces. Make sure to include the following line in your config file.

    bind 0.0.0.0

    cd server/distributedframework
    docker-compose up --build

***
## SOLVED ISSUES:
1. docker-compose runs successfully, but services exit throwing Error Message: `standard_init_linux.go:178: exec user process caused "no such file or directory"`
    * __SOLUTION__ `dos2unix run_*`