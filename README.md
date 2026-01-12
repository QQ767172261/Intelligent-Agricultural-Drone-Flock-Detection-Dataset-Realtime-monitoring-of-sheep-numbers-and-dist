智慧化农业 无人机羊群检测数据集 实时监控牧场内绵羊的数量和分布情况 监测野外环境中绵羊种群动态 无人机技术进行大面积农田或草地的动物追踪 自动化的牲畜计数与健康监测系统
@[toc]

数据集描述：
**空中绵羊数据集
共4133张图片，YOLO格式标注。
包含从鸟瞰视角拍摄的图像，其中绵羊实例。图像不区分绵羊的性别或品种，而是将他们归入名为"sheep"的单一类别。**![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4012e8c9475640f384aac8add94c1c6f.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f09f25e80b544e1baac645761febae06.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/060d92cd663e47afb9b37db9e9fb5fc4.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3697aec785224d4b98e262f4944f5117.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4ada0ebfed8c4aac9cd263633a7aa65b.png)


### 🐑 无人机羊群检测数据集信息表

| **项目** | **详细信息** |
|---------|-------------|
| **数据集名称** | 空中绵羊数据集（Aerial Sheep Dataset） |
| **图像总数** | **4,133 张** |
| **视角类型** | 鸟瞰视角（Aerial View） |
| **拍摄设备** | 无人机（UAV）或其他航空拍摄设备 |
| **标注格式** | ✅ **YOLO 格式** |
| **目标类别数** | **1 类** |
| **适用任务** | 目标检测（Object Detection） |
| **是否可直接训练** | ✅ 是（标准 YOLO 格式，无需转换） |

---

### 📝 绵羊类别表

| **编号** | **英文类别名** | **中文名称** | **说明** |
|--------|----------------|--------------|--------|
| 0 | sheep | 绵羊 | 不区分性别或品种，统一归类为“sheep” |

---

### 📊 数据集统计摘要

| 统计项 | 数量/说明 |
|--------|----------|
| 总图像数 | 4,133 张 |
| 目标类别 | 1 类（仅限绵羊） |
| 标注格式 | YOLO `.txt` 文件（每图对应一个文本文件） |
| 图像分辨率 | 可能变化（具体尺寸取决于拍摄设备及设置） |
| 是否水平框 | ✅ 是（非旋转框） |
| 是否含遮挡 | 视具体情况而定（部分图像可能含有部分遮挡的绵羊实例） |
| 是否适合小目标检测 | ✅ 是（从鸟瞰视角观察，绵羊可能呈现较小的目标特征） |

---

### 📁 推荐数据组织结构（YOLO 友好）

```bash
aerial_sheep_dataset/
├── images/
│   ├── train/        # 建议划分训练集（如 3306 张）
│   └── val/          # 建议划分验证集（如 827 张）
├── labels/
│   ├── train/        # 对应的 YOLO TXT 标注文件
│   └── val/
├── dataset.yaml       # YOLO 配置文件
└── README.md
```

---

### 🧾 `dataset.yaml` 配置文件示例

```yaml
# dataset.yaml
path: ./aerial_sheep_dataset
train: ./images/train
val: ./images/val

# 类别数量
nc: 1

# 类别名称（按编号顺序）
names:
  - sheep
```

---

### ✅ 数据集核心优势

| 优势 | 说明 |
|------|------|
| ✅ **真实鸟瞰视角** | 来自高空俯视拍摄，符合实际监控与农业管理场景 |
| ✅ **单一类别标注** | 专注于“绵羊”这一目标，简化了分类问题 |
| ✅ **高实用性** | 适用于畜牧业监测、野生动物保护、智能农业等领域 |
| ✅ **标准YOLO格式** | 开箱即用，兼容主流目标检测框架 |

---

### 🎯 典型应用场景

| 应用场景 | 功能实现 |
|--------|----------|
| **畜牧业管理** | 实时监控牧场内绵羊的数量和分布情况 |
| **野生动物保护** | 监测野外环境中绵羊种群动态 |
| **智能农业** | 结合无人机技术进行大面积农田或草地的动物追踪 |
| **自动化农场** | 支持自动化的牲畜计数与健康监测系统 |

