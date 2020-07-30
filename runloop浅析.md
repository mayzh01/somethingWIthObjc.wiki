# runloop浅析
### 一、 runloop是什么
所谓runloop就是系统处理事件的机制。一种随时等待被唤起，然后处理事件的机制。  
runloop存在的意义就是处理事件（消息），结合AOP，在处理事件的过程中，状态信息会回调给关注者（observer）。  
```c
do {  
    HandleEvent(); 
    CallBackToObserver();  
} while (isRunning)  
```
### 二、 runloop做了什么  
这样runloop做的事情就分为两个部分：HandleEvent和CallBackToObserver  
* HandleEvent：  
  1. block事件  
  1. GCD Main Thread事件  
  1. timer事件  
  1. source事件（source0和source1事件）。source0为用户发起事件，source1为系统mach事件  
* CallBackToObserver：  
  1. 即将进入runloop  
  1. 即将处理block  
  1. 即将处理source0
  1. 即将处理timer  
  1. 即将休眠
  1. 被唤醒
  1. 退出runloop
### 三、 runloop和线程啥关系  
  runloop和线程是一一对应的关系。确切的说，有线程，不一定会有runloop。
### 四、 runloop中的timer、source、observer
先把结论放上来`thread，runloop run了，在有timer或者source的情况下observer才能收到回调，如果没有timer或者source等事件，runloop会直接退出，thread也会Finished`
* 1. new了线程，没有[[NSRunLoop currentRunLoop] run]。线程可能一生成就Finished了，此时线程状态为isFinished。runLoopObserverLog没有任何输出。
```c
    self.thread = [[NSThread alloc] initWithTarget:self selector:@selector(runRunloop) object:nil];
    [self.thread start];

- (void)runRunloop {
    @autoreleasepool {
        [[NSThread currentThread] setName:@"customThread"];
        CFRunLoopObserverContext runLoopObserverContext = {0, NULL, NULL, NULL, NULL};
        CFRunLoopObserverRef observer = CFRunLoopObserverCreate(NULL,
                                                                kCFRunLoopAllActivities,
                                                                YES,
                                                                0,
                                                                &runLoopObserverLog,
                                                                &runLoopObserverContext
                                                                );
        CFRunLoopAddObserver(CFRunLoopGetCurrent(), observer, kCFRunLoopDefaultMode);
    }
}
```
* 2. new了线程，也[[NSRunLoop currentRunLoop] run]了，但是没有任何timer、source、block加入（不是mainThread，无需考虑main thread GCD事件），这是thread也是一生成就Finished了，因为没有任何事件去处理。runLoopObserverLog没有任何输出。
```c
    self.thread = [[NSThread alloc] initWithTarget:self selector:@selector(runRunloop) object:nil];
    [self.thread start];

- (void)runRunloop {
    @autoreleasepool {
        [[NSThread currentThread] setName:@"customThread"];
        CFRunLoopObserverContext runLoopObserverContext = {0, NULL, NULL, NULL, NULL};
        CFRunLoopObserverRef observer = CFRunLoopObserverCreate(NULL,
                                                                kCFRunLoopAllActivities,
                                                                YES,
                                                                0,
                                                                &runLoopObserverLog,
                                                                &runLoopObserverContext
                                                                );
        CFRunLoopAddObserver(CFRunLoopGetCurrent(), observer, kCFRunLoopDefaultMode);
        [[NSRunLoop currentRunLoop] run];
    }
}
```
* 3. new了线程，并添加了source。
```c
    self.thread = [[NSThread alloc] initWithTarget:self selector:@selector(runRunloop) object:nil];
    [self.thread start];

- (void)runRunloop {
    @autoreleasepool {
        [[NSThread currentThread] setName:@"customThread"];
        CFRunLoopObserverContext runLoopObserverContext = {0, NULL, NULL, NULL, NULL};
        CFRunLoopObserverRef observer = CFRunLoopObserverCreate(NULL,
                                                                kCFRunLoopAllActivities,
                                                                YES,
                                                                0,
                                                                &runLoopObserverLog,
                                                                &runLoopObserverContext
                                                                );
        CFRunLoopAddObserver(CFRunLoopGetCurrent(), observer, kCFRunLoopDefaultMode);
        [[NSRunLoop currentRunLoop] run];
    }
}

[self performSelector:@selector(dosomeThing) onThread:self.thread withObject:nil waitUntilDone:NO];

- (void)dosomeThing {
    NSLog(@"do things");
}
```
这个时候runLoopObserverLog有输出，如下。
```
Run Loop status: Entry
Run Loop status: BeforeTimers
Run Loop status: BeforeSources
do things
Run Loop status: Exit
Run Loop status: Entry
Run Loop status: BeforeTimers
Run Loop status: BeforeSources
Run Loop status: BeforeWaiting
```

* 4. new了线程，并添加了`非repeat`timer。
```c
    self.timer = [NSTimer timerWithTimeInterval:1 repeats:NO block:^(NSTimer * _Nonnull timer) {
        NSLog(@"timer");
    }];
    self.thread = [[NSThread alloc] initWithTarget:self selector:@selector(runRunloop) object:nil];
    [self.thread start];

- (void)runRunloop {
    @autoreleasepool {
        [[NSThread currentThread] setName:@"customThread"];
        CFRunLoopObserverContext runLoopObserverContext = {0, NULL, NULL, NULL, NULL};
        CFRunLoopObserverRef observer = CFRunLoopObserverCreate(NULL,
                                                                kCFRunLoopAllActivities,
                                                                YES,
                                                                0,
                                                                &runLoopObserverLog,
                                                                &runLoopObserverContext
                                                                );
        CFRunLoopAddObserver(CFRunLoopGetCurrent(), observer, kCFRunLoopDefaultMode);
        [[NSRunLoop currentRunLoop] addTimer:self.timer forMode:NSRunLoopCommonModes];
        [[NSRunLoop currentRunLoop] run];
    }
}
```
这个时候runLoopObserverLog有输出，如下。
```
Run Loop status: Entry
Run Loop status: BeforeTimers
Run Loop status: BeforeSources
Run Loop status: BeforeWaiting
Run Loop status: AfterWaiting
timer
Run Loop status: Exit
```
**`runloop运行了一次后就退出了`**

