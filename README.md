# 🚀 EF2026 - Training 06

## Cấu trúc dự án

```text
├── docs/
│   └── problem-and-solution.md  # Tài liệu ghi lại các lỗi gặp phải và cách xử lý
├── notebook/
│   └── homework.ipynb           # File Jupyter Notebook làm bài tập
├── .gitignore
├── README.md                    # Hướng dẫn cấu hình môi trường
└── TODO.md                      # Danh sách các việc cần làm
```

## 1. Tạo Virtual Environment (venv)

Sử dụng công cụ `uv` để khởi tạo môi trường ảo:

```bash
uv venv myenv --python 3.14.6
```
## 2. Kích hoạt Virtual Environment (venv)
Trên macOS / Linux:
```bash
source myenv/bin/activate
```

Trên Windows:
```bash
source myenv/Scripts/activate
```

## 3. Cấu hình Jupyter Kernel
Cài đặt ipykernel và liên kết môi trường ảo này vào Jupyter Notebook/Lab:

```bash
# Cài đặt ipykernel vào môi trường ảo
uv pip install ipykernel

# Đăng ký kernel với Jupyter
python -m ipykernel install --user --name=myenv --display-name "Python (myenv)"
```

## 4. Cài đặt và Liên kết Google Cloud CLI (gcloud)

* **Bước 4.1:** Cài đặt bộ công cụ Google Cloud SDK (tham khảo tại [đây](https://docs.cloud.google.com/sdk/docs/install-sdk))
* **Bước 4.2:** Xác thực tài khoản và cấu hình Project

  * Đăng nhập tài khoản Google:
    ```bash
    gcloud auth login
    ```

  * Cấu hình Project mặc định làm việc:
    ```bash
    gcloud config set project ID_CỦA_PROJECT
    ```

  * Tạo thông tin xác thực ứng dụng mặc định (ADC):
    ```bash
    gcloud auth application-default login
    ```

* **Bước 4.3:** Cài đặt các thư viện Python cần thiết cho việc kết nối BigQuery, xử lý dữ liệu và trực quan hóa:
  ```bash
  uv pip install google-cloud-bigquery pandas db-dtypes matplotlib seaborn