---
name: qiusoft
description: 秋创公司专属开发规则。当用户输入包含 `-q` 或明确提及秋创公司相关项目时启用。包含 DynamicQuery、Docker 打包和测试服务器连接规则。
---

# Qiusoft（秋创公司专属规则）

## 触发条件
- 当用户输入以 `-q` 结尾时启用本技能（允许前方有空格，如 `arist-begin -q`）。
- 当用户明确提及秋创公司相关项目（如 Burn.Abp、HuiRong 等）时，也可主动启用。
- 启用后对当前任务全程生效。

## 1. 动态查询规则（DynamicQueryInput / Gridify）
- 在 ABP 应用服务查询场景中，优先使用 `DynamicQueryInput` + `IGridifyQuery` 模式。
- 默认分页上限按公司规范控制（常规默认 `MaxResultCount=1000`），并根据业务设置查询复杂度限制。
- 涉及筛选表达式时，遵循 Gridify 语法（`=`, `!=`, `>`, `<`, `,`, `|`, 括号）并处理特殊字符转义。
- 设计查询时同时考虑：排序字段白名单、Mapper 映射、性能（索引/结果量限制/必要缓存）。

## 2. Docker 打包规则（linux/amd64）
- 构建镜像必须显式指定 `--platform linux/amd64`。
- 在 Apple Silicon 环境优先使用 `docker buildx build --platform linux/amd64 ...`。
- `docker-compose.yml` 中必须声明目标平台为 `linux/amd64`。
- 构建完成后执行镜像架构校验（如 `docker inspect` 或 `docker manifest inspect`）。

## 3. 测试服务器快捷连接规则
- 当用户提及"测试服务器"或要求连接"测试服务器"时，指代的服务器 IP 为：`192.168.2.2`。
- 连接方式：使用 SSH 连接，命令为 `ssh Administrator@192.168.2.2`。密码为：`Admin@1234`。
- 前置确认：连接前必须与用户确认是否需要立即建立连接，得到允许后再行操作。
