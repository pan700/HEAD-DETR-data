# HEAD-DETR-data

**井下作业人员检测数据集 · Underground Worker Detection Dataset**

6,000 对同名图像与标注，共 10,389 个作业人员标注框，单一类别 `worker`。下图展示了每个数据包中的一个样本，绿色框来自原始标注，左上角是图片在[文件索引](index.csv)中的编号。

[查看完整发布版 / Release v1.0.1](https://github.com/pan700/HEAD-DETR-data/releases/tag/v1.0.1) · [文件索引 / Image index](index.csv) · [SHA-256 校验值](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/SHA256SUMS.txt)

**6,000 image–annotation pairs · 10,389 bounding boxes · 1 class (`worker`)**

![12 张井下作业人员检测样例，绿色框表示作业人员](overview.jpg)

## 在线预览与下载 · Browse and download

点击编号范围即可查看该组的 500 张缩略图，放大后可按编号查找图片。各 ZIP 包可独立解压。**获取完整数据集请下载全部 12 个 ZIP 包，解压到同一目录**。GitHub 的 “Code → Download ZIP” 仅包含预览、索引和说明。

Select a range to see all 500 annotated thumbnails in that group. Download and extract all 12 archives into the same directory for the complete dataset. The original images have no added boxes or index numbers.

| 预览编号 / Preview | 原图与标注 / Download | 大小 / Size |
|:---|:---|---:|
| [0001–0500](preview-01.jpg) | [dataset-01.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-01.zip) | 178.6 MB |
| [0501–1000](preview-02.jpg) | [dataset-02.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-02.zip) | 176.3 MB |
| [1001–1500](preview-03.jpg) | [dataset-03.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-03.zip) | 170.8 MB |
| [1501–2000](preview-04.jpg) | [dataset-04.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-04.zip) | 179.8 MB |
| [2001–2500](preview-05.jpg) | [dataset-05.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-05.zip) | 216.9 MB |
| [2501–3000](preview-06.jpg) | [dataset-06.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-06.zip) | 181.9 MB |
| [3001–3500](preview-07.jpg) | [dataset-07.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-07.zip) | 197.9 MB |
| [3501–4000](preview-08.jpg) | [dataset-08.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-08.zip) | 311.9 MB |
| [4001–4500](preview-09.jpg) | [dataset-09.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-09.zip) | 168.5 MB |
| [4501–5000](preview-10.jpg) | [dataset-10.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-10.zip) | 149.2 MB |
| [5001–5500](preview-11.jpg) | [dataset-11.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-11.zip) | 149.0 MB |
| [5501–6000](preview-12.jpg) | [dataset-12.zip](https://github.com/pan700/HEAD-DETR-data/releases/download/v1.0.1/dataset-12.zip) | 160.6 MB |

## 数据结构 · File layout

```text
dataset/
├── images/         5,996 JPG + 4 PNG
└── lables/         6,000 TXT annotations + classes.txt
```

- 原始目录名为 `lables`，类别文件 `classes.txt` 在第 12 包中。若训练工具要求 `labels`，请在本地副本中调整目录名。
- 每行标注包含 `class_id x_center y_center width height`，类别 `0` 表示 `worker`，四个坐标值按图像宽高归一化。
- [index.csv](index.csv) 中的 `image_id` 对应预览编号，`zip_part` 对应压缩包编号，`box_count` 为框数。

## 版本说明 · Release notes

v1.0.1 已修正第 12 包中编号 5997 的标注文件名，保留原图和 4 个框的坐标。全部 6,000 张图像均有同名标注。

已下载 v1.0.0 的用户只需在 `dataset/lables/` 中将 `05e39759ded4c5210594f5e9851ccecb.txt` 重命名为 `e4fa9f9450986036e245b6eb1b06a077.txt`，无需重新下载。第 1 至 11 包保持不变。

Version 1.0.1 corrects the annotation filename for image 5997 in archive 12. All 6,000 images now have matching annotation files. The images and box coordinates are unchanged. If you have already extracted v1.0.0, rename the file as shown above. No new download is needed.
