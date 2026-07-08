# 口韵 — 非遗口技声音博物馆

## 项目结构

```
D:\空\
├── index.html      # 主页面（手机版）
├── audio/          # 放入你的口技录音（.mp3）
├── assets/         # 其他资源文件
└── README.md       # 本文件
```

## 使用方法

1. **部署**：直接用浏览器打开 `index.html` 即可预览
2. **添加录音**：将你录制好的口技音频（MP3格式）放入 `audio/` 文件夹
3. **配置音频路径**：在 `index.html` 中搜索 `audio: 'audio/xxx.mp3'`，将文件名改为你的录音文件名

## 占位音效

现在点击播放会产生合成的占位音效（模拟不同频率的声音），让你先体验完整功能。
放入真实录音后，占位音效会被自动替换。

## 预设录音文件名对应

| 类别 | ID | 建议文件名 |
|------|-----|-----------|
| 百鸟朝凤 | birds | birds.mp3 |
| 金鸡报晓 | rooster | rooster.mp3 |
| 犬吠深巷 | dog | dog.mp3 |
| 万马奔腾 | horse | horse.mp3 |
| 山林之韵 | mountain | mountain.mp3 |
| 风雷交加 | thunder | thunder.mp3 |
| 市井繁华 | market | market.mp3 |
| 人间烟火 | kitchen | kitchen.mp3 |
| 金戈铁马 | battle | battle.mp3 |
| 晨钟暮鼓 | temple | temple.mp3 |
| 梨园风华 | opera | opera.mp3 |
| 弦外之音 | instrument | instrument.mp3 |
| 婴啼童笑 | baby | baby.mp3 |
| 花好月圆 | wedding | wedding.mp3 |

## 功能

- 14种口技声音分类播放
- 按类别筛选（飞禽、家畜、自然、生活、场景、艺术）
- 收藏功能（本地保存）
- 定时关闭（15/30/60/90/120分钟）
- 音量控制
- 非遗文化科普内容

## 自定义

所有颜色、字体、文案均可直接在 `index.html` 的 `:root` CSS变量和 `SOUNDS` 数据数组中修改。
