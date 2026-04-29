# AI 驱动的自动化科研与运筹仿真开发框架

## 1. 项目简介
本项目是一个多智能体（Multi-Agent）协作原型，旨在解决科研中的文献综述、数据清洗及复杂算法构建问题。

## 2. 核心模块
- **ResearchAgent**: 负责长链推理与学术文献综述。
- **DataMiningAgent**: 负责异构数据处理（情感分析、清洗）。
- **AlgorithmArchitect**: 负责运筹优化算法（如 ALNS）的代码逻辑生成。

## 3. 使用方法
1. 安装依赖：`pip install -r requirements.txt`
2. 配置环境变量：在 `.env` 中设置 `GEMINI_API_KEY`
3. 运行主程序：`python main.py`

## 4. 验证方式
运行 `main.py` 后，系统会模拟一个完整的“自动驾驶公众接受度”研究流，输出结构化的研究报告和初步算法代码。