---


使用 **Ultralytics YOLOv8** 框架进行完整训练、验证和推理，并提供 **详细代码**（包括数据划分、模型训练、评估、推理与部署）。代码示例，仅供参考学习使用。

---

## ✅ 一、数据集结构与 `data.yaml` 配置

### 1. 推荐目录结构

```
sheep_dataset/
├── images/
│   ├── train/      # ~3306 张 (80%)
│   └── val/        # ~827 张 (20%)
├── labels/
│   ├── train/
│   └── val/
└── data.yaml       # 数据集配置文件
```

> 📌 建议按 **8:2 划分训练集和验证集**

---

### 2. 创建 `data.yaml`

```yaml
# data.yaml
train: ./sheep_dataset/images/train
val: ./sheep_dataset/images/val

# 类别数量
nc: 1

# 类别名称
names:
  - sheep
```

> ⚠️ 注意：
> - 所有 `.txt` 文件必须与图像同名。
> - 每行格式为：`0 x_center y_center w h`（归一化到 [0,1]）
> - 因为只有一类，所有标签的 class_id 应为 `0`

---

## ✅ 二、环境准备（推荐 Anaconda）

```bash
# 创建虚拟环境
conda create -n aerial_sheep python=3.9
conda activate aerial_sheep

# 安装 PyTorch（根据你的 CUDA 版本选择）
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# 安装 YOLOv8 和其他依赖
pip install ultralytics opencv-python matplotlib tqdm

# 验证CUDA是否可用
python -c "import torch; print(torch.cuda.is_available())"  # 应输出 True
```

---

## ✅ 三、自动划分数据集脚本（如果尚未划分）

```python
# split_sheep_dataset.py
import os
import random
import shutil
from pathlib import Path

def split_dataset(image_dir, label_dir, output_dir, train_ratio=0.8):
    image_dir = Path(image_dir)
    label_dir = Path(label_dir)
    output_dir = Path(output_dir)

    # 支持常见图像格式
    images = list(image_dir.glob("*.jpg")) + \
             list(image_dir.glob("*.png")) + \
             list(image_dir.glob("*.jpeg"))

    random.shuffle(images)

    train_size = int(len(images) * train_ratio)
    train_images = images[:train_size]
    val_images = images[train_size:]

    # 创建目录
    for folder in ['images/train', 'images/val', 'labels/train', 'labels/val']:
        (output_dir / folder).mkdir(parents=True, exist_ok=True)

    # 复制图像和标签
    for img in train_images:
        shutil.copy(img, output_dir / 'images' / 'train' / img.name)
        label = label_dir / f"{img.stem}.txt"
        if label.exists():
            shutil.copy(label, output_dir / 'labels' / 'train' / label.name)

    for img in val_images:
        shutil.copy(img, output_dir / 'images' / 'val' / img.name)
        label = label_dir / f"{img.stem}.txt"
        if label.exists():
            shutil.copy(label, output_dir / 'labels' / 'val' / label.name)

    print(f"✅ 空中绵羊数据集划分完成！")
    print(f"   训练集: {len(train_images)} 张")
    print(f"   验证集: {len(val_images)} 张")

# 使用示例
split_dataset(
    image_dir='raw/images',     # 替换为你的原始图像路径
    label_dir='raw/labels',     # 替换为你的原始标签路径
    output_dir='sheep_dataset'
)
```

---

## ✅ 四、完整训练代码（YOLOv8）

