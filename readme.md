# GoodBuy

[中文](#中文) | [English](#english)

---

## 中文

GoodBuy 是一个面向真实消费决策的购物助手项目。


### 适用场景

GoodBuy 更适合下面这类问题：

- “我在租房，我不清楚应该买扫地机器人还是吸尘器”
- “假如我未来会/不会出二手，现在买全新的商品A，还是二手的商品B”
- “最近的行业动态会不会影响这个品类的价格或购买价值？要不要当等等党”

### 快速开始

如果你想查看某个具体场景的实现，建议直接切换到对应分支：

```bash
git clone https://github.com/Meoooww/GoodBuy.git
cd GoodBuy
git checkout skill-ecom-chn
```

如果某个分支已经包含实现，请优先阅读该分支下的说明文档和示例。


### 当前范围

这个仓库采用“按场景分支”的组织方式。

不同购物场景会在不同分支中独立实现，以避免把完全不同的判断逻辑混在一起。例如：

- `skill-ecom-chn`：国内电商购物助手
- `skill-ecom-global`：海外购物助手（规划中）

`main` 分支为项目入口，用来说明项目定位、范围和后续规划。

### 设计原则

简洁优美

### 贡献

欢迎通过 Issue 和 Pull Request 参与改进。


---


GoodBuy is a shopping assistant project focused on real consumer decision-making.

### Use Cases

GoodBuy is better suited for questions like these:

- "I am renting and I am not sure whether I should buy a robot vacuum or a regular vacuum cleaner."
- "If I may or may not resell it in the future, should I buy brand-new Product A or second-hand Product B now?"
- "Will recent industry developments affect the price or purchase value of this category? Should I wait a bit longer?"

### Quick Start

If you want to explore the implementation for a specific scenario, it is recommended to switch directly to the corresponding branch:

```bash
git clone https://github.com/Meoooww/GoodBuy.git
cd GoodBuy
git checkout skill-ecom-chn
```

If a branch already contains an implementation, please read the documentation and examples in that branch first.

### Current Scope

This repository uses a branch-per-scenario structure.

Different shopping scenarios are implemented in separate branches to avoid mixing completely different decision logic together. For example:

- `skill-ecom-chn`: shopping assistant for Chinese domestic e-commerce
- `skill-ecom-global`: global shopping assistant (planned)

The `main` branch serves as the project entry point and explains the project's positioning, scope, and future plans.

### Design Principles

Simple and elegant.

### Contributing

Issues and pull requests are welcome.
