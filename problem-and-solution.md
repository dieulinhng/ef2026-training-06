Khi làm việc trong mạng nội bộ của công ty, hệ thống sử dụng một cổng bảo mật (Proxy hoặc Firewall) để giám sát lưu lượng mạng. Do vậy, việc dùng các công cụ như Python (pip), gcloud CLI, các công cụ này sẽ kiểm tra chứng chỉ bảo mật (SSL/TLS). Vì mạng công ty đã thay đổi chứng chỉ gốc bằng chứng chỉ nội bộ của công ty, các công cụ trên không nhận diện được và sẽ chặn kết nối để bảo vệ.

# Root Cause
Các công cụ/ngôn ngữ lập trình thường sử dụng một danh sách các chứng chỉ uy tín mặc định đi kèm (gọi là CA Bundle).
- Do chứng chỉ nội bộ của công ty (Company Root CA) không nằm trong danh sách mặc định này.
- Hệ thống sẽ báo các lỗi dạng: `SSL: CERTIFICATE_VERIFY_FAILED, self-signed certificate in certificate chain`, port 443.

# Solution
Để khắc phục thì cần cấu hình cho Windows biết rằng: "Hãy tin tưởng và sử dụng chứng chỉ của công ty khi kiểm tra bảo mật SSL".

- Bước 1: Tải chứng chỉ của công ty
    - Xuất (export) chứng chỉ bảo mật của công ty  ra một file có đuôi `.pem`
    - Lưu file vào máy
- Bước 2: Chạy lệnh cấu hình biến môi trường
    - Mở PowerShell
    - 
`
[Environment]::SetEnvironmentVariable("REQUESTS_CA_BUNDLE", "C:\company-root.pem", "User")
[Environment]::SetEnvironmentVariable("SSL_CERT_FILE", "C:\company-root.pem", "User")
`
    - Tắt hoàn toàn VSCode
    - Mở lại VSCode bằng cmd `code .`