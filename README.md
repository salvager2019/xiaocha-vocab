# 小茶千词斩图文单词卡

安卓英语单词卡 App，词典式图文卡片，手机上滑动学习。

## 功能

- 1000 词：日常 414 / 新闻 261 / 雅思 325，释义与例句均为原创
- 词典式图文卡：音标、词性、中文释义、英文例句
- 发音朗读
- 翻卡自测、收藏、已掌握标记
- 小测验
- 错词本：小测验答错自动收录，专项复习答对移出，可手动删除/清空

## 下载

到本仓库 Releases 下载 APK，侧载安装时允许未知来源即可。Android 8.0+。

## 构建

Capacitor 工程。需要 Node.js、JDK 17+、Android SDK。

```bash
npm install
npx cap sync android
cd android && ./gradlew assembleDebug
```

`www/index.html` 是应用主体（数据与界面都在里面）。签名 keystore 自行生成，不要提交到仓库。

## 许可证

MIT。单词释义与例句为原创内容。

---

版权所有 © 小茶软件说
