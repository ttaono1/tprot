# 智能家居 NLP 测试工程（精简版）

本项目是**配置驱动**的智能家居语音/NLP 自动化测试工程，支持文本测试、音频上传测试、扫地机专项测试、本地 ADB 测试。

## 1) 核心入口

- `run_enhanced_tests.py`：主入口（文本/音频智能家居测试）
- `run_robot_vacuum_tests.py`：扫地机专项入口（`src/robot_vacuum/`）
- `configs/enhanced_config.json`：主配置（设备、验证、请求参数、调试开关）

## 2) 关键目录

```text
nlp_test_production/
 configs/                 # 核心配置
 scripts/                 # 主测试执行与验证逻辑（稳定主链路）
 src/robot_vacuum/        # 扫地机V2模块
 mdl/                     # 物模型文件（.mdl）
 utils/                   # 失败重测/报告分析工具
 docs/                    # 详细文档
 local_nlp_test/          # 本地ADB隔离沙箱
 reports/                 # 测试输出（已清空，按需自动生成）
 audio_inputs/            # 音频缓存目录（已清空，按需自动生成）
 archive/                 # 历史文档归档
```

## 3) 快速开始

### 安装依赖

```bash
pip install pandas numpy websocket-client openpyxl websockets requests av
```

### 主流程（文本模式）

```bash
python run_enhanced_tests.py --quick-test --mode text --version 1.0.0
```

### 主流程（音频模式）

```bash
python run_enhanced_tests.py --quick-test --mode audio --version 1.0.0
```

### 指定设备类型

```bash
python run_enhanced_tests.py --generate-and-test 50 --device-types 灯具 空调 --mode text --version 1.0.0
```

### 扫地机专项

```bash
python run_robot_vacuum_tests.py -n 100 --validation normal
```

### 本地ADB沙箱（先跑固定3例）

```bash
cd local_nlp_test
python run_fixed_test.py
```

## 4) 开发约定（必须了解）

- 优先改配置，不要硬编码：`configs/enhanced_config.json`
- 当前默认设备选择是：`device_type_config.default_selection = ["窗帘"]`
- `scripts/enhanced_smart_home_test.py` 与 `scripts/test_case_generator.py` 是主链路核心
- `local_nlp_test/` 是隔离副本，和主链路不是自动同步关系
- 调试产物由程序自动输出：`request_response_pairs.json`、`validation_details.json`、`config_snapshot.json`

## 5) 清理说明

本工程已做一次结构清理：
- 已清空历史测试产物：`reports/`、`audio_inputs/`
- 历史阶段性文档与一次性脚本已归档到：`archive/`

详见：`PROJECT_CLEANUP_20260317.md`

## 6) 文档入口（建议）

- `CHANGE_REQUEST_TEMPLATE.md`（新需求改动模板）
- `TREE_SNAPSHOT_20260317.md`（目录封版快照）
- `QUICK_REFERENCE.md`（单页运行手册）
- `docs/ESSENTIALS.md`（精简入口）
- `docs/DOCUMENTATION_INDEX.md`（完整索引）
