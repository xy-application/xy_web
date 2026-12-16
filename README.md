# 🌐 Web 自动化组件套件 (Web Automation Suite)

[![Plugin Version](https://img.shields.io/badge/version-0.56.0-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Web-cyan.svg)](#)
[![Platform](https://img.shields.io/badge/platform-All-green.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)
[![Discord](https://img.shields.io/discord/832082456727257118?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/g5Fh3FtfGx)

官方原生现代浏览器与网页自动化交互套件。专为高并发 Web RPA 机器人、数据采集、表单批量录入及端到端自动化测试打造。提供免沉重依赖的浏览器启动与接管、全能 DOM 元素智能拾取、Shadow DOM 深度递归穿透定位、CDP Stealth 反爬防护伪装、CDP Network 域接口抓包、全动作 3 秒 Auto-Wait 隐式容错、复合鼠标键盘拟人化动作链 (ActionChains)、统一智能动态显式等待 (`WebWait`)、表格/列表结构化抓取、静默文件上传与下载控制、嵌套 iframe 统一框架切换 (`WebSwitchFrame`)、直接拖拽滑动 (`WebDragDrop`)、直接鼠标悬停 (`WebHover`) 及脚本注入执行等全链路工业级能力。

---

## 📖 简介 (Overview)

`xy_web` 提供工业级浏览器操控标准与低延迟网页交互引擎：
- **浏览器会话与多标签调度**：支持 Chrome、Edge 等主流浏览器实例启动或用户配置目录接管（`WebOpen`），自动注入 CDP Stealth 防检测抹除（`navigator.webdriver`、`plugins`、`languages` 伪装），通过正则或标题关键词实现毫秒级多标签页切换（`WebSwitchTab`），以及全页面/元素级高清截图（`WebScreenshot`）。
- **Shadow DOM 深度递归穿透**：支持 `shadow=` / `pierce=` / `>>>` 前缀策略，跨越 `#shadow-root` 边界无缝定位微前端、Salesforce 与 Web Components 节点。
- **Auto-Wait 自动容错**：元素点击、填值与清空均内置 3 秒/200毫秒自动轮询重试，彻底消除 DOM 渲染与动画延迟引发的报错。
- **静默下载与 Network 抓包**：支撑 CDP `Page.setDownloadBehavior` 无弹窗下载文件，以及 CDP `Network.enable` 与 `get_response_body` 获取 API 响应数据包。
- **高阶手势与动作链 (ActionChains & Direct Gestures)**：提供直接单步悬停（`WebHover`）与拖拽滑块（`WebDragDrop`），以及支持原子批处理复杂手势序列的动作链（`WebActionChains`），支持平滑轨迹与自定义物理微延时，轻松应对复杂网页交互与滑块验证。
- **统一显式等待体系 (Unified Explicit Waits)**：内置统一等待算子（`WebWait`），支持超时控制与轮询检测元素可点击（`Clickable`）、可见性翻转（`Visible`/`Hidden`）、DOM 呈现（`Presence`）、标题变化（`Title`）、页面 Alert 弹窗现身（`Alert`）及 iframe 就绪（`Frame`）。
- **DOM 操作与自动化支持**：支持元素点击、表单提交、文本键入清空、单选复选状态判定（`WebElementSelected`）、属性嗅探提取（`WebElementAttribute`）、会话 Cookie 导出（`WebCookies`）及页面脚本注入执行（`WebExecute`）。

---

## ✨ 核心特性 (Features)

- **原生轻量交互与 CDP Stealth**：直连 CDP WebSocket，零驱动依赖，自动抹除自动化特征避开 Cloudflare 反爬。
- **Shadow DOM 深度穿透**：内置递归 DOM 遍历引擎，原生支持 `shadow=`、`pierce=`、`>>>` 选择器语法。
- **Auto-Wait 隐式容错**：核心交互算子内置 3 秒/200ms 动态轮询机制，抵抗网络抖动与 DOM 延迟。
- **静默上传与下载闭环**：支持上传与 `set_download_path` 静默下载，全流程不产生操作系统弹窗。
- **高信噪比与 AI Agent 友好**：收敛碎片化微动作至 21 个语义清晰的顶层原子能力，消除 LLM 动作推导与槽位提取歧义。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 描述 | 输出类型 |
| :--- | :--- | :--- | :--- |
| `WebOpen` | 打开网页 | 启动或接管浏览器并加载目标 URL，支持 Stealth 防检测与 Profile 目录 | `string` |
| `WebSwitchTab` | 切换标签页 | 根据标题关键词或 URL 规则快速切换当前活跃标签页 | `string` |
| `WebScreenshot` | 网页截图 | 截取整页视口或指定 DOM 元素的画面存为图像 | `Image` |
| `WebCookies` | 获取 Cookies | 提取当前网页会话的 Cookie 信息（JSON / Raw / Header） | `string` |
| `WebExecute` | 执行 JS 脚本 | 在网页上下文中执行自定义 JavaScript 脚本并捕获返回值 | `string` |
| `WebGetElement` | 获取网页元素 | 通过 CSS / XPath / ID / Shadow DOM / Text 智能选择器定位元素 | `string` |
| `WebElementClick` | 点击网页元素 | 触发指定网页元素的点击交互 (支持 3s Auto-Wait 自动重试) | `string` |
| `WebElementSendText` | 网页元素输入文本 | 向输入框/文本域填入给定的文本内容 (支持 3s Auto-Wait 自动重试与清空前缀) | `string` |
| `WebElementClear` | 清空输入框 | 清除指定输入控件中的已有文字内容 (支持 3s Auto-Wait 自动重试) | `string` |
| `WebElementSendKey` | 发送按键 | 向指定元素发送特殊功能按键（如 Enter、Tab、Escape） | `string` |
| `WebElementSubmit` | 提交表单 | 触发目标表单或输入控件的 Submit 动作 | `string` |
| `WebElementAttribute` | 获取元素属性 | 提取 DOM 节点的指定属性值（如 href, src, innerText, value） | `string` |
| `WebElementSelected` | 元素是否选中 | 判定 Radio 单选框或 Checkbox 复选框当前的选中状态 | `string` |
| `WebExtractTable` | 提取表格数据 | 自动识别解析网页表格或列表为结构化数据矩阵 | `string` |
| `WebUploadFile` | 静默上传文件 | 静默上传本地文件至网页上传控件，无需触发系统文件选择弹窗 | `string` |
| `WebHandleDialog` | 处理网页弹窗 | 自动响应并确认/取消页面 Alert、Confirm、Prompt 对话框 | `string` |
| `WebWait` | 等待网页条件 | 统一等待网页元素就绪、状态变更、标题匹配或系统弹窗出现 | `string` |
| `WebSwitchFrame` | 切换网页框架 | 切换操作上下文至指定的 iframe 子框架或返回顶层主文档 | `string` |
| `WebDragDrop` | 网页拖拽/滑块 | 拖拽网页元素到目标位置或按指定的水平/垂直像素偏移量滑动 | `string` |
| `WebHover` | 鼠标悬停 | 将鼠标指针悬停在指定网页元素上方，触发浮层菜单或下拉提示 | `string` |
| `WebActionChains` | 批量执行动作链 | 以批处理方式原子顺序执行复杂的鼠标与键盘连续动作步骤 | `string` |

---

## 📦 插件清单定义 (Manifest Reference)

```json
{
  "plugin_id": "xy_web",
  "name": "网页与浏览器自动化 (Web Automation)",
  "version": "0.52.0",
  "group": "Web",
  "group_icon": "🌐",
  "description": "提供自动打开 Chrome/Edge 浏览器、点击网页元素、自动填写表单、提取网页表格、处理弹窗与多标签页管理等功能",
  "actions": [...]
}
```

---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。