* 5. new了线程，并添加了`repeat`timer。
```c
    self.timer = [NSTimer timerWithTimeInterval:1 repeats:YES block:^(NSTimer * _Nonnull timer) {
        NSLog(@"timer");
    }];
    self.thread = [[NSThread alloc] initWithTarget:self selector:@selector(runRunloop) object:nil];
    [self.thread start];

- (void)runRunloop {
    @autoreleasepool {
        [[NSThread currentThread] setName:@"customThread"];
        CFRunLoopObserverContext runLoopObserverContext = {0, NULL, NULL, NULL, NULL};
        CFRunLoopObserverRef observer = CFRunLoopObserverCreate(NULL,
                                                                kCFRunLoopAllActivities,
                                                                YES,
                                                                0,
                                                                &runLoopObserverLog,
                                                                &runLoopObserverContext
                                                                );
        CFRunLoopAddObserver(CFRunLoopGetCurrent(), observer, kCFRunLoopDefaultMode);
        [[NSRunLoop currentRunLoop] addTimer:self.timer forMode:NSRunLoopCommonModes];
        [[NSRunLoop currentRunLoop] run];
    }
}
```
这个时候runLoopObserverLog输出如下，runloop一直没有退出。
```
Run Loop status: Entry
Run Loop status: BeforeTimers
Run Loop status: BeforeSources
Run Loop status: BeforeWaiting
Run Loop status: AfterWaiting
timer
Run Loop status: BeforeTimers
Run Loop status: BeforeSources
Run Loop status: BeforeWaiting
Run Loop status: AfterWaiting
timer
Run Loop status: BeforeTimers
Run Loop status: BeforeSources
Run Loop status: BeforeWaiting
Run Loop status: AfterWaiting
timer
Run Loop status: BeforeTimers
Run Loop status: BeforeSources
Run Loop status: BeforeWaiting
Run Loop status: AfterWaiting
```
### 五、 runloop的组成（包含啥）
runloop下包含若干种mode，每种mode里含有timer，source，observer。   
`[[NSRunLoop currentRunLoop] addTimer:self.timer forMode:UITrackingRunLoopMode];UI模式下timer才会触发`    
`[[NSRunLoop currentRunLoop] addTimer:self.timer forMode:NSRunLoopCommonModes];default和UI模式下timer都会触发，其他私有非commonModes，timer不会触发。`
### 六、 runloop能干啥
**线程间的通信：**  
```
    self.mainPort = [NSMachPort port];
    self.threadPort = [NSMachPort port];
    self.threadPort.delegate = self;
    self.thread = [[NSThread alloc] initWithTarget:self selector:@selector(runRunloop) object:nil];
    [self.thread start];

    [[NSRunLoop currentRunLoop] addPort:self.mainPort forMode:NSDefaultRunLoopMode];

    NSString *info = @"info";
    NSData *data = [info dataUsingEncoding:NSUTF8StringEncoding];
    [self.threadPort sendBeforeDate:[NSDate date] components:@[data] from:self.mainPort reserved:0];

- (void)runRunloop {
    @autoreleasepool {
        [[NSThread currentThread] setName:@"customThread"];
        CFRunLoopObserverContext runLoopObserverContext = {0, NULL, NULL, NULL, NULL};
        CFRunLoopObserverRef observer = CFRunLoopObserverCreate(NULL,
                                                                kCFRunLoopAllActivities,
                                                                YES,
                                                                0,
                                                                &runLoopObserverLog,
                                                                &runLoopObserverContext
                                                                );
        CFRunLoopAddObserver(CFRunLoopGetCurrent(), observer, kCFRunLoopCommonModes);
        [[NSRunLoop currentRunLoop] addPort:self.threadPort forMode:NSDefaultRunLoopMode];
        [[NSRunLoop currentRunLoop] runUntilDate:[NSDate distantFuture]];
    }
}

- (void)handlePortMessage:(NSPortMessage *)msg {
    id message = (id)msg;
    NSArray *array = [message valueForKeyPath:@"components"];
    NSData *data =  array[0];
    NSString *info = [[NSString alloc]initWithData:data encoding:NSUTF8StringEncoding];
    NSLog(@"%@",info);
}

```    
**线程保活：**  
`[[NSRunLoop currentRunLoop] addPort:[NSPort port] forMode:NSDefaultRunLoopMode];`   
     
**避免加载img带来的tableview卡顿：**  
`[imageView performSelectorOnMainThread:@selector(setImg:) withObject:image waitUntilDone:NO modes:@[NSDefaultRunLoopMode]];`就是说，tableview滑动的时候处于UITrackingRunLoopMode，这时候不会加载img，只有在NSDefaultRunLoopMode模式下才会加载img。    
    
**autoReleasePool的push和pop：**  
在BeforeWaiting时，先pop原有的pool，然后再push一个新的pool；    
在Exit的时候，pop原有pool；

