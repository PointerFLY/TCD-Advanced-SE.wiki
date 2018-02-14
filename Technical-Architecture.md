### Navigate this page:

1. [Overview](#overview)
1. [Description](#description)
1. [Non-functional requirements](#non-functional-requirements)

# Overview
![architecture](https://raw.githubusercontent.com/wiki/PointerFLY/TCD-Advanced-SE/images/tech_arch.svg?sanitize=true)

# Description

## Open API

1. [Dublin Bike](https://data.smartdublin.ie/dataset/dublinbikes)

1. [Real-time Dublin Bus](https://data.gov.ie/dataset/real-time-passenger-information-rtpi-for-dublin-bus-bus-eireann-luas-and-irish-rail/resource/f56216c5-8366-4637-9fc7-8fcc11498294)

1. [Energy Efficiency in Transport](https://en.wikipedia.org/wiki/Energy_efficiency_in_transport)

## Storage and Cache

1. MySQL is used for persistent storage. 

1. Redis as a memory database for caching. Results from OpenAPI will be cached.

1. Simple static formated file (eg. XML) or plain files might be used.

## Data flow

1. The communication between server and client is though HTTPS and Websocket. HTTP for normal request, Websocket for real-time data refresh.

1. When data request arrives, Django should return from cache. Django has it's own OpenAPI cache refresh strategy.


# Non-functional requirements

## Security

1. HTTPS as a secret protocol, every single communication is encrypted. 

1. Nginx as an independent reverse proxy, if multiple machine is used, harm to Nginx server will not affect other severs.

1. A lot of common website security works like HTTPS, password digestion are covered by Django.

1. Privilege level of accounts. There is a admin account that is managing all common account.

## Concurrency

1. City manager should be just a few, so a very simple server application with concurrent process would be enough.

1. Cluster server solution could be used when meets high concurrency needs.

## Failure tolerance

1. Log system.   
A log system is used thoroughly, make it possible for retrieve exception or error message when bad things happen.
1. Failure handler.   
When Django catch an exception or other detectable failure is detected, a mail will be sent to engineer. When Django failed, it will be restarted and a mail will be sent. 
1. Database backup.  
Database is automatically synchronized to backup database, when failure detected, backup database will be working.
1. API failure solution.   
a middle layer is set up between open API and Django. When open API fails, fake data generater will take the responsibility.