# nextcode

用游戏手柄操作 [Claude Code](https://claude.com/claude-code)。macOS 原生，Xbox / DualShock 4 / DualSense / Switch Pro 全支持。

躺在沙发上，用手柄向 Claude Code 发指令、跑技能、管理会话。

## 功能

- **语义化键位**：A=回车、B=Esc、方向键导航……为 Claude Code 交互定制的完整映射
- **双技能轮盘**：长按 LT / RT 弹出 8 格径向菜单，右摇杆选格、松开执行 slash 命令
- **技能自动装配**：扫描本机全部 Claude Code 技能，按使用频率一键填充轮盘
- **短按/长按双功能**：同一扳机短按发原键、长按呼出轮盘
- **字符串宏**：一键输入整条 slash 命令并回车
- **目标锁定**：只对终端/编辑器白名单生效，绝不误伤其它 app（可视化配置）
- **按住自动重复**：像真键盘一样，越按越快
- **换手柄无痛迁移**：Xbox ⇄ DS4 ⇄ DualSense ⇄ Switch Pro 语义级键位继承
- **按键 toast**：每次触发屏幕角落即时反馈
- **图形说明书**：从当前映射自动生成键位图

## 安装

1. 到 [Releases](../../releases) 下载最新 `nextcode.app.zip`
2. 解压，把 `nextcode.app` 拖进 `/Applications`
3. 首次打开：**右键 → 打开**（本 app 自签名、未经 Apple 公证），或执行
   `xattr -dr com.apple.quarantine /Applications/nextcode.app`
4. 按 app 内引导授权：系统设置 → 隐私与安全性 → **辅助功能** 和 **输入监控** 勾选 nextcode
5. 蓝牙连接手柄，把 nextcode 切到后台（前台=配置模式），开始使用

系统要求：macOS 13+，Apple Silicon / Intel 通用二进制。

## 说明

本仓库仅分发编译产物（免费使用），源码不公开。问题与建议请开 [Issue](../../issues)。

## 致谢与许可

基于 [Enjoyable](https://yukkurigames.com/enjoyable/)（© 2013 Joe Wreschnig）与 Enjoy（© 2009 Yifeng Huang, Sam McCall）二次开发，上游以 MIT 条款授权：

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in
> all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
> THE SOFTWARE.
