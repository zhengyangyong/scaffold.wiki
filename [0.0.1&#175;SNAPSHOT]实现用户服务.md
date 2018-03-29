我们使用ServiceComb Java Chassis构建第一个微服务，用户服务，我们在项目下创建两个模块：

| 模块名                  | 描述                                     |
| :--------------------- | :--------------------------------------- |
| common                 | 项目通用模块，放置接口，DTO等              |
| user-service           | 用户微服务                                |

## Common模块
在common模块中，我们定义UserService接口：
```java
public interface UserService {
  long logon(UserDTO user);
  long login(UserDTO user);
  UserDTO getUserInfo(String name);
}
```
Logon用于新用户注册，Login用于用户登录验证，getUserInfo用于通过用户名查找用户信息。

## user-service微服务
### 编写服务Endpoint
我们使用spring-boot-starter-provider开发微服务Endpoint，引入如下依赖：
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
  <groupId>org.apache.servicecomb</groupId>
  <artifactId>spring-boot-starter-provider</artifactId>
</dependency>
```
在UserServiceImpl中实现UserService接口的所有方法。

### 用户信息持久化
我们需要持久化用户的信息，包括用户名、密码和已经缴纳的定金，所以引入spring-boot-starter-data-jpa，使用MySQL数据库，引入MySQL驱动：
```xml
<dependency>
  <groupId>mysql</groupId>
  <artifactId>mysql-connector-java</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

定义存储User信息的实体UserEntity：
```java
@Entity
@Table(name = "T_User")
public class UserEntity {
  @Id
  @GeneratedValue(strategy = GenerationType.AUTO)
  private long id;

  private String name;

  private String password;

  private Double deposit;

  public long getId() {
    return id;
  }

  public void setId(long id) {
    this.id = id;
  }

  public String getName() {
    return name;
  }

  public void setName(String name) {
    this.name = name;
  }

  public String getPassword() {
    return password;
  }

  public void setPassword(String password) {
    this.password = password;
  }

  public Double getDeposit() {
    return deposit;
  }

  public void setDeposit(Double deposit) {
    this.deposit = deposit;
  }

  public UserEntity() {
  }

  public UserEntity(String name, String password, Double balance) {
    this.name = name;
    this.password = password;
    this.deposit = balance;
  }
}
```
在CodeFist模式下，会在数据库中自动创建T_User表与此实体映射，id通过@GeneratedValue(strategy = GenerationType.AUTO)标记为自增长字段。

然后我们继承JPA的PagingAndSortingRepository来实现ORM操作：
```java
@Repository
public interface UserRepository extends PagingAndSortingRepository<UserEntity, Long> {
  UserEntity findByName(String name);
}
```

### 配置数据库连接
数据库的连接配置在application.properties中，包含了目标数据库，数据库用户名，数据库密码和JPA配置。

### ServiceComb Java Chassis微服务配置
ServiceComb Java Chassis微服务的所有配置都在microservice.yaml中，主要包括ServiceCenter（服务注册&发现）地址，Rest Provider发布地址以及治理策略等。

### 相关资料
1. Spring Boot中的JPA示例：
  https://spring.io/guides/gs/accessing-data-jpa/
2. 在Spring Boot中使用ServiceComb:
  http://servicecomb.incubator.apache.org/cn/users/use-servicecomb-in-spring-boot/
3. ServiceComb Java Chassis微服务配置：
  http://servicecomb.incubator.apache.org/cn/users/service-definition/
  http://servicecomb.incubator.apache.org/cn/users/service-configurations/
  http://servicecomb.incubator.apache.org/cn/users/communicate-protocol/