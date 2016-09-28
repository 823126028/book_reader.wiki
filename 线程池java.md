线程池的关键点是：
1、尽量减少线程切换和管理的开支； 
2、最大化利用cpu。 
对于1，要求线程数尽量少，这样可以减少线程切换和管理的开支； 对于2，要求尽量多的线程，以保证CPU资源最大化的利用。

所以对于任务耗时短的情况，要求线程尽量少，如果线程太多，有可能出现线程切换和管理的时间，大于任务执行的时间，那效率就低了； 对于耗时长的任务，要分是cpu任务，还是io等类型的任务。如果是cpu类型的任务，线程数不宜太多；但是如果是io类型的任务，线程多一些更好，可以更充分利用cpu。 所以： 高并发，低耗时的情况：建议少线程，只要满足并发即可；例如并发100，线程池可能设置为10就可以 低并发，高耗时的情况：建议多线程，保证有空闲线程，接受新的任务；例如并发10，线程池可能就要设置为20； 高并发高耗时：1要分析任务类型，2增加排队，3、加大线程数。 抢占式上下文切换(CPU时间片用尽),让步式上下文切换(锁的影响)。

惊群效应 线程池中如果有任务进来使用signalall 会引发，所有的等待线程全部醒来。造成上下文切换过多,使用signal。

ThreadExecutors
coreSize MaxSize 当总size大于Coresize时空闲线程多久能活 time   存放容器。

if(size < coresize)
   addWorker()(如果大于maxsize 是add不进去的)
else if(!put into queue) //如果这里的queue是无限的那么不可能超过core size,这样keep alive time 就没有意义了
   再尝试增加addWorker

if(!addWorker())
  reject();


worker. run_worker()
while(pretask != null || task != getTask()){
    task.run()
}

getTask 就是从queue 里取值 如果取到了返回 ，没取到，如果worker_size > core_size 那么指定时间内没有东西进来就会返回推出线程

newFixedThreadPool(int nThreads) {
        return new ThreadPoolExecutor(nThreads, nThreads,
                                      0L, TimeUnit.MILLISECONDS,
                                      new LinkedBlockingQueue<Runnable>());


CachedThreadPoolExecutor
SynchronousQueue 只在add的时候有take才能进去，也只有take的时候必须有人往里面放。
这个时候时间到了就有的删除了。
return new ThreadPoolExecutor(0, Integer.MAX_VALUE,
                                      60L, TimeUnit.SECONDS,
                                      new SynchronousQueue<Runnable>());
    
newSingleThreadExecutor
 core 1, max 1 LinkedBlockingQueue

SchedualThreadExecutor
Queue 是delay的queue 是一个小根堆，
submit的时候放入的是一个Runner和时间，之后add到queue里
然后初始化core size的线程如果小于每次都加一个










