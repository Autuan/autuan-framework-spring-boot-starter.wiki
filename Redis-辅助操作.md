使用此项目时强烈推荐配置好Redis,本项目中有很多工具类是基于Redis的

本项目引入了 Redisson , 故使用本项目时可以直接使用 Redisson 相关操作。 

Redisson 介绍 ： [点击直达](https://github.com/redisson/redisson)

## 配置文件：
````
# redis database
spring.redis.database=0
# redis 主机(ip/域名)
spring.redis.host=127.0.0.1
# redis 端口
spring.redis.port=3306
# redis 连接密码
spring.redis.password=password
````

## 注解使用
你可以使用注解来方便操作一些常用的 Redis 操作

### ProjectCache 缓存通用注解 读 & 写
### ProjectCacheEvict  缓存删除
### ProjectCachePut 缓存更新
