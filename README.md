# JQuick Connector

简体中文 | [English](./readme-en.md)

一个强大的数据连接器框架，支持使用类SQL语法统一查询多种数据源，包括数据库、文件和REST API。同时支持通过XML配置文件定义连接器查询，实现声明式数据访问。

## 目录

- [特性](#特性)
- [快速开始](#快速开始)
- [基本查询语法](#基本查询语法)
- [数据类型](#数据类型)
- [字段处理器](#字段处理器)
- [连接器查询示例](#连接器查询示例)
- [XML集成配置](#xml集成配置)
- [支持的连接器](#支持的连接器)

---

## 特性

- **统一查询接口**: 使用类SQL语法查询多样化数据源
- **多数据源支持**:
    - **数据库**: MySQL、PostgreSQL、Oracle、ClickHouse、H2等
    - **文件**: CSV、Excel、JSON、XML、YAML、Properties
    - **REST API**: 基于jQuickCURL的HTTP请求
    - **缓存**: Redis
- **灵活字段映射**: 通过字段处理器提取和转换数据
- **类型安全**: 支持数据字段的强类型定义
- **上下文变量**: 支持使用变量的参数化查询
- **XML声明式配置**: 支持通过XML配置文件定义连接器，类似MyBatis Mapper的使用方式
- **动态代理**: 自动生成Service接口的代理实现，简化数据访问

---

## 快速开始

### Maven依赖

```xml
<dependency>
    <groupId>io.github.paohaijiao</groupId>
    <artifactId>jquick-connector</artifactId>
    <version>2.1.0</version>
</dependency>
```

### 基本查询语法

```sql
SELECT
    field(源字段) -> 目标字段:数据类型,
    path('$.json.路径') -> json字段:string
FROM 连接器类型(
    属性1: '值1',
    属性2: 123,
    属性3: {变量名}
)
```

### 代码调用方式

```java
// 直接使用工厂执行查询
JQuickConnectorFactory factory = new JQuickConnectorFactory();
String query = "SELECT field(id) -> id:Long FROM MYSQL(url: 'jdbc:mysql://localhost:3306/db', username: 'root', password: 'pwd', sql: 'select * from users')";
JQuickDataSet dataSet = factory.executeQuery(query);
dataSet.printTable();
```

---

## 数据类型

支持的数据类型包括：

| 类型 | 说明 |
|------|------|
| Integer | 整数 |
| Long | 长整数 |
| Float | 浮点数 |
| Double | 双精度浮点数 |
| String | 文本数据 |
| Boolean | 布尔值 |
| Date | 日期时间值 |
| Object | 复杂对象（JSON结构） |

---

## 字段处理器

### Field 处理器

从扁平结构中提取数据（数据库列、CSV字段），语法格式：

```sql
field(列名) -> 目标字段:数据类型
```

**示例：**
```sql
field(id) -> userId:Long,
field(name) -> userName:String
```

### Path 处理器

从嵌套结构中提取数据（JSON、XML、YAML等），使用JSONPath语法：

```sql
path('$.路径.字段') -> 目标字段:数据类型
```

**示例：**
```sql
path('$.user.name') -> name:String,
path('$.department.employees[0]') -> firstEmployee:Object
```

---

## 连接器查询示例

### MySQL 数据库查询

```sql
SELECT
    field(id) -> cid:Long,
    field(user_id) -> user_id:Long,
    field(title) -> title:String,
    field(content) -> content:String,
    field(type) -> type:String,
    field(tenant_id) -> tenant_id:Long,
    field(created_time) -> created_time:Date,
    field(is_deleted) -> is_deleted:Boolean
FROM MYSQL(
    url: 'jdbc:mysql://localhost:3306/database',
    username: 'root',
    password: 'password',
    sql: 'select * from business_activity',
    driver: 'com.mysql.jdbc.Driver'
)
```

### PostgreSQL 数据库查询

```sql
SELECT
    field(id) -> id:Long,
    field(name) -> name:String
FROM POSTGRESQL(
    url: 'jdbc:postgresql://localhost:5432/database',
    username: 'postgres',
    password: 'password',
    sql: 'select * from users'
)
```

### 带变量的数据库查询

```sql
SELECT
    field(id) -> id:Integer,
    field(name) -> name:Integer
FROM MYSQL(
    url: 'localhost',
    port: 3306,
    database: 'user_db',
    sql: 'select * from users',
    username: {db_user},
    password: {db_password}
)
```

### CSV 文件查询

```sql
SELECT
    field(id) -> id:Long,
    field(name) -> name:String,
    field(age) -> age:Integer,
    field(salary) -> salary:Double,
    field(is_active) -> is_active:Boolean,
    field(birth_date) -> birth_date:Date
FROM CSV(
    filepath: 'D:/data/data.csv',
    split: ',',
    header: 'true'
)
```

### Excel 文件查询

```sql
SELECT
    field(is_active) -> is_active:Boolean,
    field(birth_date) -> birth_date:Date,
    field(name) -> name:String,
    field(id) -> id:Long,
    field(salary) -> salary:Double,
    field(age) -> age:Integer
FROM EXCEL(
    filepath: 'D:/data/data.xlsx',
    sheet: 'Sheet1',
    header: 'true'
)
```

### JSON 文件查询

```sql
SELECT
    field(id) -> id:String,
    field(name) -> name:String,
    path('$.manager.title') -> title:String,
    field(manager) -> manager:Object
FROM JSON(
    filepath: 'D:/data/data.json',
    searchPath: '$.departments'
)
```

### XML 文件查询

```sql
SELECT
    path('$.attributes.id[0]') -> id:Long,
    path('$.user.name[0]') -> name:String,
    path('$.user.email[0]') -> email:String,
    path('$.user.age[0]') -> age:String,
    path('$.user.department[0]') -> department:Object,
    path('$.user.salary[0]') -> salary:Object,
    path('$.user.hireDate[0]') -> hireDate:Object
FROM XML(
    filepath: 'D:/data/user.xml',
    searchPath: '$.users'
)
```

### YAML 文件查询

```sql
SELECT
    path('$.app.name') -> name:String,
    path('$.app.version') -> version:String
FROM YAML(
    filepath: 'D:/data/config.yml',
    searchPath: '$'
)
```

### Properties 文件查询

```sql
SELECT
    path('$.database.username') -> username:String,
    path('$.database.password') -> password:Object,
    path('$.server.port') -> port:Object,
    path('$.logging.level') -> level:Object
FROM PROPERTIES(
    filepath: 'D:/data/config.properties',
    searchPath: '$'
)
```

### Redis 查询

```sql
SELECT
    field(name) -> name:String,
    field(age) -> age:Long,
    field(email) -> email:String
FROM REDIS(
    host: '127.0.0.1',
    port: 6379,
    password: '',
    database: 0,
    redisKey: 'user:1'
)
```

### REST API 查询

```sql
SELECT
    field(projectId) -> projectId:String,
    field(projectName) -> projectName:String,
    field(projectStage) -> projectStage:Object
FROM CURL(
    curl: `curl -X GET 'http://api.example.com/data' -H 'User-Agent: Mozilla/5.0'`,
    searchPath: '$.data'
)
```

---

## XML集成配置

JQuick Connector支持通过XML配置文件定义连接器查询规则，类似MyBatis Mapper的使用方式。这种方式可以将查询逻辑与业务代码分离，便于维护。

### 1. 创建XML配置文件

在项目资源目录（如 `src/main/resources`）下创建XML配置文件，例如 `jquick-connector.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE connectors PUBLIC "-//PAOHAIJIAO//DTD JQUICK CONNECTOR 1.0//EN"
        "classpath:paohaijiao/dtd/Jquick-connector.dtd">

<connectors namespace="com.example.service.UserConnectorService">
    <!-- 数据库查询示例 -->
    <connector name="getUserById" returnClass="com.example.User">
        SELECT
            field(id) -> id:Long,
            field(name) -> name:String,
            field(email) -> email:String,
            field(age) -> age:Integer
        FROM MYSQL(
            url: 'jdbc:mysql://localhost:3306/user_db',
            username: 'root',
            password: 'password',
            sql: 'select * from user where id = {userId}'
        )
    </connector>

    <!-- CSV文件查询示例 -->
    <connector name="importCsvData" returnClass="java.util.List">
        SELECT
            field(id) -> id:Long,
            field(name) -> name:String,
            field(value) -> value:Double
        FROM CSV(
            filepath: 'D:/data/input.csv',
            split: ',',
            header: 'true'
        )
    </connector>

    <!-- JSON文件查询示例 -->
    <connector name="readJsonConfig" returnClass="java.util.List">
        SELECT
            path('$.database.username') -> username:String,
            path('$.database.password') -> password:String,
            path('$.server.port') -> port:Integer
        FROM JSON(
            filepath: 'D:/data/config.json',
            searchPath: '$.settings'
        )
    </connector>

    <!-- REST API查询示例 -->
    <connector name="fetchApiData" returnClass="java.util.List">
        SELECT
            field(projectId) -> projectId:String,
            field(projectName) -> projectName:String
        FROM CURL(
            curl: `curl -X GET 'http://api.example.com/projects'`,
            searchPath: '$.data'
        )
    </connector>
</connectors>
```

### 2. 创建Service接口

创建一个Java接口，方法名需要与XML配置中的 `connector name` 对应：

```java
package com.example.service;

import com.github.paohaijiao.statement.JQuickDataSet;
import com.github.paohaijiao.xml.param.Param;

public interface UserConnectorService {

    // 方法名对应XML中的name="getUserById"
    // @Param注解用于绑定SQL中的变量占位符
    JQuickDataSet getUserById(@Param("userId") Long userId);

    // 方法名对应XML中的name="importCsvData"
    JQuickDataSet importCsvData();

    // 方法名对应XML中的name="readJsonConfig"
    JQuickDataSet readJsonConfig();

    // 方法名对应XML中的name="fetchApiData"
    JQuickDataSet fetchApiData();
}
```

### 3. 通过工厂创建代理并使用

```java
import com.github.paohaijiao.xml.JQuickConnectorXmlParseFactory;
import com.github.paohaijiao.xml.factory.JQuickFactory;
import com.github.paohaijiao.xml.factory.JQuickXmlFactory;
import com.github.paohaijiao.xml.service.UserConnectorService;

public class ConnectorTest {

    public void test() {
        // 创建解析工厂
        JQuickConnectorXmlParseFactory parser = new JQuickConnectorXmlParseFactory();

        // 创建XML工厂，指定XML配置文件路径
        JQuickFactory factory = new JQuickXmlFactory(parser, "jquick-connector.xml");

        // 创建Service接口的代理实例
        UserConnectorService service = factory.createApi(UserConnectorService.class);

        // 调用方法执行查询
        JQuickDataSet result = service.getUserById(1L);
        result.printTable();

        result.getRows().forEach(row -> {
            System.out.println("ID: " + row.get("id"));
            System.out.println("Name: " + row.get("name"));
            System.out.println("Email: " + row.getString("email"));
        });
    }
}
```

### XML配置说明

#### `<connectors>` 根元素

| 属性 | 必需 | 说明 |
|------|------|------|
| namespace | 是 | Service接口的全限定类名 |

#### `<connector>` 子元素

| 属性 | 必需 | 说明 |
|------|------|------|
| name | 是 | 连接器名称，对应Service接口的方法名 |
| returnClass | 是 | 返回值类型的全限定类名 |

#### `<if>` 条件元素

支持条件判断，属性 `test` 为必需属性，表达式为布尔判断：

```xml
<connector name="conditionalQuery" returnClass="java.util.List">
    SELECT
        field(id) -> id:Long,
        field(name) -> name:String
    FROM MYSQL(
        url: 'jdbc:mysql://localhost:3306/db',
        username: 'root',
        password: 'pwd',
        sql: 'select * from users'
    )
    <if test="condition">
        <!-- 条件成立时附加的查询内容 -->
    </if>
</connector>
```

#### `<foreach>` 循环元素

支持集合遍历，用于动态生成查询条件：

```xml
<connector name="batchQuery" returnClass="java.util.List">
    SELECT
        field(id) -> id:Long,
        field(name) -> name:String
    FROM MYSQL(
        url: 'jdbc:mysql://localhost:3306/db',
        username: 'root',
        password: 'pwd',
        sql: 'select * from users where id in'
    )
    <foreach collection="ids" item="id" open="(" close=")" separator=",">
        {id}
    </foreach>
</connector>
```

| 属性 | 必需 | 说明 |
|------|------|------|
| collection | 是 | 集合参数名 |
| item | 是 | 遍历元素的变量名 |
| open | 否 | 循环开始时附加的内容 |
| close | 否 | 循环结束时附加的内容 |
| separator | 否 | 元素之间的分隔符 |

#### `<choose>` 选择元素

支持多条件分支判断：

```xml
<connector name="chooseQuery" returnClass="java.util.List">
    SELECT
        field(id) -> id:Long,
        field(name) -> name:String
    FROM MYSQL(
        url: 'jdbc:mysql://localhost:3306/db',
        username: 'root',
        password: 'pwd',
        sql: 'select * from users where'
    )
    <choose>
        <when test="type == 1">
            type = 1
        </when>
        <when test="type == 2">
            type = 2
        </when>
        <otherwise>
            type = 0
        </otherwise>
    </choose>
</connector>
```

---

## 支持的连接器

### 数据库连接器

| 连接器类型 | 处理器类 | 必需参数 | 可选参数 |
|-----------|---------|---------|---------|
| MySQL | MySqlConnectorHandler | url, username, password, sql | driver, database, port |
| PostgreSQL | PostgreSQLConnectorHandler | url, username, password, sql | driver, database, port |
| Oracle | OracleConnectorHandler | url, username, password, sql | driver, serviceName, port |
| ClickHouse | ClickHouseConnectorHandler | url, username, password, sql | driver, database, port |
| H2 | H2ConnectorHandler | url, username, password, sql | driver |
| DB2 | DB2ConnectorHandler | url, username, password, sql | driver, database, port |
| Derby | DerbyConnectorHandler | url, username, password, sql | driver |
| Hive | HiveConnectorHandler | url, username, password, sql | driver, database |
| Impala | ImpalaConnectorHandler | url, username, password, sql | driver, database |
| KingBase (金仓) | KingBaseConnectorHandler | url, username, password, sql | driver, database, port |
| SQLite | SQliteConnectorHandler | url, sql | driver |
| Sybase | SysbaseConnectorHandler | url, username, password, sql | driver, database, port |
| DaMeng (达梦) | DaMengConnectorHandler | url, username, password, sql | driver, database, port |
| Informix | InfomixConnectorHandler | url, username, password, sql | driver, database, port |

### 文件连接器

| 连接器类型 | 处理器类 | 必需参数 | 可选参数 |
|-----------|---------|---------|---------|
| CSV | CsvConnectorHandler | filepath | split, header, encoding |
| Excel | ExcelConnectorHandler | filepath | sheet, header, startRow |
| JSON | JsonConnectorHandler | filepath | searchPath, encoding |
| XML | XmlConnectorHandler | filepath | searchPath, encoding |
| YAML | YmlConnectorHandler | filepath | searchPath, encoding |
| Properties | PropertiesConnectorHandler | filepath | searchPath, encoding |

### 缓存连接器

| 连接器类型 | 处理器类 | 必需参数 | 可选参数 |
|-----------|---------|---------|---------|
| Redis | RedisConnectorHandler | host, port | password, database, redisKey |

### REST连接器

| 连接器类型 | 处理器类 | 必需参数 | 可选参数 |
|-----------|---------|---------|---------|
| CURL | CurlConnectorHandler | curl | searchPath |

---

## 许可证

本项目基于 [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0) 许可证开源。
