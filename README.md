# quick-toshihiko-pg

基于 [Sequelize](https://sequelize.org/) 的 PostgreSQL 快速接入层，与 [quick-toshihiko](https://github.com/mapleincode/quick-toshihiko)（MySQL / Toshihiko 版）用法对齐：用简写字段配置 + 目录约定批量初始化数据库与模型，按名称获取 Sequelize Model。

## 安装

```bash
npm install quick-toshihiko-pg --save
```

## 快速开始

```javascript
const { db, model } = require('quick-toshihiko-pg');

// 1. 初始化数据库（dbConfigs 必须为数组；url 为 Sequelize 连接串）
//    连接串请从环境变量等安全渠道读取，切勿硬编码账号密码
db.init([
  {
    name: 'mydb',                       // 数据库别名，对应 models 目录下的子目录名
    url: process.env.DATABASE_URL,      // 如 postgres://user:password@host:5432/dbname
  },
], './models');

// 2. 获取 Sequelize Model
const User = model.get('user');         // 或 model.get('mydb.user')
const user = await User.findOne({ where: { id: 1 } });
```

### 目录约定

`modelRoot`（如 `./models`）下按**数据库别名**建子目录，目录内放置 `.js` 模型文件（支持再嵌套一层子目录，隐藏文件会被跳过）：

```
models/
└── mydb/
    ├── user.js
    └── order.js
```

> 请始终显式传入 `modelRoot`；缺省值基于 `process.execPath` 拼接，通常不符合预期。

### 模型文件格式

每个模型文件导出 `config`（`[表名, 字段配置, 选项]`），其余导出的函数会被绑定到 Model 上作为自定义方法：

```javascript
// models/mydb/user.js
module.exports = {
  config: [
    'user',
    [
      'id,i',              // 第一个字段默认作为主键（setPrimaryKey: true）
      'userName,s=64',     // 驼峰属性名自动映射为 snake_case 列名 user_name；=64 指定长度
      'email,s,$t',        // $t 表示 allowNull: true
      ['token', 'access_token', 'u'],   // [属性名, 列名, 类型]，u=UUID 默认 UUIDV4
    ],
    {
      allowNull: true,          // 非主键字段统一 allowNull: true
      sequelizeSync: false,     // 生产环境建议关闭自动 sync（默认 true）
      sequelizeConfig: {},      // 透传给 Model.init 的额外选项
      sequelizeFieldsOptions: { // 按字段补充 Sequelize 属性选项
        email: { unique: true },
      },
    },
  ],

  // 自定义方法：this 绑定为 Model
  async findByName(name) {
    return this.findOne({ where: { userName: name } });
  },
};
```

字段也可以直接传 Sequelize 标准 attributes 对象（跳过简写解析），例如需要 `DATE` 等简写未覆盖的类型时：

```javascript
const { DataTypes } = require('sequelize');
module.exports = {
  config: ['user', { createdAt: { type: DataTypes.DATE, allowNull: false } }, {}],
};
```

### 字段简写规则（quickConfig）

每行格式：`名称[,类型[,allowNull/默认值[,默认值[,其他配置对象]]]]`，字符串按逗号拆分，也可写成数组。

- 类型简写：`s`=STRING、`sb`=STRING.BINARY、`t`=TEXT、`ct`=CITEXT、`ts`=TSVECTOR、`i`=INTEGER、`bi`=BIGINT、`r`=REAL、`d`=DOUBLE、`de`=DECIMAL、`f`=FLOAT、`b`=BOOLEAN、`u`=UUID（默认值 UUIDV4）；`类型=数字` 指定长度，如 `s=255`；
- 注意：本包中 `d` 为 **DOUBLE**（与 MySQL 版的 Datetime 不同），日期时间请直接传 `DataTypes.DATE`；
- `$t` / `true` 表示 `allowNull: true`，`$f` / `false` 表示 `allowNull: false`；其他值视为 `defaultValue`；
- 选项：`setPrimaryKey`（默认 `true`，把第一个字段设为主键）、`allowNull`（非主键字段统一 `allowNull: true`）。

## API

| 导出 | 说明 |
|------|------|
| `db.init(dbConfigs, modelRoot?, initOptions?)` | 初始化数据库与模型；`dbConfigs` 为 `[{ name, url }]` 数组 |
| `model.get(tableName)` | 获取 Sequelize Model，支持 `tableName` 或 `dbName.tableName`；不存在时抛错 |

模型默认启用 `timestamps: true`（`createdAt` / `updatedAt`）与 `freezeTableName: true`（表名不加复数）。

## 注意事项

- **自动 sync**：`sequelizeSync` 默认 `true`，初始化时会执行 `Model.sync()` 自动建表 / 对齐表结构；`sequelizeSyncForce` 默认 `false`（为 `true` 时会**删表重建**，切勿在生产开启）。生产环境建议显式设置 `sequelizeSync: false`，用迁移管理表结构。
- 同名表重复注册会抛出 `table: xxx already registed!`。
- `db.get` 当前版本未启用（返回 `null`），请统一使用 `model.get` 获取模型。
- **安全**：Sequelize 查询请始终使用 `where` 绑定值，避免用 `sequelize.literal` / 字符串拼接引入用户输入，防止 SQL 注入。

## License

ISC