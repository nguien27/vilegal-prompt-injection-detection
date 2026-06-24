# ViLegalGuard DX

Dự án nghiên cứu về phát hiện prompt injection trong hệ thống RAG (Retrieval-Augmented Generation) pháp luật tiếng Việt.

## Mô tả

ViLegalGuard DX là một hệ thống kết hợp nhiều mô hình máy học để phát hiện các cuộc tấn công prompt injection trong các ứng dụng pháp luật AI. Hệ thống sử dụng:

- **Model D4**: Mô hình machine learning truyền thống (word n-grams, TF-IDF)
- **XLM-RoBERTa**: Mô hình Transformer đa ngôn ngữ pre-trained
- **Hybrid Approach**: Kết hợp cả hai mô hình trên với các phương pháp:
  - Hybrid OR
  - Hybrid Weighted Fusion
  - Hybrid Stacking (Logistic Regression)

## Cấu trúc dự án

```
├── 08-d4-xlm-r.ipynb              # Notebook huấn luyện mô hình XLM-R đầy đủ và hybrid D4 + XLM-R
├── Bao_cao_bai_bao_ViLegalGuard_DX.docx  # Báo cáo chi tiết dự án
└── README.md                       # File này
```

## Dataset

Dự án sử dụng nhiều tập dữ liệu:

- **Original**: Dữ liệu gốc từ Notebook 01
- **Hard**: Dữ liệu tấn công khó từ Notebook 05
- **Enhanced**: Dữ liệu tăng cường từ Notebook 06
- **RAG Context**: Dữ liệu với context từ RAG

Tổng cộng:
- Train: 76,800 mẫu
- Validation: 9,600 mẫu
- Test sets: 6 tập test khác nhau

## Cấu hình XLM-R

```python
MAX_LENGTH = 512
BATCH_SIZE = 8
GRAD_ACCUM_STEPS = 2
MAX_EPOCHS = 30
EARLY_STOPPING_PATIENCE = 4
LEARNING_RATE = 2e-5
WEIGHT_DECAY = 0.01
USE_AMP = True
```

## Yêu cầu hệ thống

- Python 3.12+
- CUDA-compatible GPU (Tesla T4 hoặc tương đương)
- 16GB+ RAM
- 10GB+ GPU memory

## Thư viện cần thiết

```bash
pip install transformers accelerate sentencepiece pandas numpy scikit-learn joblib unidecode tqdm torch
```

## Cách sử dụng

1. Chuẩn bị dữ liệu từ các notebook trước (01-06)
2. Đảm bảo có các file:
   - `model_d_ensemble_bundle.joblib`
   - `train_v2.csv`, `val_v2.csv`, `test_v2.csv`
   - `hard_*.csv`
   - `enh_*.csv`
   - `hard_rag_predictions.csv`

3. Chạy notebook `08-d4-xlm-r.ipynb` trên Kaggle hoặc môi trường tương tự

## Kết quả

Notebook sẽ sinh ra:
- Checkpoint XLM-R tốt nhất
- Metrics đánh giá trên 6 test sets
- Predictions CSV files
- Confusion matrices
- Attack type analysis
- Các file zip chứa outputs

## Tác giả

Dự án thực hiện bởi nhóm nghiên cứu ViLegalGuard DX.

## Ghi chú

- Notebook được tối ưu hóa để chạy trên Kaggle với GPU Tesla T4
- Sử dụng mixed precision training (AMP) để tăng tốc
- Early stopping được áp dụng để tránh overfitting
- Sử dụng seed cố định (42) để đảm bảo reproducibility

## License

Dự án nghiên cứu học thuật.
