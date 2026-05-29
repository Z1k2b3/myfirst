# AI 职位建议系统

## 项目简介

本项目是一个基于 Spring Boot + Vue 3 的用户管理与 AI 职位建议系统。系统提供用户的增删改查功能，并集成 Ollama AI 服务，根据用户的姓名、性别和性格信息提供个性化的职位建议。

## 技术栈

### 后端
- **语言**: Java 17
- **框架**: Spring Boot 3.2.x
- **数据库**: MySQL 8.0+
- **ORM**: MyBatis-Plus 3.5.6
- **AI服务**: Ollama (qwen2.5:1.5b)

### 前端
- **框架**: Vue 3 (Composition API)
- **HTTP库**: Axios
- **样式**: 原生 CSS

## 使用前提

### 1. 环境要求

| 依赖 | 版本 | 说明 |
|------|------|------|
| JDK | 17+ | Java 开发环境 |
| Maven | 3.8+ | 项目构建工具 |
| MySQL | 8.0+ | 数据库 |
| Ollama | 最新版 | AI 推理引擎 |

### 2. 服务部署

#### MySQL 数据库配置

1. 创建数据库：
```sql
CREATE DATABASE learn_uve_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. 创建用户表：
```sql
CREATE TABLE user (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    gender VARCHAR(10),
    personality VARCHAR(200),
    self_evaluation TEXT,
    post VARCHAR(100),
    deleted TINYINT DEFAULT 0,
    create_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    update_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

#### Ollama 部署

1. 安装 Ollama：
   - 下载地址：https://ollama.com/download
   - 安装完成后启动服务

2. 控制台拉取模型：
```bash
ollama pull qwen2.5:1.5b
```

3. 控制台启动 Ollama 服务（软件已经启动可以不弄，弄了也没事）：
```bash
ollama serve
```

### 3. 配置文件

修改 `src/main/resources/application.properties`：

```properties
# 数据库配置
spring.datasource.url=jdbc:mysql://localhost:3306/learn_uve_db?useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
spring.datasource.username=数据库用户名
spring.datasource.password=数据库密码
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# MyBatis-Plus 配置
mybatis-plus.configuration.map-underscore-to-camel-case=true

# Ollama 配置
ollama.base-url=http://localhost:11434
ollama.model=qwen2.5:1.5b
```

## 运行项目

### 开发模式

1. 克隆项目到本地
2. 进入项目目录
3. 运行后端服务：

```bash
cd 项目（AI）
mvn spring-boot:run
```

4. 访问前端页面：

启动后端后，在浏览器中访问：
```
http://localhost:8080/index.html
```

### 打包部署

```bash
# 打包
mvn clean package

# 运行
java -jar target/learn-uve-0.0.1-SNAPSHOT.jar
```

## 功能说明

### 用户管理

1. **添加用户**: 输入 ID（可选）、姓名、性别、性格、自我评价、岗位，点击添加
2. **查询用户**: 输入用户 ID 进行精准查询
3. **筛选用户**: 通过性别和岗位下拉框筛选用户
4. **编辑用户**: 点击编辑按钮修改用户信息
5. **删除用户**: 点击删除按钮删除用户（逻辑删除）

### AI 职位建议

根据用户输入的信息，调用 Ollama AI 生成个性化的职位建议：

- **用户ID**（可选）: 输入ID自动补全姓名、性别、性格
- **姓名**（必填）: 用户姓名
- **性别**（可选）: 如男、女
- **性格**（可选）: 如开朗、细心、严谨、创新等

**使用方式**:
1. 直接输入姓名、性别、性格获取建议
2. 或输入用户ID，系统自动补全信息后获取建议

## API 接口

### 用户管理接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/users | 获取所有用户 |
| GET | /api/users/{id} | 获取指定用户 |
| POST | /api/users | 添加新用户 |
| PUT | /api/users/{id} | 更新用户信息 |
| DELETE | /api/users/{id} | 删除用户 |

### AI 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/ai/suggest-job?name=xxx&gender=xxx&personality=xxx | 获取职位建议 |

## 项目结构

```
src/
├── main/
│   ├── java/com/example/learn_uve/
│   │   ├── controller/      # 控制层
│   │   │   ├── AiController.java
│   │   │   └── UserController.java
│   │   ├── service/         # 服务层
│   │   │   ├── OllamaService.java
│   │   │   ├── UserService.java
│   │   │   └── impl/
│   │   │       └── UserServiceImpl.java
│   │   ├── mapper/          # 数据访问层
│   │   │   └── UserMapper.java
│   │   ├── entity/          # 实体类
│   │   │   └── User.java
│   │   ├── config/          # 配置类
│   │   │   └── MybatisPlusConfig.java
│   │   └── LearnUveApplication.java
│   └── resources/
│       ├── mapper/          # MyBatis XML
│       ├── static/          # 静态资源
│       │   └── index.html
│       └── application.properties
└── test/
```

## 数据库字段说明

### user 表

| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | INT | 主键，自增 |
| name | VARCHAR(100) | 用户姓名（必填） |
| gender | VARCHAR(10) | 性别（男/女） |
| personality | VARCHAR(200) | 性格描述 |
| self_evaluation | TEXT | 自我评价 |
| post | VARCHAR(100) | 岗位 |
| deleted | TINYINT | 逻辑删除标识（0=正常，1=已删除） |
| create_time | DATETIME | 创建时间 |
| update_time | DATETIME | 更新时间 |

## 注意事项

1. 确保 MySQL 服务和 Ollama 服务在启动项目前已运行
2. 首次运行需确保数据库表已创建
3. Ollama 模型首次使用会自动下载，可能需要较长时间（约2GB）
4. AI 响应时间取决于模型大小和硬件性能
5. 建议使用 8GB 以上内存运行 qwen2.5:1.5b 模型
