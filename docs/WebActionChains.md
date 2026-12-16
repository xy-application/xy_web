# 批量执行动作链 (WebActionChains)

以批处理模式按顺序原子执行一系列复杂的鼠标与键盘连续动作步骤，解决多次调用无法维持操作状态的问题。

## 运行参数

* **浏览器驱动 (driver)**
> 活跃的 WebDriver 浏览器驱动或会话引用。
* **动作步骤列表 (steps)**
> 包含顺序动作指令对象的 JSON 数组。支持的动作包括：`move_to`, `click`, `double_click`, `click_and_hold`, `release`, `drag_and_drop`, `send_keys`, `key_down`, `key_up`, `pause`。

## 输出

> 无
