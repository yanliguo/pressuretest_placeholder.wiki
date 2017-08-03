Welcome to the pressuretest_placeholder wiki!
features:
online configs:
1. Http         |   RPC
   endpoint

======> set as IEndPoint

2. Requests
format: request log / csv + schema def / hive + schema def / json
location: uploaded local / host:path / hive
lines: limited counts

====> wrap as HttpRequest & RPCRequest

3. Metrics:
3.1 Using defined QPS & time: QPS + time / best QPS find: usage=99% 
3.2 Time: 1h, 2hs
3.3 Timeout: 1000ms

4. IOutput: portal / console / Sync
time-stamp \t QPS \t count \t failures \t mean \t TOP90 \t TOP99

structure

                        IConfig: above
           master:      Workers: [[host, max_QPS, current_work],  ... , []]
                            CreateWorker|DockerCreator: returns a worker instance | Destory
                        Metrics + OutputAgents 
                                 |   using "AKA" 
                                 |   scheduled sync: metrics
WorkerAgent:           Agent: Config
                    /|    |    |      \  do-return time-cost/status
                   / |    |    |       \
               aka, aka, aka, aka, ..., aka -> send request & append logger




