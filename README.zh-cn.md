[English](./README.md) | **中文**

# 草料二维码 Markdown 内容获取 Skill

用于从草料二维码链接中获取页面的 Markdown 格式内容。

## 功能说明

当用户提供草料二维码的短链接（如 `https://qr61.cn/oZwrwZ/q2wR1WE`）时，本 Skill 会自动识别并获取该链接对应的 Markdown 内容返回给用户。

## 支持的 URL 格式

```
https://qr61.cn/{segment1}/{segment2}
https://qr71.cn/{segment1}/{segment2}
https://qr69.cn/{segment1}/{segment2}
https://h.qr61.cn/{segment1}/{segment2}
```

URL 末尾可以带 query 参数。

## 安装

### 通过 npx skills 安装（推荐）

```sh
npx skills add caoliao/skills-caoliao-qr-code-markdown-content
```

安装到指定 agent：

```sh
npx skills add caoliao/skills-caoliao-qr-code-markdown-content -a cursor
npx skills add caoliao/skills-caoliao-qr-code-markdown-content -a claude-code
```

全局安装（跨项目可用）：

```sh
npx skills add caoliao/skills-caoliao-qr-code-markdown-content -g
```

### 通过 git clone 安装

进入 skills 目录：

```sh
git clone https://github.com/caoliao/skills-caoliao-qr-code-markdown-content.git
```

不想装 Skill 时，草料扫码端 MCP（不需要登录）也能读取草料二维码链接里的公开内容，见 [caoliao/mcp](https://github.com/caoliao/mcp)。
