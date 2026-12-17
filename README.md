# Phát hiện mũ bảo hộ trên công trường

Mô hình SSD kết hợp ResNet-50 và FPN, phát hiện đầu người trong ảnh công trường và cho biết người đó đội mũ màu gì hoặc không đội mũ.

![Kết quả dự đoán](images/predictions.jpg)

*Hàng trên: nhãn thật. Hàng dưới: kết quả của mô hình.*

## Dữ liệu

[GDUT-HWD](https://github.com/wujixiu/helmet-detection) gồm 3.174 ảnh và 18.893 đối tượng, 5 nhãn: `yellow`, `red`, `blue`, `white`, `none`.

| Train | Validation | Test |
|---|---|---|
| 1.429 | 158 | 1.587 |

## Mô hình

- Backbone ResNet-50 học sẵn trên ImageNet.
- FPN trên C3, C4, C5, thêm ba tầng P6, P7, P8.
- Đầu dự đoán SSD trên 6 tầng, khung mẫu nhỏ nhất khoảng 15 px.
- Ảnh vào 512×512, tổng 28,66 triệu tham số.

## Kết quả

AP@0.5 (%) trên tập test:

| Mô hình | yellow | red | blue | white | none | mAP |
|---|---|---|---|---|---|---|
| Faster R-CNN* | 69,57 | 60,95 | 70,80 | 68,03 | 59,01 | 65,67 |
| SSD512* | 88,16 | 80,57 | 86,15 | 85,46 | 76,02 | 83,27 |
| SSD-RPA512* | 89,17 | 80,10 | 86,35 | 86,05 | 77,76 | **83,89** |
| SSD-ResNet50-FPN | 87,48 | 78,16 | 83,71 | 85,62 | 77,54 | 82,50 |

\* Số liệu công bố trong Wu et al. (2019).

Tốc độ 34,9 ảnh/giây trên GPU Tesla T4.

Mô hình còn bỏ sót nhiều đầu người nhỏ ở xa: ở ngưỡng tin cậy 0,5, recall của vật nhỏ là 57,7%, trong khi vật lớn là 91,5%.

## Cách chạy

Mở `helmet_ssd_resnet50_fpn.ipynb` trên Kaggle, bật GPU T4 và Internet rồi chạy lần lượt các ô. Notebook tự tải dữ liệu. Huấn luyện 80 epoch mất khoảng 1 giờ.

## Tài liệu tham khảo

- J. Wu et al., "Automatic detection of hardhats worn by construction personnel: A deep learning approach and benchmark dataset", *Automation in Construction*, 2019.
- W. Liu et al., "SSD: Single Shot MultiBox Detector", ECCV 2016.
- T.-Y. Lin et al., "Feature Pyramid Networks for Object Detection", CVPR 2017.

Đồ án môn học, nhóm 2 người, Đại học Bách khoa Hà Nội.