```python
from ultralytics import YOLO
import torch

# 设置设备
device = 'cuda' if torch.cuda.is_available() else 'cpu'
print(f"Using device: {device}")

# 加载预训练模型（推荐 yolov8m 或 yolov8l 提升小目标检测）
model = YOLO('yolov8m.pt')  # 可选: yolov8s.pt, yolov8l.pt, yolov8x.pt

# 开始训练
results = model.train(
    data='sheep_dataset/data.yaml',   # 数据配置文件
    imgsz=640,                        # 输入尺寸（绵羊较小可尝试 800 或 1024）
    epochs=150,                       # 训练轮数
    batch=16,                         # 批次大小（根据显存调整）
    name='yolov8m_aerial_sheep',
    project='runs/sheep',
    device=device,
    workers=8,                        # 数据加载线程
    optimizer='AdamW',                # 更稳定优化器
    lr0=0.001,                        # 初始学习率
    momentum=0.937,
    weight_decay=0.0005,
    patience=30,                      # 早停：30轮无提升则停止
    save_period=10,                   # 每10轮保存一次
    exist_ok=True,
    augment=True,                     # 启用Mosaic/HSV增强
    close_mosaic=20,                  # 最后20轮关闭Mosaic
    amp=True,                         # 混合精度训练
    val=True                          # 每轮验证
)

print("✅ 空中绵羊检测模型训练完成！")
```

---

## ✅ 五、关键参数说明（适用于小目标/航拍图像）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| `imgsz` | `640` 或 `800` | 绵羊小建议 `800` |
| `batch` | `8~32` | 显存越大越好 |
| `epochs` | `100~200` | 充分训练避免欠拟合 |
| `optimizer` | `AdamW` | 比SGD更稳定 |
| `lr0` | `0.001` | 初始学习率 |
| `augment` | `True` | Mosaic增强对密集小目标有效 |
| `close_mosaic` | `20` | 后期关闭提升稳定性 |

---

## ✅ 六、模型验证（评估性能）

```python
from ultralytics import YOLO

# 加载最佳模型
model = YOLO('runs/sheep/yolov8m_aerial_sheep/weights/best.pt')

# 在验证集上评估
metrics = model.val(
    data='sheep_dataset/data.yaml',
    batch=16,
    imgsz=640,
    device='cuda',
    project='val_results',
    name='sheep_val',
    save_json=True
)

# 输出关键指标
print(f"mAP@0.5:       {metrics.box.map:.4f}")
print(f"mAP@0.5:0.95:  {metrics.box.map50_95:.4f}")
print(f"Precision:     {metrics.box.precision:.4f}")
print(f"Recall:        {metrics.box.recall:.4f}")
print(f"F1 Score:      {metrics.box.f1.mean():.4f}")
print(f"FPS:           {metrics.speed['inference']:.2f}")
```

---

## ✅ 七、推理代码（图像、视频、摄像头）

### 1. 单张图像推理

```python
results = model.predict(
    source='test_sheep.jpg',
    conf=0.3,
    iou=0.5,
    show=False,
    save=True,
    project='inference_output',
    name='demo'
)

# 可视化结果
for r in results:
    im_array = r.plot()
    im = im_array[:, :, ::-1]  # BGR to RGB
    cv2.imshow('Sheep Detection', im)
    cv2.waitKey(0)
cv2.destroyAllWindows()
```

### 2. 视频或实时流推理

```python
# 视频文件
model.predict(source='drone_video.mp4', show=True, save=True)

# 实时摄像头
model.predict(source=0, show=True, conf=0.4)
```

### 3. 批量推理整个文件夹

```python
model.predict(
    source='sheep_dataset/images/val',
    save=True,
    project='batch_infer',
    name='val_results'
)
```

---

## ✅ 八、模型导出（用于部署）

```python
# 导出为 ONNX（通用部署）
model.export(format='onnx', dynamic=True, opset=13)

# 导出为 TensorRT（NVIDIA GPU 高性能）
# model.export(format='engine', device=0)

# 导出为 TorchScript
model.export(format='torchscript')
```

---

## ✅ 九、可视化训练过程

训练完成后查看：
- `runs/sheep/yolov8m_aerial_sheep/results.png` → mAP、loss 曲线
- `confusion_matrix.png` → 分类准确性
- `val_batch*.jpg` → 检测效果示例

启动 TensorBoard：
```bash
tensorboard --logdir runs/sheep
```

---


