# Task01｜第1章 认识智能体

## 学习内容

本次主要学习了智能体的基本概念、Agent Loop 的运行机制以及旅行助手的基本设计思路。与之前接触的传统深度学习模型不同，Agent 不仅能够利用大语言模型理解用户需求，还可以通过调用外部工具获取信息，并根据工具返回的结果进行下一轮决策，形成一个持续的执行循环。Agent Loop 可以简单理解为思考、行动、观察和再次决策的过程。以旅行助手为例，智能体可以结合用户的旅行偏好和行程约束，通过外部工具获取相关信息，逐步完成旅行规划任务。

## 实验过程

本次在 macOS 系统下完成了课程基础实验环境的配置，下载并解压 How-Agentic 开源课程代码，使用 Conda 创建独立的 `how-agentic` 环境，配置 Python 3.13.16，避免与原有 Python 环境产生冲突。根据 `requirements-lock.txt` 安装项目依赖后，使用 `python -m pip list` 查看已安装的依赖库，并通过 `python -m pip check` 检查依赖冲突，结果显示 `No broken requirements found.`。

![实验截图：Conda 环境、Python 版本、已安装依赖及 pip check 结果](task01-environment.png)

## 学习感受

之前的项目经历主要集中在计算机视觉和深度学习方向，对模型训练和参数优化比较熟悉，但对于智能体的工具调用和任务执行机制接触较少。通过本次学习，我初步认识到 Agent 开发不仅关注模型本身，还需要考虑外部工具、上下文组织以及任务执行流程。后续计划进一步完成 API 配置，运行旅行助手，并结合代码理解 Agent Loop 的具体实现过程。

## 参考资料

Datawhale《How-Agentic：从零开始设计智能体》

- [在线教程 · 第 1 章 认识智能体](https://datawhalechina.github.io/how-agentic/zh/#chapter01)
- [GitHub 开源仓库](https://github.com/datawhalechina/how-agentic)
