### Navigate this page:

1. [Overview](#overview)
1. [Description](#description)

# Overview
![architecture](https://raw.githubusercontent.com/wiki/PointerFLY/TCD-Advanced-SE/images/tech_arch.svg?sanitize=true)
![architecture](images/tech_arch.svg?sanitize=true)

# Description

1. The communication between server and client is though HTTP and Websocket. HTTP for normal request, Websocket for real-time data refresh. Since we may have to show real-time data on the client.

1. Nginx as a seperate web server, for security and scalability considerations.

1. Django app is responsible of requesting Open APIs instead of clients. Because Open API have rate limits, we can not push it to hard. 

1. Results from OpenAPI will be cached, Django has its own refresh strategy.


1. Storage means persistent storage, such as RDBMS, XML, they are used for maintaining data like user account, user preferences, etc.