Failsafe使用心得
==============
###简介
* failesafe是一款开源类库，主要用作服务调用（同步&异步），提供服务降级
* 优点：简单，小巧，不依赖于其他项目
* github:https://github.com/jhalterman/failsafe/tree/failsafe-0.8.3
* 目前版本：0.8.3

###原理
![failsafe状态图](https://github.com/yanwen119/failsafe/blob/master/failsafe-test/failsafe%E7%8A%B6%E6%80%81%E8%BD%AC%E5%8C%96%E5%9B%BE.png)

###用法
1. 初始化CircuitBreaker类，这个类是failesafe的核心类，用于执行调度

        CircuitBreaker circuitBreaker = new CircuitBreaker().withFailureThreshold(5)// 连续失败
                // .withFailureThreshold(1, 2)//失败频率,与失败数不能同时配置
                .withSuccessThreshold(2)// 成功次数
                //.withSuccessThreshold(1, 20)//成功率,与成功数不能同时配置
                .withTimeout(100, TimeUnit.MILLISECONDS).withDelay(1, TimeUnit.SECONDS);    
2. 构建调度方法

        CheckedRunnable runnable = new CheckedRunnable() {
            @Override
            public void run() throws InterruptedException {
                Thread.sleep(200);
                System.out.println("doSth");
            }
        };
3. 执行

        AsyncFailsafe<Object> failsafe = Failsafe.with(circuitBreaker).with(scheduler);
        for (int i = 0; i < 100; i++) {
            try {
                System.out.println("=======" + i + "=======");
                failsafe.run(runnable).get();
            } catch (Exception e) {
                e.printStackTrace();
            }
        }