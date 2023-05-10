RedisClient

配置文件：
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

这里强烈推荐配置好Redis,本项目中有很多工具类是基于Redis的
