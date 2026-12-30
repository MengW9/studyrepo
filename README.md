# studyrepo

Java 学习、算法练习与常用文档/自动化工具代码备份仓库（Maven 项目 `algorithm_demo`）。

## 主要依赖

- 文档处理：Apache POI（`poi`、`poi-ooxml`、`poi-scratchpad`）、PDFBox
- 中文 NLP / 拼音：HanLP、`pinyin4j`
- 浏览器自动化：Selenium（`selenium-java`、`selenium-chrome-driver`）
- JSON 与工具：Gson、Fastjson、Lombok
- 数据库：MySQL（`mysql-connector-java`）

## 目录结构

```text
.
├── pom.xml                # Maven 依赖管理
├── db/test.db             # SQLite 测试数据文件
└── src/main/              # 学习与工具示例源码
```

## 构建

```bash
mvn clean compile
```
