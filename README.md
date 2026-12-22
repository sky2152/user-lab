# user-lab · 实验一后端

Spring Boot 3.5.0 + MyBatis 3.0.4 + MySQL 8 的用户信息 CRUD。

## 目录

```
user-lab/
├── backend/                 # Maven 项目根（IDEA 里 Open 这一层）
│   ├── pom.xml
│   └── src/
│       ├── main/java/com/example/userlab/
│       │   ├── UserLabApplication.java
│       │   ├── User.java
│       │   ├── UserMapper.java
│       │   ├── UserService.java
│       │   └── UserController.java
│       ├── main/resources/application.yml
│       └── test/java/com/example/userlab/UserServiceTest.java
└── db/init.sql              # 建库、建账户、建表
```

## 本机环境（已核实）

- JDK 17：`C:\Program Files\Java\jdk-17`（系统默认 JAVA_HOME 指向的是 JDK 25，跑本项目必须换成 17）
- MySQL 8.0.43：服务 `MySQL80` 正在运行，端口 3306
- Maven：未加入 PATH；缓存版本在 `C:\Users\Polaris\.m2\wrapper\dists\apache-maven-3.9.16\...\bin`

## 运行

```powershell
# 1. 初始化数据库（把密码换成自己的）
mysql -u root -p < db\init.sql

# 2. 设置本窗口的环境变量
$env:DB_USER = 'labuser'
$env:DB_PASSWORD = '你的实验密码'

# 3. 编译测试并启动
cd backend
mvn test
mvn spring-boot:run
```

打包与 jar 运行：

```powershell
mvn clean package
java -jar target/backend-0.0.1-SNAPSHOT.jar
```

## 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/users` | 列表 |
| GET | `/api/users/{id}` | 单条，不存在 404 |
| POST | `/api/users` | 新增，201 + Location；字段非法 400 |
| PUT | `/api/users/{id}` | 全量更新 |
| DELETE | `/api/users/{id}` | 删除，204；不存在 404 |
