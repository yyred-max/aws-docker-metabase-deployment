# AWS EC2 Docker Metabase Deployment

Arsitektur Infrastructure as Code (IaC) untuk menjalankan Business Intelligence (**Metabase**) menggunakan **Docker Compose**, database **PostgreSQL**, dan reverse proxy **Caddy** di atas **AWS EC2 Ubuntu 24.04 LTS**.

## Komponen Layanan
- **Caddy (`caddy_proxy`)**: Reverse proxy web server pada port 80 & 443.
- **PostgreSQL (`metabase_db`)**: Penyimpanan database aplikasi Metabase.
- **Metabase (`metabase_app`)**: Platform analitik & visualisasi data.
