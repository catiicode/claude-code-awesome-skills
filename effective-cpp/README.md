# Effective C++ Skill for Claude Code

基于 Scott Meyers 三本经典 C++ 著作整理的 Claude Code 开发参考技能，提供优先级分层的最佳实践、反模式识别和场景检查清单。

## 内容来源

| 书籍 | 条款数 | 覆盖标准 |
|------|--------|---------|
| Effective C++ (3rd Edition) | 55 条 | C++98/03 |
| More Effective C++ | 35 条 | C++98/03 |
| Effective Modern C++ | 42 条 | C++11/14 |

共 132 条最佳实践，按主题融合为 14 个分类，按优先级分为三层。

## 文件结构

```
effective-cpp/
├── README.md                              ← 本文件
├── SKILL.md                               ← 主文档 (~200行，自动加载)
└── references/                            ← 详细参考 (按需加载)
    ├── iron-rules.md                      铁律完整代码示例
    ├── class-design.md                    类设计、构造/析构、接口
    ├── resource-management.md             RAII、智能指针、Pimpl
    ├── inheritance-templates.md           继承设计、NVI、模板、traits
    ├── move-semantics-lambdas.md          移动语义、完美转发、Lambda
    ├── concurrency.md                     线程、async、atomic、volatile
    ├── performance.md                     RVO、内联、惰性/急切求值、编译依赖
    └── exceptions-interop.md              异常安全、C互操作、类型推导
```

## 触发场景

Skill 会在以下场景自动触发：

- 编写、审查、重构或调试 **C++ 代码**
- 涉及类设计、资源管理（RAII、智能指针、new/delete）
- 继承层次设计（虚析构函数、NVI、防止切片）
- 移动语义（std::move、std::forward、noexcept）
- 模板编程（SFINAE、CRTP、type traits）
- 异常安全、并发编程（atomic vs volatile）
- 任何 C++ 最佳实践相关问题

**不会触发**：纯 C 语言（C89/C99）、构建工具（CMake/Make）、测试框架（GTest）、其他编程语言。

## 安装方式

### 方法一：直接复制（推荐）

将 `SKILL.md` 和 `references/` 复制到目标项目的 `.claude/skills/effective-cpp/` 目录：

```bash
# 在目标项目根目录下执行
mkdir -p .claude/skills/effective-cpp/references

cp /path/to/effective-cpp/SKILL.md .claude/skills/effective-cpp/
cp /path/to/effective-cpp/references/*.md .claude/skills/effective-cpp/references/
```

安装后目标项目结构：

```
your-project/
├── .claude/
│   └── skills/
│       └── effective-cpp/
│           ├── SKILL.md
│           └── references/
│               ├── iron-rules.md
│               ├── class-design.md
│               ├── resource-management.md
│               ├── inheritance-templates.md
│               ├── move-semantics-lambdas.md
│               ├── concurrency.md
│               ├── performance.md
│               └── exceptions-interop.md
├── src/
├── CMakeLists.txt
└── ...
```

### 方法二：脚本安装

```bash
SOURCE="/path/to/effective-cpp"
TARGET=".claude/skills/effective-cpp"

mkdir -p "$TARGET/references"
cp "$SOURCE/SKILL.md" "$TARGET/"
cp "$SOURCE/references/"*.md "$TARGET/references/"

echo "Installed to $TARGET"
```

### 方法三：Git Submodule（团队共享）

```bash
git submodule add <repo-url> .claude/skills/effective-cpp
```

## 版本控制

**推荐：提交到项目仓库**，使团队所有成员自动获得该 skill：

```bash
git add .claude/skills/effective-cpp/
git commit -m "Add Effective C++ development skill"
```

如果不希望提交到团队仓库，在 `.gitignore` 中添加 `.claude/skills/`。

## 工作原理

1. **自动加载**：启动 Claude Code 时，`SKILL.md` 主文档（~200 行）自动注入上下文
2. **反模式识别**：主文档包含 15 个常见代码异味的快速识别表，Claude 在审查代码时自动检测
3. **场景检查清单**：针对 8 个常见开发场景（创建类、资源管理、继承设计等）提供逐项检查
4. **按需深入**：当涉及具体主题时，Claude 读取对应的 `references/` 文件获取详细代码示例和解释

## 优先级体系

| 优先级 | 含义 | 示例 |
|--------|------|------|
| **IRON RULE** | 违反导致 UB、崩溃或资源泄漏，必须遵守 | RAII、虚析构函数、move 正确性 |
| **STRONG** | 显著提升正确性和可维护性，应当遵循 | const 正确性、override、noexcept |
| **GOOD** | 提升代码质量，在合适时应用 | 类型推导细节、TMP、惰性求值 |

## 自定义

可根据项目需求修改 skill 内容：

- **调整铁律**：编辑 `SKILL.md` 中的 Iron Rules 表格
- **添加项目规范**：在 `references/` 中添加项目特定的编码规范文件
- **修改检查清单**：根据项目技术栈增减检查项

## 许可

本 skill 内容基于 Scott Meyers 著作的公开知识整理，仅供学习和开发参考使用。
