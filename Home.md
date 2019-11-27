Welcome to the SpringBootIntegrationWithRedis wiki!

Simple Rest API, implemented two endpoints
1. /employee/{emppid}
    Get Method : to get employee by id and caching data at service layer

2. /refresh
    Get Method : clear Redis Cache by calling method flushAll

Also Added Cron expression to schedule refresh redis cache everyday.


To Test Application , need to install Redis server and it should be up and running

1. Start Redis Server
      - Go to Redis>redis-server.exe

2. Start Redis CLI
      - Go to Redis>redis-cli.exe
