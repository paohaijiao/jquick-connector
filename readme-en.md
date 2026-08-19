
# JQuick Connector

[简体中文](./README.md) | English

A powerful data connector framework that supports unified querying of multiple data sources using SQL-like syntax, including databases, files, and REST APIs. It also supports defining connector queries through XML configuration files for declarative data access.

## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Basic Query Syntax](#basic-query-syntax)
- [Data Types](#data-types)
- [Field Processors](#field-processors)
- [Connector Query Examples](#connector-query-examples)
- [XML Integration Configuration](#xml-integration-configuration)
- [Supported Connectors](#supported-connectors)

---

## Features

- **Unified Query Interface**: Query diverse data sources using SQL-like syntax
- **Multiple Data Source Support**:
  - **Databases**: MySQL, PostgreSQL, Oracle, ClickHouse, H2, etc.
  - **Files**: CSV, Excel, JSON, XML, YAML, Properties
  - **REST APIs**: HTTP requests based on jQuickCURL
  - **Cache**: Redis
- **Flexible Field Mapping**: Extract and transform data through field processors
- **Type Safety**: Supports strong typing definition of data fields
- **Context Variables**: Supports parameterized queries using variables
- **XML Declarative Configuration**: Define connectors through XML configuration files, similar to MyBatis Mapper usage
- **Dynamic Proxy**: Automatically generate proxy implementations for Service interfaces, simplifying data access

---

## Quick Start

### Maven Dependency

```xml
<dependency>
    <groupId>io.github.paohaijiao</groupId>
    <artifactId>jquick-connector</artifactId>
    <version>2.1.0</version>
</dependency>
```

### Basic Query Syntax

```sql
SELECT
    field(source field) -> target field:data type,
    path('$.json.path') -> json field:string
FROM connector type(
    attribute1: 'value1',
    attribute2: 123,
    attribute3: {variable name}
)
```

### Code Usage

```java
// Execute queries directly using the factory
JQuickConnectorFactory factory = new JQuickConnectorFactory();
String query = "SELECT field(id) -> id:Long FROM MYSQL(url: 'jdbc:mysql://localhost:3306/db', username: 'root', password: 'pwd', sql: 'select * from users')";
JQuickDataSet dataSet = factory.executeQuery(query);
dataSet.printTable();
```

---

## Data Types

Supported data types include:

| Type | Description |
|------|-------------|
| Integer | Integer number |
| Long | Long integer |
| Float | Floating-point number |
| Double | Double-precision floating-point number |
| String | Text data |
| Boolean | Boolean value |
| Date | Date and time value |
| Object | Complex object (JSON structure) |

---

## Field Processors

### Field Processor

Extract data from flat structures (database columns, CSV fields) with the syntax:

```sql
field(column name) -> target field:data type
```

**Example:**
```sql
field(id) -> userId:Long,
field(name) -> userName:String
```

### Path Processor

Extract data from nested structures (JSON, XML, YAML, etc.) using JSONPath syntax:

```sql
path('$.path.field') -> target field:data type
```

**Example:**
```sql
path('$.user.name') -> name:String,
path('$.department.employees[0]') -> firstEmployee:Object
```

---

## Connector Query Examples

### MySQL Database Query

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

### PostgreSQL Database Query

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

### Database Query with Variables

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

### CSV File Query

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

### Excel File Query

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

### JSON File Query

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

### XML File Query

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

### YAML File Query

```sql
SELECT
    path('$.app.name') -> name:String,
    path('$.app.version') -> version:String
FROM YAML(
    filepath: 'D:/data/config.yml',
    searchPath: '$'
)
```

### Properties File Query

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

### Redis Query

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

### REST API Query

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

## XML Integration Configuration

JQuick Connector supports defining connector query rules through XML configuration files, similar to MyBatis Mapper usage. This approach separates query logic from business code, making it easier to maintain.

### 1. Create XML Configuration File

Create an XML configuration file in your project's resource directory (e.g., `src/main/resources`), such as `jquick-connector.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE connectors PUBLIC "-//PAOHAIJIAO//DTD JQUICK CONNECTOR 1.0//EN"
        "classpath:paohaijiao/dtd/Jquick-connector.dtd">

<connectors namespace="com.example.service.UserConnectorService">
    <!-- Database query example -->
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

    <!-- CSV file query example -->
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

    <!-- JSON file query example -->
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

    <!-- REST API query example -->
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

### 2. Create Service Interface

Create a Java interface where the method names must correspond to the `connector name` in the XML configuration:

```java
package com.example.service;

import com.github.paohaijiao.statement.JQuickDataSet;
import com.github.paohaijiao.xml.param.Param;

public interface UserConnectorService {

    // Method name corresponds to name="getUserById" in XML
    // @Param annotation binds variable placeholders in SQL
    JQuickDataSet getUserById(@Param("userId") Long userId);

    // Method name corresponds to name="importCsvData" in XML
    JQuickDataSet importCsvData();

    // Method name corresponds to name="readJsonConfig" in XML
    JQuickDataSet readJsonConfig();

    // Method name corresponds to name="fetchApiData" in XML
    JQuickDataSet fetchApiData();
}
```

### 3. Create Proxy Through Factory and Use It

```java
import com.github.paohaijiao.xml.JQuickConnectorXmlParseFactory;
import com.github.paohaijiao.xml.factory.JQuickFactory;
import com.github.paohaijiao.xml.factory.JQuickXmlFactory;
import com.example.service.UserConnectorService;

public class ConnectorTest {

    public void test() {
        // Create parsing factory
        JQuickConnectorXmlParseFactory parser = new JQuickConnectorXmlParseFactory();

        // Create XML factory, specify XML configuration file path
        JQuickFactory factory = new JQuickXmlFactory(parser, "jquick-connector.xml");

        //  Create proxy instance of the Service interface
        UserConnectorService service = factory.createApi(UserConnectorService.class);

        // Call methods to execute queries
        JQuickDataSet result = service.getUserById(1L);
        result.printTable();

        // Iterate through results
        result.getRows().forEach(row -> {
            System.out.println("ID: " + row.get("id"));
            System.out.println("Name: " + row.get("name"));
            System.out.println("Email: " + row.get("email"));
        });
    }
}
```

### XML Configuration Reference

#### `<connectors>` Root Element

| Attribute | Required | Description |
|-----------|----------|-------------|
| namespace | Yes | Fully qualified class name of the Service interface |

#### `<connector>` Child Element

| Attribute | Required | Description |
|-----------|----------|-------------|
| name | Yes | Connector name, corresponding to the method name of the Service interface |
| returnClass | Yes | Fully qualified class name of the return type |

#### `<if>` Conditional Element

Supports conditional evaluation. The `test` attribute is required and the expression evaluates to a boolean:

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
        <!-- Query content appended when the condition is true -->
    </if>
</connector>
```

#### `<foreach>` Loop Element

Supports collection iteration for dynamically generating query conditions:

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

| Attribute | Required | Description |
|-----------|----------|-------------|
| collection | Yes | Collection parameter name |
| item | Yes | Variable name for the iterated element |
| open | No | Content appended at the beginning of the loop |
| close | No | Content appended at the end of the loop |
| separator | No | Separator between elements |

#### `<choose>` Select Element

Supports multi-condition branch evaluation:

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

## Supported Connectors

### Database Connectors

| Connector Type | Handler Class | Required Parameters | Optional Parameters |
|---------------|--------------|--------------------|--------------------|
| MySQL | MySqlConnectorHandler | url, username, password, sql | driver, database, port |
| PostgreSQL | PostgreSQLConnectorHandler | url, username, password, sql | driver, database, port |
| Oracle | OracleConnectorHandler | url, username, password, sql | driver, serviceName, port |
| ClickHouse | ClickHouseConnectorHandler | url, username, password, sql | driver, database, port |
| H2 | H2ConnectorHandler | url, username, password, sql | driver |
| DB2 | DB2ConnectorHandler | url, username, password, sql | driver, database, port |
| Derby | DerbyConnectorHandler | url, username, password, sql | driver |
| Hive | HiveConnectorHandler | url, username, password, sql | driver, database |
| Impala | ImpalaConnectorHandler | url, username, password, sql | driver, database |
| KingBase | KingBaseConnectorHandler | url, username, password, sql | driver, database, port |
| SQLite | SQliteConnectorHandler | url, sql | driver |
| Sybase | SysbaseConnectorHandler | url, username, password, sql | driver, database, port |
| DaMeng | DaMengConnectorHandler | url, username, password, sql | driver, database, port |
| Informix | InfomixConnectorHandler | url, username, password, sql | driver, database, port |

### File Connectors

| Connector Type | Handler Class | Required Parameters | Optional Parameters |
|---------------|--------------|--------------------|--------------------|
| CSV | CsvConnectorHandler | filepath | split, header, encoding |
| Excel | ExcelConnectorHandler | filepath | sheet, header, startRow |
| JSON | JsonConnectorHandler | filepath | searchPath, encoding |
| XML | XmlConnectorHandler | filepath | searchPath, encoding |
| YAML | YmlConnectorHandler | filepath | searchPath, encoding |
| Properties | PropertiesConnectorHandler | filepath | searchPath, encoding |

### Cache Connector

| Connector Type | Handler Class | Required Parameters | Optional Parameters |
|---------------|--------------|--------------------|--------------------|
| Redis | RedisConnectorHandler | host, port | password, database, redisKey |

### REST Connector

| Connector Type | Handler Class | Required Parameters | Optional Parameters |
|---------------|--------------|--------------------|--------------------|
| CURL | CurlConnectorHandler | curl | searchPath |

---

## License

This project is licensed under the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0).
