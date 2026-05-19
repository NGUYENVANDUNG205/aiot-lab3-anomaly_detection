# Lab 3 - Anomaly Detection & Event Intelligence cho chuỗi thời gian IoT

## 1. Giới thiệu

Project này xây dựng pipeline phát hiện bất thường cho dữ liệu IoT time-series.  
Hệ thống sử dụng Isolation Forest để sinh anomaly_score, sau đó chuyển kết quả qua Event Intelligence Layer để tạo event_type, severity, decision và safety_note.

## 2. Mục tiêu

- Phát hiện bất thường trong telemetry IoT.
- Tạo feature rolling, delta, z-score, stuck flag.
- Train model Isolation Forest.
- Đánh giá bằng Precision, Recall, F1-score, Confusion Matrix.
- Sinh anomaly_event_log.csv.
- Deploy API /detect-anomaly bằng FastAPI.

## 3. Dataset

Dataset sử dụng: Ambient Temperature System Failure từ Numenta Anomaly Benchmark.

Dữ liệu gồm:

- timestamp
- value
- label

Use-case ánh xạ: giám sát nhiệt độ phòng máy, phòng học thông minh, kho lạnh hoặc HVAC.

## 4. Cấu trúc project

```text
lab3_aiot_anomaly_event_intelligence_v3/
├─ data/
├─ notebooks/
├─ src/
│  ├─ download_data.py
│  ├─ train_anomaly.py
│  ├─ plot_results.py
│  ├─ app.py
│  ├─ test_api.py
│  ├─ test_api_local.py
│  └─ utils.py
├─ models/
├─ outputs/
├─ figures/
├─ requirements.txt
└─ README.md
5. Cài đặt
python -m venv .venv

Windows:

.venv\Scripts\activate

Cài thư viện:

pip install -r requirements.txt
6. Chạy pipeline
python src/download_data.py
python src/train_anomaly.py
python src/plot_results.py
python src/test_api_local.py
7. Kết quả model

Isolation Forest:

{
  "precision": 0.2401,
  "recall": 0.5675,
  "f1_score": 0.3374,
  "confusion_matrix": [[1529, 652], [157, 206]]
}

Nhận xét:

Model đã chạy đúng pipeline anomaly detection nhưng chất lượng chưa cao vì Precision và F1-score còn thấp. Model còn nhiều cảnh báo sai và vẫn bỏ sót một số anomaly thật. Tuy nhiên, project đã hoàn thành mục tiêu Lab 3: train model, sinh anomaly_score, tạo event log, severity, decision và deploy API.

8. Kết quả sinh ra
outputs/iforest_metrics.json
outputs/autoencoder_metrics.json
outputs/iforest_test_predictions.csv
outputs/autoencoder_test_predictions.csv
outputs/anomaly_event_log.csv
outputs/api_test_result.json

models/anomaly_model_bundle_iforest_v2.joblib
models/isolation_forest_iforest_v1.joblib
models/mlp_autoencoder_demo.joblib

figures/anomaly_detection_result.png
figures/anomaly_score_over_time.png
9. Chạy API

Chạy FastAPI:

cd src
uvicorn app:app --reload --host 127.0.0.1 --port 8000

Mở trình duyệt:

http://127.0.0.1:8000/docs

Các endpoint:

GET /health
GET /model-info
POST /detect-anomaly
10. Ý nghĩa API /detect-anomaly

API nhận lịch sử telemetry và trả về:

anomaly_score
threshold_used
is_anomaly
event_type
severity
decision
safety_note
11. Event Intelligence

Model chỉ sinh anomaly_score.
Hệ thống AIoT cần thêm Event Layer để chuyển anomaly_score thành:

event_type
severity
decision
explanation
safety_note

Điều này giúp hệ thống không điều khiển thiết bị trực tiếp khi anomaly cao mà cần rule an toàn hoặc kiểm tra của người vận hành.

12. Tác giả

Nguyễn Văn Dũng
Môn học: Triển khai, phát triển ứng dụng AI và IoT
