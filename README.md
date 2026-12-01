# Phase 3: Mạng neural trong nhận dạng ảnh

| Bài | Notebook | Mô hình | Dữ liệu |
|---|---|---|---|
| 3.1 | `3_1_CNN_CIFAR10.ipynb` | CNN tự xây dựng | CIFAR-10 |
| 3.2 | `3_2_ViT_CIFAR100.ipynb` | ViT-B/16 pre-train ImageNet-21k (Hugging Face) | CIFAR-100 |

## Cách chạy
1. Mở notebook trên Google Colab hoặc Kaggle.
2. Bật GPU (Kaggle: bật thêm Internet).
3. Chọn Run all.

## Kết quả (điền sau khi chạy)
| Mô hình | Tập dữ liệu | Epoch | Top-1 (test) | Top-5 (test) |
|---|---|---|---|---|
| CNN | CIFAR-10 | 30 | | - |
| ViT-B/16 | CIFAR-100 | 3 | | |

Hai mô hình chạy trên hai tập dữ liệu khác nhau nên không so sánh trực tiếp độ chính xác.

## Tài liệu tham khảo
- Dosovitskiy et al., *An Image is Worth 16x16 Words*: https://arxiv.org/abs/2010.11929
- Mô hình: https://huggingface.co/google/vit-base-patch16-224-in21k
- CIFAR: https://www.cs.toronto.edu/~kriz/cifar.html
