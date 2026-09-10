# 口韵 — 非遗口技声音博物馆

## 项目结构

```
├── index.html      # 主页面（手机版）
├── audio/          # 声音档案（真实录音）
├── assets/         # 其他资源文件
└── README.md       # 本文件
```

## 声音档案

共 10 段录音，按 3 个类别分组：

| 类别 | 声音 | 文件 | 时长 |
|------|------|------|------|
| 飞禽 | 画眉 | `audio/huamei.mp3` | 0:14 |
| 飞禽 | 杜鹃 | `audio/dujuan.mp3` | 0:06 |
| 飞禽 | 喜鹊 | `audio/xique.mp3` | 0:06 |
| 飞禽 | 百灵 | `audio/bailing.mp3` | 0:07 |
| 飞禽 | 麻雀闹林 | `audio/maque.mp3` | 0:12 |
| 飞禽 | 水鸟飞过 | `audio/shuiniao.mp3` | 0:06 |
| 家畜 | 马嘶 | `audio/masi.mp3` | 0:07 |
| 家畜 | 奔马 | `audio/benma.mp3` | 0:07 |
| 自然 | 风 | `audio/feng.mp3` | 0:12 |
| 自然 | 水 | `audio/shui.mp3` | 0:16 |

所有录音已统一响度（约 -18 LUFS）并转为 192 kbps MP3，音量大小基本一致，切换时不会忽大忽小。

## 使用方法

1. **预览**：直接用浏览器打开 `index.html` 即可（无需服务器）
2. **上线**：把整个文件夹上传到 GitHub Pages / 任意静态托管即可
3. **点按卡片**播放，进度条可点击或拖动跳转，底部播放条可暂停、调音量和定时关闭

## 常用改动

**换掉某一段声音**：把新录音放进 `audio/` 覆盖同名文件，无需改代码。

**新增一段声音**：在 `index.html` 的 `SOUNDS` 数组里复制一条，改这几个字段——

```js
{
  id: 'newid',                 // 唯一标识，不能重复
  title: '显示名称',
  sub: '分类 · 小标签',
  icon: '🐦',                  // 任意 emoji
  color: 'gold',               // gold/jade/teal/red/brown/purple/pink/blue/orange
  cat: '飞禽',                 // 必须是 CATEGORIES 里已有的分类
  desc: '一句话介绍',
  audio: 'audio/newid.mp3',
  duration: '0:10',
  freq: [1000, 2000]           // 仅作占位音效回退时用
}
```

若要新增分类，同时把分类名加进 `CATEGORIES` 数组。

## 功能

- 10 段真实录音，按类别筛选（全部 / 飞禽 / 家畜 / 自然）
- 循环播放，循环接缝处自动淡入淡出，长时间聆听不刺耳
- 收藏（保存在浏览器本地）
- 定时关闭（15 / 30 / 60 / 90 / 120 分钟）
- 音量控制、进度拖动
- 非遗文化科普内容
- 录音缺失时自动回退到合成音效，页面不会哑掉

## 自定义

颜色、字体、文案均可直接在 `index.html` 的 `:root` CSS 变量和 `SOUNDS` 数据数组中修改。
站点标题、hero 文案在 HTML 顶部的 `<title>`、`<meta name="description">` 和 `.hero` 区块里。
