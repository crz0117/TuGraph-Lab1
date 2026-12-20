# 区块链与数字货币实验一：TuGraph 的 BitcoinOTC 信任网络建模与查询

## 1. 实验目的与数据准备

本实验用图数据库回答两个问题。用户 6 如何评价用户 2？哪些用户收到的正向评分最多？

图数据库用顶点表示实体，用边表示实体间的联系，点和边都可以带属性。TuGraph 是蚂蚁集团和清华大学共同研发的图数据库，支持属性图建模和 Cypher 查询。Cypher 是一种声明式图查询语言，用圆括号表示节点、方括号表示关系，用箭头标明方向。用有向边表示评分，可以区分“我给别人打分”和“别人给我打分”。统计用户收到的评价时，应沿指向该用户的边计数。

数据来自 [Stanford SNAP 的 BitcoinOTC 信任网络](https://snap.stanford.edu/data/soc-sign-bitcoin-otc.html)。原始文件每行依次记录评分人、被评分人、评分和以秒为单位的 Unix 时间戳。评分范围为 −10 至 +10，负分表示不信任，正分表示信任。每条边代表一条评价，不能据此推断转账金额。

将评分人和被评分人两列合并去重，得到包含 5,881 个用户的点表 `members.csv`。保留所有 35,592 条评分记录及原始小数时间戳，添加字段名，得到边表 `ratings.csv`。例如，原始首行 `6,2,4,1289241911.72836` 表示用户 6 给用户 2 打了 4 分。这条记录可以用来核对导入方向。

## 2. 启动 TuGraph 并登录

### 2.1 下载镜像

本实验使用 Windows x64（AMD Ryzen 7 7730U）、WSL 2、Docker Desktop 和 TuGraph 4.5.2。首次启动 Docker Desktop 时提示缺少 WSL，安装 WSL 后重新打开 Docker Desktop，成功进入主界面。左下角显示 `Engine running` 后，我在命令提示符中下载 TuGraph 镜像。课件示例中的 Ubuntu 18.04 镜像标签返回了 `not found`，因此本次实验改用 TuGraph 4.5.2 的 CentOS 7 运行镜像。

```bat
docker pull tugraph/tugraph-runtime-centos7:4.5.2
```

首次下载时连接超时。重新执行命令后，各层均显示 `Pull complete`，最后出现 `Downloaded newer image`，确认镜像下载完成。

### 2.2 创建容器

```bat
docker run -d --name tugraph-lab1 -p 127.0.0.1:7070:7070 -p 127.0.0.1:7687:7687 -v tugraph_lab1_data:/var/lib/lgraph/data tugraph/tugraph-runtime-centos7:4.5.2
```

容器名为 `tugraph-lab1`。端口 7070 用于访问网页，7687 用于 Bolt 数据库连接，两个端口都只允许本机访问。数据保存在 Docker 卷 `tugraph_lab1_data` 中。以后若容器已停止，运行 `docker start tugraph-lab1` 即可再次启动。

### 2.3 登录图项目首页

我在浏览器中打开 [TuGraph Browser](http://localhost:7070)，使用管理员账号登录。首页右上角显示 `admin`，项目区出现默认图 `default` 和“新建图项目”入口，确认登录成功。

![TuGraph 登录后的图项目首页，显示默认图和新建图项目入口](images/01-login.webp)

*图 1　TuGraph 登录成功后的图项目首页*

## 3. 图建模与数据导入

### 3.1 图模型

新建空白图项目 `BitcoinOTC`，进入“图构建”添加点和边。模型为 `(:Member)-[:RATES]->(:Member)`。评分人和被评分人都属于同一种用户，同一用户可以同时扮演两种角色。

| 对象       | 属性    | 数据类型   | 含义与约束         |
| -------- | ----- | ------ | ------------- |
| 点 Member | uid   | INT64  | 用户编号，设为主键，非空  |
| 边 RATES  | score | INT32  | 信任评分，非空，保留正负号 |
| 边 RATES  | ts    | DOUBLE | 评分时间，非空，保留小数秒 |

将边的起点和终点类型都设为 `Member`。起点和终点通过用户主键定位，边只需创建 `score` 和 `ts` 两个属性。

![图 2　用户信任评价图模型](images/02-model.webp)

*图 2　信任评价图模型*

### 3.2 导入与核对

进入“数据导入”。两个 CSV 文件均含一行表头，起始行设置为 1（界面从第 0 行开始计数）。先上传 members.csv，选择点标签 Member，将唯一一列映射到 uid，完成节点导入；随后上传 ratings.csv，选择边标签 RATES，按下表设置四列映射。

| 顺序  | 文件          | 标签       | CSV 列与模型的对应关系                                   |
| --- | ----------- | -------- | ----------------------------------------------- |
| 1   | members.csv | 点 Member | uid → uid                                       |
| 2   | ratings.csv | 边 RATES  | src → SRC_ID
dst → DST_ID
score → score
ts → ts |

![图 3　用户节点文件读取成功，等待设置列映射](images/03-node-mapping.webp)

*图 3　用户节点文件读取成功，等待设置列映射*

![图 4　评分关系导入成功](images/04-edge-import.webp)

*图 4　评分关系导入成功*

边表共读取 35,592 条，全部成功插入，数据更新、数据错误和索引冲突均为 0。

在“图查询 → 语句查询”中确认当前图为 `BitcoinOTC`，分两次执行以下语句。

```cypher
MATCH (m:Member) RETURN count(m) AS memberCount
```

```cypher
MATCH (:Member)-[r:RATES]->(:Member) RETURN count(r) AS ratingCount
```

实测用户数为 5,881，评分记录数为 35,592，与原始数据集的统计值完全一致，说明节点和评分关系总量正确。

![图 5　节点总数验证：5881](images/05-nodes-count.webp)

*图 5　节点总数验证：5881*

![图 6　评分关系总数验证：35592](images/06-edges-count.webp)

*图 6　评分关系总数验证：35592*

## 4. Cypher 查询和增删改操作

### 4.1 基础查询：用户 6 给用户 2 打了几分？

```cypher
MATCH (a:Member {uid: 6})-[r:RATES]->(b:Member {uid: 2})
RETURN a.uid AS src, b.uid AS dst, r.score AS score, r.ts AS ts
```

![图 7　基础查询成功：用户 6 对用户 2 的评分](images/07-basic.webp)

*图 7　基础查询成功：用户 6 对用户 2 的评分*

实测结果为 src = 6、dst = 2、score = 4、ts = 1289241911.72836，与原始 CSV 首行完全一致，验证了端点映射方向、评分和小数时间戳的正确性。

### 4.2 复杂查询：收到正向评分最多的十位用户是谁？

```cypher
MATCH (:Member)-[r:RATES]->(b:Member)
WHERE r.score > 0
RETURN b.uid AS userId, count(r) AS positiveCount
ORDER BY positiveCount DESC, userId ASC
LIMIT 10
```

先筛选正分，再按被评分用户分组，统计每人收到的正向评价条数。按条数从高到低排序，条数相同时按用户编号升序排列。这里统计的是评价条数，每条正向评价都计一次。

![图 8　复杂查询成功：收到正向评价最多的 10 名用户](images/08-top10.webp)

*图 8　复杂查询成功：收到正向评价最多的 10 名用户*

实测前十名如下，与原始 CSV 统计结果一致。

| 排名  | 用户编号 | 正向评价数 |
| --- | ---- | ----- |
| 1   | 35   | 535   |
| 2   | 2642 | 411   |
| 3   | 1810 | 270   |
| 4   | 2028 | 234   |
| 5   | 1    | 226   |
| 6   | 905  | 226   |
| 7   | 7    | 216   |
| 8   | 4172 | 211   |
| 9   | 4197 | 203   |
| 10  | 13   | 190   |

其中用户 35 收到 535 条正向评价，数量最多。用户 1 和用户 905 同为 226 条，按用户编号升序排列。较多的正向评价可能反映了用户的活跃程度，也与用户在平台上的声誉相关。评价条数无法直接判断好评率或欺诈风险，若需计算好评率，还应将正向条数除以收到的全部评价条数。

### 4.3 用临时用户演示新增、修改和删除

原始用户编号最大为 6005。为避免改动原始记录，选用 900001 和 900002 作为临时编号。先检查这两个编号是否已被占用，查询执行成功，界面显示 no records，未发现匹配用户。以下每个代码块分别执行一次。

```cypher
MATCH (m:Member)
WHERE m.uid = 900001 OR m.uid = 900002
RETURN count(m) AS testUsers
```

**新增两个测试用户和一条评分边。**

```cypher
CREATE (a:Member {uid: 900001}) RETURN a
```

```cypher
CREATE (b:Member {uid: 900002}) RETURN b
```

```cypher
MATCH (a:Member {uid: 900001}), (b:Member {uid: 900002})
CREATE (a)-[r:RATES {score: 3, ts: 1500000000.0}]->(b)
RETURN r
```

![图 9　创建临时评分关系执行成功](images/09-create.webp)

*图 9　创建临时评分关系执行成功*

执行以下语句验证新增结果。

```cypher
MATCH (a:Member {uid: 900001})-[r:RATES]->(b:Member {uid: 900002})
RETURN a.uid AS src, b.uid AS dst, r.score AS score
```

实测返回用户 900001 指向用户 900002 的 3 分评分，证明新增操作生效。

![图 10　新增结果验证：评分为 3](images/10-created-score.webp)

*图 10　新增结果验证：评分为 3*

**修改测试评分，将 3 分改为 5 分。**

```cypher
MATCH (a:Member {uid: 900001})-[r:RATES]->(b:Member {uid: 900002})
SET r.score = 5
RETURN r.score AS newScore
```

执行结果返回 newScore = 5，说明评分属性修改成功。

![图 11　修改结果验证：评分更新为 5](images/11-update.webp)

*图 11　修改结果验证：评分更新为 5*

**先删除测试边，再删除两个临时用户。**

```cypher
MATCH (a:Member {uid: 900001})-[r:RATES]->(b:Member {uid: 900002})
DELETE r
```

```cypher
MATCH (m:Member)
WHERE m.uid = 900001 OR m.uid = 900002
DELETE m
```

删除临时数据后，重新运行第 3.2 节的两条统计语句，实测用户数恢复为 5,881，评分关系数恢复为 35,592，与实验前一致。

![图 12　删除后节点总数恢复为 5881](images/12-restored-nodes.webp)

*图 12　删除后节点总数恢复为 5881*

![图 13　删除后评分关系总数恢复为 35592](images/13-restored-edges.webp)

*图 13　删除后评分关系总数恢复为 35592*

## 5. 实验总结

将所有评分边反向，用户数和评分条数仍会保持不变，但统计结果会从“收到多少条正向评价”变成“给出多少条正向评价”。因此，除了核对总数，还要用原始文件中方向明确的一行验证起点和终点。

本次实验通过 TuGraph 完成 BitcoinOTC 数据集的有向属性图建模、导入、基础查询、聚合排序查询，以及临时数据的新增、修改和删除。基础查询验证了评分数据与原始记录一致；复杂查询发现用户 35 收到最多的正向评价。实验结束时，节点和关系总数均恢复到原始规模，临时测试数据完成清理。

## 参考资料

1. 《区块链与数字货币》实验一课件，第 11、18–26、28 页。
2. [Stanford SNAP · Bitcoin OTC trust weighted signed network](https://snap.stanford.edu/data/soc-sign-bitcoin-otc.html)
3. S. Kumar 等，Edge Weight Prediction in Weighted Signed Networks，ICDM，2016。
4. S. Kumar 等，REV2: Fraudulent User Prediction in Rating Platforms，WSDM，2018。
5. TuGraph 官方文档，[可视化操作手册](https://tugraph-db.readthedocs.io/zh-cn/latest/4.user-guide/1.tugraph-browser.html)与 [Cypher API](https://tugraph-db.readthedocs.io/zh-cn/v4.5.0/8.query/1.cypher.html)。
