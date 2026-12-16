---
title: Markdown提示语法
published: 2026-12-16
description: 使用Shirone的M3E标准的Markdown容器表示提示、警告和可选细节。
tags: [演示, Markdown, 提示, Shirone]
category: 教程
lang: zh
draft: false
---

提示信息与正文区分开来，同时又不影响文章的阅读流畅性。所有表单都在服务端渲染并使用同样的紧凑型M3E组件。

## 语法变体

```
::: note 自定义标题
空格后可以加入自定义标题，同时与引用语法保持兼容性。
:::
```

::: note 自定义标题
空格后可以加入自定义标题，同时与引用语法保持兼容性。
:::

---

```
:::info
使用信息块提供中立的背景信息，帮助读者理解周围的内容。
:::
```
:::info
使用信息块提供中立的背景信息，帮助读者理解周围的内容。
:::

---

```
:::tip[Existing **label** syntax]
原始的括号标签仍然可用，而且可以包含行内Markdown强调。
:::
```
:::tip[Existing **label** syntax]
原始的括号标签仍然可用，而且可以包含行内Markdown强调。
:::

---

```
> [!IMPORTANT]
> GitHub提示语法会进入同一个渲染流程，所以现有文章视觉效果是一致的。
```
> [!IMPORTANT]
> GitHub提示语法会进入同一个渲染流程，所以现有文章视觉效果是一致的。

---

```
:::warning
在运行生产环境构建之前记得检查环境变量。
:::
```
:::warning
在运行生产环境构建之前记得检查环境变量。
:::

---

```
:::caution
不要发布带有凭据、本地设置以及私钥的示例。
:::
```
:::caution
不要发布带有凭据、本地设置以及私钥的示例。
:::

## 可选信息

````
::: details 查看完整命令
该技术采用原生浏览器主义，无需客户端JavaScript脚本即可通过键盘访问。

```powershell
npx.cmd astro check
pnpm.cmd build
```

- 初始状态为关闭。
- 长代码可以在其代码块内滚动。
- 在狭窄屏幕中窗口保持在文章长度以内。
:::
````
::: details 查看完整命令
该技术采用原生浏览器主义，无需客户端JavaScript脚本即可通过键盘访问。

```powershell
npx.cmd astro check
pnpm.cmd build
```

- 初始状态为关闭。
- 长代码可以在其代码块内滚动。
- 在狭窄屏幕中窗口保持在文章长度以内。
:::

## 作者语法

```markdown
:::note[现有标题语法]
内容
:::
```
:::note[现有标题语法]
内容
:::

---

```
::: warning Plume兼容的标题语法
内容
:::
```
::: warning Plume兼容的标题语法
内容
:::

---

```
> [!TIP]
> GitHub提示语法
```
> [!TIP]
> GitHub提示语法

---

```
::: details 可选内容
在读者打开之前隐藏。
:::
```
::: details 可选内容
在读者打开之前隐藏。
:::
