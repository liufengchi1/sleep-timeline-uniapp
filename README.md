# 睡眠时间线组件 - uni-app 版本

这是睡眠时间线组件的 uni-app 版本，可以用于微信小程序、H5 等多个平台。

## 项目结构

```
sleep-timeline-uniapp/
├── pages/
│   └── index/
│       └── index.vue          # 演示页面
├── components/
│   └── sleep-timeline/
│       └── sleep-timeline.vue # 睡眠时间线组件
├── static/                    # 静态资源
├── App.vue                    # 应用配置
├── main.js                    # 入口文件
├── pages.json                 # 页面配置
├── manifest.json              # 应用配置
└── package.json               # 依赖配置
```

## 安装依赖

```bash
npm install
```

## 运行到微信小程序

```bash
npm run dev:mp-weixin
```

然后使用微信开发者工具打开 `dist/dev/mp-weixin` 目录。

## 组件使用

```vue
<template>
  <sleep-timeline
    :segments="segments"
    :start-clock="startClock"
    :height="320"
    :autoplay="true"
    @change="onSegChange"
  />
</template>

<script>
export default {
  data() {
    return {
      startClock: "00:20",
      segments: [
        { start: 0, end: 25, stage: "light" },
        { start: 25, end: 70, stage: "deep" },
        { start: 70, end: 120, stage: "light" },
        { start: 120, end: 180, stage: "rem" },
        { start: 180, end: 210, stage: "light" },
        { start: 210, end: 260, stage: "deep" },
        { start: 260, end: 310, stage: "light" },
        { start: 310, end: 380, stage: "rem" }
      ]
    };
  },
  methods: {
    onSegChange(e) {
      console.log("选中:", e);
    }
  }
};
</script>
```

## Props

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| segments | Array | [] | 睡眠段数据数组，每项包含 { start, end, stage } |
| startClock | String | "00:00" | 开始时间，格式 "HH:mm" |
| height | Number | 320 | 画布高度（单位 px） |
| autoplay | Boolean | true | 是否自动播放入场动画 |

## Events

| 事件名 | 参数 | 说明 |
|--------|------|------|
| change | { index, seg, stageName, startClock, endClock } | 选中睡眠段时触发 |

## Sleep 阶段

- `deep`: 深睡 (#420080)
- `light`: 浅睡 (#8400FF)
- `rem`: 快速眼动 (#C1B1F8)
- `wake`: 清醒 (#DDEFF7)

## 特性

- ✅ Canvas 2D 绘制，性能优越
- ✅ 支持触摸交互
- ✅ 自动入场动画
- ✅ 智能时间标签防重叠
- ✅ 多端支持（微信小程序、H5 等）
