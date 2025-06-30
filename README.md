# x-easypdf-fop

## 说明
此为fop模块，包含fop相关功能

---

## 项目主页
https://x-easypdf.cn

---

## Dromara 成员项目

<p align="center">
  <a href="https://gitee.com/dromara/TLog" target="_blank">
    <img src="https://oss.dev33.cn/sa-token/link/tlog.png" title="轻量级分布式日志记录框架" width="15%" />
  </a>
  <a href="https://sa-token.dev33.cn/" target="_blank">
    <img src="https://oss.dev33.cn/sa-token/link/sa-token.png" title="一个轻量级 java 权限认证框架，让鉴权变得简单、优雅！" width="15%" />
  </a>
  <a href="https://gitee.com/dromara/hmily" target="_blank">
    <img src="https://oss.dev33.cn/sa-token/link/hmily.png" title="高性能一站式分布式事务解决方案。" width="15%" />
  </a>
  <a href="https://gitee.com/dromara/Raincat" target="_blank">
    <img src="https://oss.dev33.cn/sa-token/link/raincat.png" title="强一致性分布式事务解决方案。" width="15%" />
  </a>
</p>

<p align="center">
  <a href="https://gitee.com/dromara/myth" target="_blank">
    <img src="https://oss.dev33.cn/sa-token/link/myth.png" title="可靠消息分布式事务解决方案。" width="15%" />
  </a>
  <a href="https://cubic.jiagoujishu.com/" target="_blank">
    <img src="https://oss.dev33.cn/sa-token/link/cubic.png" title="基于DDD领域驱动设计的轻量级架构解决方案" width="15%" />
  </a>
  <a href="https://dynamictp.cn/" target="_blank">
    <img src="https://oss.dev33.cn/sa-token/link/dynamic-tp.png" title="基于配置中心的轻量级动态可监控线程池" width="15%" />
  </a>
  <a href="https://www.x-easypdf.cn" target="_blank">
    <img src="https://oss.dev33.cn/sa-token/link/x-easypdf.png" title="一个用搭积木的方式构建pdf的框架（基于pdfbox）" width="15%" />
  </a>
</p>

<p align="center">
  为往圣继绝学，一个人或许能走的更快，但一群人会走的更远。
</p>

## 安装教程
```cmd
mvn clean install
```

## 快速体验
### 1. 添加依赖
```xml
<dependency>
    <groupId>org.dromara.pdf</groupId>
    <artifactId>x-easypdf-fop</artifactId>
    <version>最新版本</version>
</dependency>
```

### 2. 创建PDF
```java
// 创建文档
Document document = new Document();
// 创建页面
Page page = new Page(document);
page.addBodyComponent(new Text("Hello World!").setFontSize(20));
document.appendPage(page);

// 保存文档
document.save("output.pdf");
```

## 项目特性
- **简单易用**：提供简洁的API，快速生成PDF文档
- **功能丰富**：支持文本、表格、图片、条形码等多种组件
- **灵活布局**：支持页面布局、水印、页眉页脚等高级功能
- **跨平台**：基于FOP，支持多种操作系统和环境

## 当前版本
`最新版本`

## 使用环境
- Java 8+
- Maven 3.0+

## 项目概述
x-easypdf-fop 是一个基于 Apache FOP 的 PDF 生成库，提供简单易用的 API 来创建和操作 PDF 文档。该项目旨在简化 PDF 文档的生成过程，同时提供丰富的功能和灵活的布局选项。

## Maven坐标
```xml
<dependency>
    <groupId>org.dromara.pdf</groupId>
    <artifactId>x-easypdf-fop</artifactId>
    <version>最新版本</version>
</dependency>
```

## 更新说明
请查看 [CHANGELOG.md](CHANGELOG.md)

## Dromara 成员项目
更多 Dromara 项目信息，请访问 [Dromara 项目页面](https://dromara.org/zh/projects/)