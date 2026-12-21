# 👋 Hi, I'm xiao816yang

人工智能专业本科应届生。下面是我做过的课程项目，每个都有完整源码、设计文档和实测数据，点仓库名即可查看。

> 三个主项目：**信用卡欺诈检测**、**深度学习双任务**、**轨迹**。另有 NLP 与音频方向的补充项目。

---

## 🔥 精选项目

### 1. 信用卡欺诈检测与不平衡分类对比

**2026.10-11｜Python / scikit-learn / XGBoost / pandas / Matplotlib**
[▶ 查看仓库（含实验代码与原版实验报告）](https://github.com/xiao816yang/credit-card-fraud-detection)

面向极端不平衡场景的完整建模与评估流程，重点是"评估口径的选择"而不只是跑通模型。

- **数据**：Kaggle 28.48 万条交易，欺诈占比仅 0.173%；分层抽样、标准化与类别权重配置，避免数据泄露与类别倾斜。
- **结果**：对比 SVM、随机森林、XGBoost、高斯贝叶斯四种分类器，XGBoost 最优——AUC 0.9592、F1 0.7852（Recall 79.05% / Precision 78.00%）。
- **结论**：结合 ROC 曲线与特征重要性（V14 权重 0.538），指出漏检代价高于误报、应以 Recall 为核心指标，并给出按误报成本选型的业务结论。

---

### 2. 基于 PyTorch 的图像与文本双任务分类

**2026.11-12｜Python / PyTorch / torchvision / Matplotlib**
[▶ 查看仓库（含完整源码）](https://github.com/xiao816yang/deep-learning-classification)

一个项目覆盖图像与文本两个方向，附完整的模型选型论证与实验分析。

- **图像分支**：将 ResNet-18 适配 28×28 小图（stem 改为 3×3/stride=1、下采样后移至 stage3/4），MNIST 测试准确率 99.58%，10 类逐类准确率均 ≥98.9%；通过混淆矩阵定位 9→4、5→3 等字形相近误判。
- **文本分支**：基于 TextCNN（k=3/4/5 多尺寸卷积 + max-over-time 池化）完成 SST-2 情感二分类，验证集最佳准确率 81.19%；识别第 4 轮训练准确率上升而验证准确率下降的过拟合信号，给出早停与预训练词向量改进方案。
- **选型**：对 VGG/ResNet/InceptionNet 与 LSTM/TextCNN/Transformer 两组候选模型做结构与选型论证，附训练曲线及混淆矩阵。

---

### 3. 《轨迹》— 面向轮椅舞者的人机交互共演系统

**独立开发｜2026.09–10｜Python / NumPy / Pillow / FFmpeg**
[▶ 查看仓库（含演示视频、设计说明书、完整源码）](https://github.com/xiao816yang/trajectory)

![轨迹演示](https://raw.githubusercontent.com/xiao816yang/trajectory/main/assets/slide1.png)

针对轮椅舞者在演艺场景中"被观看而非被回应"的痛点，设计一套把舞者动作实时映射为舞台灯光、粒子与机械臂的共演系统。

- **架构**：输入—特征—映射—呈现四层解耦；从上半身关键点、轮速与伴奏节拍提取 5 维标量特征；输入层预留 MediaPipe 与 DMX512 接口，更换设备无需改动映射与渲染层。
- **无障碍设计**：把生理安全与用户掌控权写成映射层硬规则——频闪 ≤3Hz、亮度变化斜率 ≤20%/帧、高强度 12 秒自动降档、双手交叉 2 秒接管。
- **验证**：12 条功能测试全部通过；映射计算耗时 0.57μs；4 进程并行预渲染 3300 帧（1280×720/30fps/110s），12.3 分钟出片。

---

## 🧩 其他项目

| 项目 | 方向 | 仓库 |
|---|---|---|
| BERT 检索式聊天机器人 | NLP / 大模型应用 | [bert-retrieval-chatbot](https://github.com/xiao816yang/bert-retrieval-chatbot) |
| MFCC + PCA 音频特征分析 | 音频 / 信号处理 | [audio-mfcc-pca-analysis](https://github.com/xiao816yang/audio-mfcc-pca-analysis) |

---

## 🛠 Tech Stack

- **语言**：Python、C
- **机器学习**：scikit-learn、XGBoost、pandas、NumPy
- **深度学习**：PyTorch、torchvision、ResNet、TextCNN
- **NLP**：BERT、Transformers、Gradio
- **工具**：Git、FFmpeg、Pillow、Matplotlib

---

## 📫 Contact

GitHub: [github.com/xiao816yang](https://github.com/xiao816yang)

WeChat: xiaoyangxu0816
