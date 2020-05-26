一、实施方案
===
1. 数据库
1. Redis
1. Zookeeper

二、满足要求
===
1. 互斥性：任意时刻只能有一个客户端拥有锁，不能被多个客户端同时获取
1. 安全性：锁只能被持有该锁的客户端删除，不能被其他客户端删除
1. 不发生死锁：获取锁的客户端异常宕机，没有主动释放锁时，也能保证其他客户端获取该锁
1. 高可用：当部分服务器节点宕机，客户端仍能获取锁或者释放锁
1. 加锁解锁一致：加锁和解锁必须是同一个客户端，客户端不能解锁其他客户端的锁

三、Redis实现
===
添加依赖：
---
```
    <dependency>
	<groupId>redis.clients</groupId>
	<artifactId>jedis</artifactId>
	<version>3.3.0</version>
    </dependency>
```

方案一：
---
```
public class RedisTool {
    private static final String LOCK_SUCCESS = "OK";
    /**
     * 尝试获取分布式锁
     * @param jedis Redis客户端
     * @param lockKey 锁
     * @param requestId 请求标识
     * @param expireTime 超期时间
     * @return 是否获取成功
     */
    public static boolean tryLock(Jedis jedis, String lockKey, String requestId, int expireTime) {
        SetParams setParams = new SetParams();
        setParams.nx();
        setParams.px(expireTime);
        String result = jedis.set(lockKey, requestId, setParams);
        if (LOCK_SUCCESS.equals(result)) {
            return true;
        }
        return false;
    }
}
```
执行结果：
---
1. 当前没有锁，那么就进行加锁操作，并对锁设置有效期，同时value标识加锁客户端的依据
1. 已有锁存在，不做任何操作

方案二：
---
```
public class RedisTool {
    private static final Long RELEASE_SUCCESS = 1L;
    /**
     * 释放分布式锁
     * @param jedis Redis客户端
     * @param lockKey 锁
     * @param requestId 请求标识
     * @return 是否释放成功
     */
    public static boolean unLock(Jedis jedis, String lockKey, String requestId) {
        String script = "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end";
        Object result = jedis.eval(script, Collections.singletonList(lockKey), Collections.singletonList(requestId));
        if (RELEASE_SUCCESS.equals(result)) {
            return true;
        }
        return false;
    }
}
```
执行结果：
---
1. 加锁时set的requestId设置为唯一标识，删除时采用Lua脚本执行判断并释放锁（原子性）

三、常用错误
===
场景一：
---
```
public static void tryLock(Jedis jedis, String lockKey, String requestId, int expireTime) {
    Long result = jedis.setnx(lockKey, requestId);
    if (result == 1) {
        // 若在这里程序突然崩溃，则无法设置过期时间，将发生死锁
        jedis.expire(lockKey, expireTime);
    }
}
```
执行结果：
---
1. setnx和expire是两个方法，不具有原子性
1. 低版本不支持set多形参方法，setnx被调用时若程序异常或崩溃，则会发生死锁

场景二：（2.6.12版本以下）
---
```
public static boolean tryLock(Jedis jedis, String lockKey, int expireTime) {
    long expires = System.currentTimeMillis() + expireTime;
    String expiresStr = String.valueOf(expires);
    // 如果当前锁不存在，返回加锁成功
    if (jedis.setnx(lockKey, expiresStr) == 1) {
        return true;
    }
    // 如果锁存在，获取锁的过期时间
    String currentValueStr = jedis.get(lockKey);
    if (currentValueStr != null && Long.parseLong(currentValueStr) < System.currentTimeMillis()) {
        // 锁已过期，获取上一个锁的过期时间，并设置现在锁的过期时间
        String oldValueStr = jedis.getSet(lockKey, expiresStr);
        if (oldValueStr != null && oldValueStr.equals(currentValueStr)) {
            // 考虑多线程并发的情况，只有一个线程的设置值和当前值相同，它才有权利加锁
            return true;
        }
    }
    // 其他情况，一律返回加锁失败
    return false;
}
```
执行结果：
---
1. 过期时间由客户端自己生成，要求强制分布式下每个客户端的时间必须同步
1. 当锁过期时，多线程情况下执行getSet()方法，只有一个客户端可以加锁成功，但其锁的过期时间可能被覆盖
1. 锁不具备拥有者标识，任何客户端都可以解锁

场景三：
---
public static void unLock(Jedis jedis, String lockKey) {
    jedis.del(lockKey);
}
1、当业务执行时间大于锁过期时间时，未判断锁是否为自己的，有可能误删

场景四：
---
```
public static void unLock(Jedis jedis, String lockKey, String requestId) {
    // 判断加锁与解锁是不是同一个客户端
    if (requestId.equals(jedis.get(lockKey))) {
        // 若在此时，这把锁突然不是这个客户端的，则会误解锁
        jedis.del(lockKey);
    }
}
```
执行结果：
---
1. 同样的get和del是两个方法，不具有原子性

四、其他说明
1. 当业务执行时间大于锁过期时间时：采用守护线程，用于给自己的锁“续期”
1. Redlock算法，节点崩溃宕机，延迟重启
1. Redisson实现