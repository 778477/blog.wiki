## 问题！

这个死锁是会发生在 `dispatch_sync` 这个GCD接口调用上。

> Summary

> Submits a block object for execution on a dispatch queue and waits until that block completes.
Declaration
```
void dispatch_sync(dispatch_queue_t queue, dispatch_block_t block);
```
> Discussion

> Submits a block to a dispatch queue for synchronous execution. Unlike dispatch_async, this function does not return until the block has finished. Calling this function and targeting the current queue results in deadlock.
Unlike with dispatch_async, no retain is performed on the target queue. Because calls to this function are synchronous, it "borrows" the reference of the caller. Moreover, no Block_copy is performed on the block.
As an optimization, this function invokes the block on the current thread when possible.

正如 接口文档中所说的那样： **Calling this function and targeting the current queue results in deadlock** 在当前线程队列中使用本接口是会导致死锁的。

这个死锁情况仅限在 `DISPATCH_QUEUE_SERIAL` attr的线程队列中。串行队列同步调用会死锁等待。


## 如何解决？

使用串行队列可以避免加锁操作，像一些著名的三方库`GCDAsyncSocket`,`FMDB`都有这种使用场景：

`GCDAsyncSocket`

```
if (sq)
{
    NSAssert(sq != dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_LOW, 0),
                @"The given socketQueue parameter must not be a concurrent queue.");
    NSAssert(sq != dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_HIGH, 0),
                @"The given socketQueue parameter must not be a concurrent queue.");
    NSAssert(sq != dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0),
                @"The given socketQueue parameter must not be a concurrent queue.");
    
    socketQueue = sq;
    #if !OS_OBJECT_USE_OBJC
    dispatch_retain(sq);
    #endif
} else {
    socketQueue = dispatch_queue_create([GCDAsyncSocketQueueName UTF8String], NULL);
}
```

内部控制 `socketQueue`是一个串行队列。这个他使用`void *`一块静态地址绑定在线程队列上，用来识别是否是当前队列

```
IsOnSocketQueueOrTargetQueueKey = &IsOnSocketQueueOrTargetQueueKey;		
void *nonNullUnusedPointer = (__bridge void *)self;
dispatch_queue_set_specific(socketQueue, IsOnSocketQueueOrTargetQueueKey, nonNullUnusedPointer, NULL);
```

再看一下他的`sync`逻辑是如何控制：
```
if (dispatch_get_specific(IsOnSocketQueueOrTargetQueueKey)) {
    [self closeWithError:nil];
} else {
    dispatch_sync(socketQueue, ^{
        [self closeWithError:nil];
    });
}
```

用意就很明确了，在`sync`可能会导致死锁的情况下，先判断一下是否已经处于当前队列中。


还有一个不推荐的做法来自`GPUImage`：

```
#if !OS_OBJECT_USE_OBJC
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wdeprecated-declarations"
    if (dispatch_get_current_queue() == videoProcessingQueue)
#pragma clang diagnostic pop
#else
	if (dispatch_get_specific([GPUImageContext contextKey]))
#endif
	{
		block();
	}else {
		dispatch_sync(videoProcessingQueue, block);
	}
```

这里他还使用`dispatch_get_current_queue()`API, 但苹果的文档中已经标注为废弃API了。
>  This function is deprecated and will be removed in a future release.
 不会在未来的版本中保证该API是否还会存在。