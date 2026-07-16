# jp-reader

日语沉浸式阅读器 · Windows 桌面客户端

**读时不打断、生词只标记、统一制卡、再遇自动高亮。**

## 下载

从 [Releases](https://github.com/hinaoing/jp-reader-client/releases) 下载最新的 `jp-reader-setup-*.exe`,双击安装(按用户安装,无需管理员权限)。

> 首次运行时 Windows SmartScreen 可能提示"未知发布者"——这是因为安装包没有代码签名证书,点「更多信息 → 仍要运行」即可。

## 功能

- **导入即读**:粘贴或导入日语文本,自动分词;点任意词弹出词典卡片
- **词汇状态**:新词/学习中/眼熟/已掌握/忽略,再次遇到自动按状态高亮;JLPT 词表批量预标记
- **语法层**:611 条 N3~N1 语法点自动画虚线,点击查看解说
- **惯用句层**:自动识别文中的惯用句/谚语(目がない、朝飯前…),点线标注
- **中英双语**:界面、词典释义、语法解说一键切换中文/英文
- **制卡**:一键收集例句卡,导出 Anki TSV 或经 AnkiConnect 直推
- **预置文章**:内置六篇青空文库公版名作(ごん狐、蜘蛛の糸、走れメロス、注文の多い料理店、羅生門、山月記),装好即读
- **本地优先**:你导入的文章与全部学习数据只存在本机,不上传任何服务器

## 系统要求

Windows 10 / 11(64 位),需要系统自带的 WebView2 运行时(Win11 默认已装)。

## 数据来源与致谢

- 词典释义:[JMdict](https://www.edrdg.org/jmdict/j_jmdict.html) © EDRDG,依 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 授权使用;JSON 转换来自 [jmdict-simplified](https://github.com/scriptin/jmdict-simplified)。应用内置的词典数据(含中文释义)同样以 CC BY-SA 4.0 提供。
- 分词:[SudachiPy](https://github.com/WorksApplications/sudachi.rs) 与 SudachiDict(Works Applications,Apache License 2.0)
- JLPT 参考词表:[elzup/jlpt-word-list](https://github.com/elzup/jlpt-word-list)(社区整理,仅用于预标记)
- 预置示例文章收录自 [青空文庫](https://www.aozora.gr.jp/)(著作权已消灭的公版作品,底本与输入者注记保留于各篇文末)
- 语法点选目参考多个公开 JLPT 语法整理;解说由本项目编写

## 反馈

问题与建议请开 [Issue](https://github.com/hinaoing/jp-reader-client/issues)。
