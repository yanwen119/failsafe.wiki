Hystrix使用心得
====
###简介
* hystrix是一款由netflix提供的调用容错开源库，整个库由rxjava编写，使用gradle管理项目
* 优点：api丰富，举例详尽，甚至提供了一套ui来帮助监控
* 对于只需要使用其熔断降级功能来说，只需要引入hysrix-core即可

###原理
* 类似于failsafe

###用法
1.实现自己的HystrixCommand，其中最重要的是设置熔断配置

    super(Setter.withGroupKey(HystrixCommandGroupKey.Factory.asKey(commandGroup))
                .andCommandKey(HystrixCommandKey.Factory.asKey(commandKey))
                .andThreadPoolKey(HystrixThreadPoolKey.Factory.asKey(threadPoolKey))
                .andThreadPoolPropertiesDefaults(HystrixThreadPoolProperties.defaultSetter())
                .andCommandPropertiesDefaults(HystrixCommandProperties.Setter()
                        .withExecutionIsolationStrategy(ExecutionIsolationStrategy.SEMAPHORE)// 采用信号量的形式做控制
                        .withExecutionIsolationSemaphoreMaxConcurrentRequests(1000)//设置信号量最大并发数
                        .withCircuitBreakerSleepWindowInMilliseconds(30000)//设置熔断时间
                        .withCircuitBreakerErrorThresholdPercentage(50)//设置熔断触发百分比
                        .withMetricsHealthSnapshotIntervalInMilliseconds(501)//采样间隔，影响熔断的准确行
                        .withExecutionTimeoutEnabled(false)//是否使用超时时间限制
                        //.withExecutionTimeoutInMilliseconds(100)//设置单次执行超时时间
                        .withFallbackEnabled(false)//是否使用fallback
                        //.withRequestCacheEnabled(false)//是否使用请求缓存
                        )
                );

2. 使用时区分同步&异步方法
* 同步：command.execute()
* 异步：command..queue()

