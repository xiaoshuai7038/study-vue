# 启动链路 （白屏首查）

'index.html -> main.ts -> App.vue -> 页面内容'

- 'index.html': 页面只提供 `<div id="app"></div>` 和入口脚本 '/src/main.ts'
- 'main.ts': 'createApp(App).mount('#app')', 把 'App.vue' 挂到 '#app'
- 'App.vue': 根组件，决定页面最终显示结构
- 页面内容：浏览器最终看到的 DOM/样式都来自 'App.vue' 的 template/style

# 排查白屏的顺序

1. 'index.html' 是否有 '#app' 且 'script' 加载成功
2. 'main.ts' 是否成功导入并执行 'App.vue' 挂载
3. 'App.vue' 是否有编译/运行报错
4. 根组件输出是否为空或被 CSS 隐藏

**白屏定位原则**：先确认链路4个节点都存在且无异常，在查控制台报错和网络404