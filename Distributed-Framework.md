# **Running the MLaaS Distributed Framework**
The MLaaS Distributed Framework is an automated framework for scheduling tasks on a cluster of worker nodes. Certain tasks associated with MLaaS framework require async operations and hence cannot be implemented in a "blocking" manner. 

> The MLaaS Distributed Framework has the following dependencies which **_need to be satisfied before using the following commands_**.

> 1. Docker
> 2. virtualbox (to run a docker machine)


    cd server/distributedframework
    docker-compose up --build

***
## SOLVED ISSUES:
1. docker-compose runs successfully, but services exit throwing Error Message: `standard_init_linux.go:178: exec user process caused "no such file or directory"`
    * __SOLUTION__ `dos2unix run_*`