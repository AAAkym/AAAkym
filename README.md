<p align="center">
  <img src="./assets/profile-banner.svg" alt="AAAkym 项目作品集：AI 应用、交互原型与数字展览" width="100%">
</p>

# 你好，我是 AAAkym

我做 **AI 应用、3D 交互和数字展览**。我喜欢把一个想法做成能点开、能操作、能复查的原型：如果 AI 引用了文档，就能回到原文；如果数据是模拟的，就把假设和口径写清楚。

[精选项目](#精选项目) · [技术栈](#技术栈) · [我的开发习惯](#我的开发习惯)

> **第一次来？** 想看能直接下载的作品，从[烟囱之下的离线演示](https://github.com/AAAkym/jinshui111/tree/main/deliverables)开始；想看代码怎样核对 AI 的结论，可以直接看[变更智达的引文校验测试](https://github.com/AAAkym/weihua/blob/33bdd47c1e7dbca5377679250d4ec67725564c0d/prototype/_qa/document-citation-guard-test.mjs)。

## 精选项目

### [变更智达](https://github.com/AAAkym/weihua) · AI 文档核对

当 AI 说「PDF 里写了这句话」，先查原文再决定这条建议能不能用。我提交了公开演示原型，用 **3 份虚构通知单**走通原文核对、班组建议和人工审核。演示不连接生产系统，也不会真的下发任务。

[我的原型提交](https://github.com/AAAkym/weihua/commit/33bdd47c1e7dbca5377679250d4ec67725564c0d) · [引文校验测试](https://github.com/AAAkym/weihua/blob/33bdd47c1e7dbca5377679250d4ec67725564c0d/prototype/_qa/document-citation-guard-test.mjs)

### [烟囱之下·动线新生](https://github.com/AAAkym/jinshui111) · 3D 商圈仿真

以郑州记忆·1952 油化厂创意园为场景，团队把模拟排队、步行路线、分流与核销做成一条可操作的演示。我负责打包离线 HTML 和参赛材料，优化版演示视频由队友补传。仓库中的客流和经营指标是仿真结果。

[离线演示与交付材料](https://github.com/AAAkym/jinshui111/tree/main/deliverables) · [我的打包提交](https://github.com/AAAkym/jinshui111/commit/c95810d408b2dc82634dc9cacc14025e525c90dc) · [模拟口径](https://github.com/AAAkym/jinshui111/blob/main/deliverables/02-模拟数据说明.md)

### [智教星](https://github.com/AAAkym/zhijiaoxing/blob/master/README.md) · AI 教学工作台

从学生画像出发，把课程资料、语义检索、知识图谱和资源生成放进一个工作台。我的公开仓库收录了前后端、部署脚本与实施文档，方便从代码回查设计。

[系统与功能介绍](https://github.com/AAAkym/zhijiaoxing/blob/master/README.md) · [技术文档](https://github.com/AAAkym/zhijiaoxing/tree/master/docs)

### [聚光 FocusIn](https://github.com/PUP-Skyer/Focusin) · 消息聚合与检索

消息太多时，先把该处理的几条找出来，再给出可回看的来源。我为团队提交了结构化分诊、会话摘要、全文与向量混合检索，以及 PDF、Word、Excel 解析。链接指向我的代码版本，不代表相同功能已进入比赛提交版或线上版。

[我的 AI 升级提交](https://github.com/PUP-Skyer/Focusin/commit/804e5aa4eebf1ed5eda55cc78e69c5d53e3719fc) · [对应测试](https://github.com/PUP-Skyer/Focusin/blob/804e5aa4eebf1ed5eda55cc78e69c5d53e3719fc/backend/tests/test_ai_upgrade.py)

### [拾物馆](https://github.com/kumu314/Museum-of-Old-Objects-and-Memories) · 数字展览

用户把照片、语音和旧物故事整理成展品，自己决定哪些内容可以发布。我参与了自助开馆、分页工作台、探索和回忆录演示；动态 3D 查看器由队友负责。完整自助流程与真机验收进度见团队文档。

[工作台 PR](https://github.com/kumu314/Museum-of-Old-Objects-and-Memories/pull/9) · [探索与回忆录 PR](https://github.com/kumu314/Museum-of-Old-Objects-and-Memories/pull/23) · [实施状态](https://github.com/kumu314/Museum-of-Old-Objects-and-Memories/blob/main/docs/IMPLEMENTATION_STATUS.md)

## 技术栈

- **AI 与数据**：Python、PDF 文档解析、全文与向量检索、证据校验
- **Web 应用**：TypeScript、React、Next.js、Node.js、Flask
- **3D 与可视化**：Three.js、ECharts、GLB

## 我的开发习惯

1. **让人先跑起来。** 能提供离线 HTML、虚构样例或明确启动步骤，就不把截图当成唯一入口。
2. **把结论连回出处。** 项目说明尽量附上代码、测试或演示，讲清楚是本人贡献还是团队成果。
3. **说清验证到了哪一步。** 模拟数据不写成实地结果，本地原型不写成已上线。

我把「先真跑，再写结论」整理成了 [realtest-daily 实测工作流](https://github.com/AAAkym/realtest-daily)。也可以从 [公开仓库列表](https://github.com/AAAkym?tab=repositories)继续看。
