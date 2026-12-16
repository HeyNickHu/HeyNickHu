<p align="center">
  <img width="1440" src="https://raw.githubusercontent.com/HeyNickHu/HeyNickHu/profile-banner/banner.svg" alt="Hey, I'm Nick Hu · Developer &amp; Maker">
</p>

你好，我是 **Nick Hu**。我做些能省几步操作的小工具，分享开源软件，也在探索怎么把 AI 用进日常工作。

### <img src="https://raw.githubusercontent.com/HeyNickHu/clickdoc/main/src/clickdoc/reviewer/app.png" width="25" alt=""> [clickdoc](https://github.com/HeyNickHu/clickdoc) · 把点击变成图文教程

我做了一个能边操作边截图的小工具。比如在看板上创建任务，点三次就能得到三张标好位置和序号的截图。补几句说明，就可以把教程发给同事。录制和编辑都在本机完成。

[**查看项目**](https://github.com/HeyNickHu/clickdoc)　·　[30 秒演示](https://github.com/HeyNickHu/clickdoc/blob/main/docs/walkthrough.gif)　·　[下载示例 PDF](https://github.com/HeyNickHu/clickdoc/releases/download/v0.5.0/clickdoc-example.pdf)　·　[安装 Mac 版](https://github.com/HeyNickHu/clickdoc#安装-mac-版)

## 💻 Tech Stack

<p align="center">
  <img src="./assets/stack/backend.svg" height="48" alt="Java · Spring · Maven · MySQL · Redis" title="Java · Spring · Maven · MySQL · Redis">
  <img src="./assets/stack/languages.svg" height="48" alt="Python · JavaScript · Git · GitHub · Docker" title="Python · JavaScript · Git · GitHub · Docker">
  <img src="./assets/stack/workspace.svg" height="48" alt="IntelliJ IDEA · VS Code · GitHub Actions · Obsidian · Markdown" title="IntelliJ IDEA · VS Code · GitHub Actions · Obsidian · Markdown">
</p>

<p align="center">
  <img src="./assets/stack/spring.svg" height="28" alt="Spring Boot · Spring MVC" title="Spring Boot · Spring MVC">
  <img src="./assets/stack/data.svg" height="28" alt="MyBatis · Neo4j" title="MyBatis · Neo4j"><br>
  <img src="./assets/stack/assistants.svg" height="28" alt="Codex · Claude Code" title="Codex · Claude Code">
  <img src="./assets/stack/ai-tools.svg" height="28" alt="Cursor · MCP" title="Cursor · MCP"><br>
  <img src="./assets/stack/ai.svg" height="28" alt="LLM · RAG · AI Agent" title="LLM · RAG · AI Agent">
</p>

### <img src="./assets/linekit.svg" width="25" alt=""> LineKit · 离线文本整理

把几份文档里的链接粘到一起，每行一条。LineKit 会按原顺序去重、去空行，还能把结果转成 Markdown 列表或 JSON 数组。

[**下载 LineKit**](https://github.com/HeyNickHu/HeyNickHu/raw/refs/heads/main/LineKit.zip)　·　[查看源码](./LineKit.html)　·　解压后用浏览器打开，无需联网。

### <img src="./assets/toolbox.svg" width="25" alt=""> 开源工具箱

#### <img src="./assets/plane.svg" width="22" alt=""> 文件与影音

- **[LocalSend](https://github.com/localsend/localsend)**　把手机里的原图传到电脑，只需连上同一个局域网。
- **[PDFsam Basic](https://github.com/torakiki/pdfsam)**　从几份 PDF 里各抽几页，合成一份阅读材料。
- **[HandBrake](https://github.com/HandBrake/HandBrake)**　录屏文件太大时，调低分辨率再转成 MP4。

#### <img src="./assets/pencil.svg" width="22" alt=""> 笔记与图解

- **[Joplin](https://github.com/laurent22/joplin)**　在手机上记下灵感，同步到电脑后用 Markdown 继续写。
- **[Excalidraw](https://github.com/excalidraw/excalidraw)**　用手绘草图讲清一次请求经过了哪些服务。
- **[Markmap](https://github.com/markmap/markmap)**　把 Markdown 的标题和列表变成可折叠的思维导图。

#### <img src="./assets/model.svg" width="22" alt=""> AI 与资料整理

- **[Buzz](https://github.com/chidiwilliams/buzz)**　在本机把一段采访录音转成文字稿。
- **[Ollama](https://github.com/ollama/ollama)**　在电脑上运行大模型，试着给长文提炼出分层提纲。
- **[AnythingLLM](https://github.com/Mintplex-Labs/anything-llm)**　把项目文档放进工作区，围绕这些资料提问。

#### <img src="./assets/terminal.svg" width="22" alt=""> 开发与调试

- **[Bruno](https://github.com/usebruno/bruno)**　把常用的 API 请求存成集合，改完接口就能复测。
- **[DBeaver Community](https://github.com/dbeaver/dbeaver)**　查看表结构，写 SQL 核对接口返回的数据。
- **[DevToys](https://github.com/DevToys-app/DevToys)**　把挤成一行的 JSON 排版，或转成 YAML。

<details>
<summary><strong>组合用法 · 把一段录音变成思维导图</strong></summary>

1. 在 **Buzz** 里转写录音，对照原音核对人名、数字和专有名词。
2. 在 **Ollama** 中选一个本地模型，把下面的提示词和转写稿一起发给它。
3. 核对提纲后，把适合公开的内容粘进 [Markmap 在线编辑器](https://markmap.js.org/editor)，折叠细节看全貌，展开分支查要点。

```text
把下面的转写稿整理成 Markdown 提纲。
用一个一级标题概括主题，用二级标题区分讨论的问题。
每个问题下用短列表写结论和依据。
没说清的内容标为「待确认」，不要自行补全。
只输出提纲，不要加代码围栏。
```

</details>

### <img src="./assets/pad.svg" width="25" alt=""> 工作台彩蛋

<details>
<summary><strong>玩一道像素谜题 · 最后一罐猫粮</strong></summary>

![23:59 · 橘猫和小黑在末班车站台，售货机里只剩一罐猫粮](./assets/platform.svg)

橘猫和小黑同时按下购买键，售货机里只剩一罐猫粮。**怎么让服务器只卖出一罐？** 点开一个选项看看结局。

<details>
<summary><strong>A</strong>　先查库存，看到有货就扣一罐</summary>

**两张小票，一罐猫粮。** 两个请求可能都在扣减前读到库存为 1，随后各扣一次，库存就变成了 −1。再试一次吧。

</details>

<details>
<summary><strong>B</strong>　把「还有货」写进扣库存的条件里</summary>

**过关！** 橘猫和小黑决定分着吃。

<p align="center"><img width="500" src="./assets/clear.svg" alt="通关 · 橘猫和小黑各分到半罐猫粮"></p>

用 MySQL 的 InnoDB 表，给每种商品一个唯一的 ID。让数据库在同一条语句里检查库存并扣减。

```sql
UPDATE inventory
SET stock = stock - 1
WHERE id = 42 AND stock > 0;
```

第一笔扣减提交后，库存变成 0。第二笔再检查时，条件已经不成立。程序只给更新了 1 行且提交成功的请求出货。

</details>

<details>
<summary><strong>C</strong>　给每只猫限购一罐</summary>

**两只猫都没超限，售货机却可能超卖。** 限购能拦住同一只猫重复下单，但两只猫用的是不同账号。再试试从库存入手。

</details>

</details>

<details>
<summary><strong>后端练习 · 从入库单到库存更新</strong></summary>

在 [仓库管理练习](https://github.com/HeyNickHu/wms) 里，保存入库单和实际增加库存是两步。可以从 [审核逻辑](https://github.com/HeyNickHu/wms/blob/accd3593c32317770050de4c416a7ed648cfb7be/src/main/java/com/_520it/wms/service/impl/StockIncomeBillServiceImpl.java#L126-L143) 读到 [库存单价的计算](https://github.com/HeyNickHu/wms/blob/accd3593c32317770050de4c416a7ed648cfb7be/src/main/java/com/_520it/wms/service/impl/ProductStockServiceImpl.java#L38-L48)。

</details>
