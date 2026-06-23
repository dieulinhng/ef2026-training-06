# EF2026 - Training 06
1. Tạo Virtual Environment (venv)
```bash
   python -m venv myenv --python 3.14.6
```
2. Kích hoạt venv
```bash
   source myenv/Scripts/activate
```
3. Cấu hình Jupyter Kernel để làm việc với file .ipynb
```bash
    pip install ipykernel

    python -m ipykernel install --user --name=myenv --display-name "Python (myenv)"
```
4. Cài đặt và Liên kết Google Cloud CLI (gcloud)
- Tải và cài đặt Google Cloud SDK (gcloud CLI)
- Đăng nhập tài khoản Google: 
```bash
    gcloud auth login
```
- Cấu hình Project mặc định:
```bash
gcloud config set project ID_CỦA_PROJECT
```
- Tạo thông tin xác thực ứng dụng mặc định (ADC):
```bash
gcloud auth application-default login
```
- Cài đặt thư viện kết nối BigQuery:
```bash
pip install google-cloud-bigquery pandas db-dtypes matplotlib seaborn
```