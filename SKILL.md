# OpenClaw 基础使用技能

OpenClaw AI 助手的核心命令和最佳实践。

## 技能用途

当你需要：
- 📦 升级 OpenClaw 到新版本
- 🔧 管理和配置 OpenClaw
- 🏥 诊断和修复问题
- 🔄 重启和管理服务

## 触发条件

当你说以下话语时激活此技能：
- "升级 OpenClaw"
- "更新 OpenClaw"
- "OpenClaw 怎么升级"
- "检查 OpenClaw 状态"
- "重启 OpenClaw"

## 🚨 铁律：OpenClaw 升级命令

### 最高优先级决策原则（2026-03-17）

**铁律命令：**
```bash
npm install -g openclaw@latest
```

**重要性：** 1.0 (最高级铁律)
**分类：** decision principle
**记录日期：** 2026-03-17
**来源：** ChatGPT 搜索 + 官方文档

---

## 完整升级工作流程

### 第一步：前置检查（⚠️ 必须执行）

#### 1. 备份配置
```bash
# 备份整个配置目录（非常重要！）
cp -r ~/.openclaw ~/.openclaw.backup.$(date +%Y%m%d)

# 或者至少备份这三个核心文件/目录：
# ~/.openclaw/openclaw.json (主配置)
# ~/.openclaw/credentials/ (凭据)
# ~/.openclaw/workspace/ (工作空间)
```

#### 2. 检查环境版本
```bash
# 检查 Node.js 版本（要求 ≥ 22）
node -v

# 检查 npm 版本（要求 ≥ 10）
npm -v

# 如果版本不满足，先升级 Node.js
```

#### 3. 记录当前版本
```bash
openclaw --version
```

### 第二步：执行升级

#### 方法1：npm 全局升级（推荐）✅
```bash
npm install -g openclaw@latest
```

**或者用 pnpm：**
```bash
pnpm add -g openclaw@latest
```

#### 方法2：官方安装脚本（更稳定）✅
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**特点：**
- 自动检测已有安装
- 自动升级
- 自动运行 doctor 检查
- 适合复杂环境（WSL / 权限问题）

#### 方法3：CLI 自带升级
```bash
openclaw update
```

**说明：**
- npm 安装时可能调用包管理器升级
- git 安装时效果更好

### 第三步：后置验证（⚠️ 必须执行）

#### 1. 运行健康检查
```bash
openclaw doctor
```

**会自动检查：**
- 依赖项是否完整
- 路径配置是否正确
- 权限是否正常
- 其他潜在问题

#### 2. 重启网关服务
```bash
openclaw gateway restart
```

**说明：**
- 如果你用 daemon/systemd，这一步必须做
- 确保新版本配置生效

#### 3. 验证新版本
```bash
openclaw --version
```

#### 4. 测试基本功能
```bash
# 测试命令是否正常
openclaw status

# 测试 agent 是否正常响应
# (发送一条测试消息)
```

---

## 常见问题与解决方案

### ⚠️ 问题1：PATH 错误

**症状：**
```bash
command not found: openclaw
```

**解决方案：**
```bash
# 1. 查看 npm 全局安装路径
npm prefix -g

# 2. 输出类似 /usr/local 或 ~/.npm-global
# 3. 把 <prefix>/bin 加入 PATH

# 临时方案（当前会话）：
export PATH="~/.npm-global/bin:$PATH"

# 永久方案（添加到 ~/.bashrc 或 ~/.zshrc）：
echo 'export PATH="~/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### ⚠️ 问题2：权限错误（EACCES）

**症状：**
```bash
npm ERR! code EACCES
npm ERR! permission denied
```

**❌ 不要用 sudo！** 会导致更多问题。

**正确解决方案：**
```bash
# 1. 创建用户级别的 npm 目录
mkdir -p ~/.npm-global

# 2. 配置 npm 使用这个目录
npm config set prefix '~/.npm-global'

# 3. 添加到 PATH
export PATH="~/.npm-global/bin:$PATH"

# 4. 永久生效（添加到 ~/.bashrc）
echo 'export PATH="~/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### ⚠️ 问题3：升级后功能异常

**症状：**
- CLI 能运行，但某些功能不工作
- Agent 响应异常
- 工具调用失败

**常见原因：**
新版本改变了默认配置。

**解决方案：**
```bash
# 编辑配置文件
nano ~/.openclaw/openclaw.json

# 添加或修改 tools 配置：
{
  "tools": {
    "profile": "full"
  }
}
```

### ⚠️ 问题4：版本不稳定（破坏性更新）

**症状：**
- 升级后完全不兼容
- 重大配置变更
- 已知 bug

**解决方案：回滚到旧版本**
```bash
# 1. 查看可用版本
npm view openclaw versions --json

# 2. 回滚到指定版本（例如 2026.2.26）
npm install -g openclaw@2026.2.26

# 3. 或者回滚到上一个版本
npm install -g openclaw@previous
```

---

## 推荐升级策略

### 稳定策略（推荐）
```
1. 备份配置
2. 查看 changelog (GitHub Releases)
3. 升级
4. 跑 doctor
5. 测试 agent
6. 再上线
```

### 更安全策略（生产环境）
```bash
# 先在测试环境尝试
npm install -g openclaw@latest --prefix ~/test-openclaw

# 测试没问题再升级主环境
npm install -g openclaw@latest
```

### 固定版本策略（最安全）
```bash
# 不要盲升 latest，固定到具体版本
npm install -g openclaw@2026.3.13

# 查看最新稳定版：
npm view openclaw version
```

---

## 其他常用命令

### 查看状态
```bash
openclaw status
```

### 查看版本
```bash
openclaw --version
```

### 健康检查
```bash
openclaw doctor
```

### 管理网关
```bash
# 启动
openclaw gateway start

# 停止
openclaw gateway stop

# 重启
openclaw gateway restart

# 查看状态
openclaw gateway status

# 安装为服务（开机自启）
openclaw gateway install
```

### 查看帮助
```bash
openclaw --help

# 查看特定命令帮助
openclaw gateway --help
```

### 配置管理
```bash
# 查看配置
openclaw config get

# 设置配置
openclaw config set <key> <value>

# 列出所有配置
openclaw config list
```

### 会话管理
```bash
# 列出所有会话
openclaw sessions list

# 创建新会话
openclaw /new

# 查看历史
openclaw /history
```

---

## 重要提示

### ⚠️ OpenClaw 还没 1.0
- 版本经常有破坏性更新
- 生产环境建议固定版本
- 升级前一定要备份配置
- 查看 changelog 再升级

### ⚠️ 配置安全
- `~/.openclaw/credentials/` 包含敏感信息
- 不要分享配置文件
- 定期检查权限设置

### ⚠️ 服务依赖
- Gateway 服务需要持续运行
- 升级后记得重启服务
- 使用 `systemctl` 或任务计划程序管理开机启动

---

## 相关资源

- **官方文档：** https://docs.openclaw.ai
- **GitHub 仓库：** https://github.com/openclaw/openclaw
- **更新日志：** https://github.com/openclaw/openclaw/releases
- **社区支持：** https://discord.com/invite/clawd
- **ClawHub 技能市场：** https://clawhub.com

---

## 更新日志

- **2026-03-17** - 初始版本
  - 添加升级铁律命令
  - 完整工作流程
  - 常见问题解决方案
  - 推荐升级策略

---

**技能版本：** 1.0.0
**最后更新：** 2026-03-17
**作者：** 小妖🦊
**状态：** ✅ 已验证
**重要性：** ⭐⭐⭐⭐⭐ (最高)
