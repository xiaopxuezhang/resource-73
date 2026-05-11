# tiny imagenet 训练 Dataloader读取图片集并训练网络

## 资源简介

这是一个关于如何使用 PyTorch 中的 Dataset 和 DataLoader 加载 tiny imagenet 数据集，并基于 resnet34 进行图像分类训练的完整代码示例。资源包含数据预处理、数据集制作、数据加载和模型训练的全流程代码，所有代码均附有详细注释。代码中 `data_read` 模块用于数据预处理，已经整理好可直接调用。

## 主要内容

- 数据预处理：使用 `data_read` 模块对 tiny imagenet 图片进行 resize、归一化、标签映射等操作。
- Dataset 制作：自定义 Dataset 类，实现 `__init__`、`__len__`、`__getitem__` 方法，返回图片和标签。
- DataLoader 读取：通过 DataLoader 设置 batch size、shuffle、num_workers 等参数，实现高效批量加载。
- 模型训练：使用 resnet34 预训练模型，调整最后一层全连接输出为 200 类（tiny imagenet 类别数），训练并保存模型。
- 代码注释：每个函数和关键步骤都有中文注释，便于理解和修改。

## 适用人群

- 正在学习 PyTorch 图像分类的初学者。
- 需要处理 tiny imagenet 或其他小规模图像数据集的研究者。
- 想了解 Dataset 和 DataLoader 实际用法的开发者。
- 准备参加图像分类比赛或做相关课程项目的学生。

## 使用建议

1. 确保已安装 PyTorch、torchvision、numpy、pillow 等依赖库。
2. 将 tiny imagenet 数据集解压到指定目录，修改代码中的数据集路径。
3. 先运行 `data_read` 模块，确认图片路径和标签映射无误。
4. 可调整 batch size（建议 64-128）和 num_workers（根据 CPU 核心数设置）来优化训练速度。
5. 如果 GPU 内存不足，可减小 batch size 或使用更小的模型（如 resnet18）。

## 学习路线建议

1. 先理解 Dataset 和 DataLoader 的概念：读官方教程或博客，了解它们的作用。
2. 运行代码：将代码复制到本地，直接跑通训练流程，观察输出日志。
3. 逐行阅读 `data_read` 和 Dataset 代码：弄懂图片如何被读取、增强和包装。
4. 修改参数：尝试调整 batch size、学习率、优化器，看对训练结果的影响。
5. 替换数据集：将 tiny imagenet 换成自己的图片数据集，修改标签映射和类别数，重新训练。
6. 深入优化：加入数据增强（随机翻转、裁剪、颜色抖动等），尝试不同模型结构。

## 相关资源推荐

- PyTorch 官方 Dataset 和 DataLoader 教程：https://pytorch.org/tutorials/beginner/basics/data_tutorial.html
- tiny imagenet 数据集官方页面：https://www.kaggle.com/c/tiny-imagenet
- resnet 论文及 torchvision 实现：https://pytorch.org/vision/stable/models.html

更多学习资源可参考：
https://studentp.cloud

## 注意事项

- tiny imagenet 数据集下载后需按类别文件夹组织，代码默认读取方式为 `root/train/class_id/images`。
- 数据预处理时，务必确保所有图片尺寸统一（建议 64x64），否则 DataLoader 会报错。
- 训练时如果 loss 不下降，检查学习率是否过大或数据标签是否正确。
- 代码中的 `data_read` 模块可能依赖特定文件结构，请按注释提示调整路径。

## FAQ

### Q: 运行代码时提示 "No module named 'data_read'" 怎么办？
### A: 确保 `data_read.py` 文件与主训练脚本在同一目录下，或者在 Python 路径中正确导入。如果文件被放在子目录，需要在代码中添加 `sys.path.append()` 或使用相对导入。

### Q: 训练过程中显存不足，如何解决？
### A: 可以尝试减小 batch size（比如从 128 降到 64 或 32），或者使用更小的模型如 resnet18 代替 resnet34。另外，检查是否有多余的变量没有释放，可在每个 epoch 后调用 `torch.cuda.empty_cache()`。

### Q: 为什么我的模型准确率一直很低（比如不到 10%）？
### A: 常见原因有三个：一是数据预处理时图片尺寸或通道数错误，导致模型输入异常；二是标签映射不正确，比如类别索引从 1 开始而不是 0；三是学习率设置不当，建议从 0.001 开始，使用 Adam 优化器并加入学习率衰减。可以先在少量数据上过拟合测试，确认模型能学到东西。