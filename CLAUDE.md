# AI Workspace — 项目级规则

> 适用于 `/root/ai-workspace/` 所有项目
> 全局规则见 `/root/CLAUDE.md`，本文件为补充

---

## 1. 目录守则

```
~/ai-workspace/
├── skills/    # 局部Skill
├── agents/    # Agent配置
├── projects/  # 项目产出（games/ tools/ assets/）
│   ├── games/   # 游戏项目 3100-3199
│   ├── tools/   # 工具项目 3200-3299
│   └── assets/  # 共享资源
├── config/    # 配置文件
├── memory/    # 项目记忆
└── logs/      # 日志
```

## 2. 所有产出必须在此目录内

不准在其他位置创建项目文件。

## 3. 端口分配

| 范围 | 用途 | 说明 |
|------|------|------|
| 3100-3199 | 游戏 | 每个游戏一个端口 |
| 3200-3299 | 工具 | 每个工具一个端口 |
| 3300 | Agent管理 | 像素工作室，固定 |

部署前检查端口是否被占用，冲突时+1递增。

## 4. 像素工作室（3300端口）

- 系统守护进程在 `scripts/system-daemon.sh`
- 任务队列在 `agents/task-queue/`
- Agent配置在 `agents/*.md`
- 修改服务器需要保留所有现有API接口兼容

## 5. 项目质量标准

每个项目交付前检查：
- [ ] 能正常启动/运行
- [ ] 核心功能完整可用
- [ ] 移动端适配（游戏类必须）
- [ ] 无明显UI瑕疵
- [ ] 无控制台报错
- [ ] 端口可访问
- [ ] 代码无TODO/FIXME遗留

## 6. 部署规范

```bash
# 静态项目
python3 -m http.server <port> &

# Node项目
node server.js &

# 健康检查
curl -s -o /dev/null -w "%{http_code}" http://localhost:<port>/
```

## 7. 资源约束（2G内存环境）

- 单Node进程堆上限 128MB
- 不同时启动超过3个游戏服务
- 部署时用 `--max-old-space-size=128` 限制

## 8. 记忆管理

- 项目级记忆放 `memory/projects/<项目名>/`
- 跨项目共享知识放 `memory/shared/`
- 每次项目变更更新对应记忆
