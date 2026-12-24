# AWS EC2 Docker Metabase Deployment

Arsitektur Infrastructure as Code (IaC) untuk menjalankan Business Intelligence (**Metabase**) menggunakan **Docker Compose**, database **PostgreSQL**, dan reverse proxy **Caddy** di atas **AWS EC2 Ubuntu 24.04 LTS**.

## Komponen Layanan
- **Caddy (`caddy_proxy`)**: Reverse proxy web server pada port 80 & 443.
- **PostgreSQL (`metabase_db`)**: Penyimpanan database aplikasi Metabase.
- **Metabase (`metabase_app`)**: Platform analitik & visualisasi data.



## 📸 Deployment Documentation

### 1. AWS EC2 Instance
Menampilkan instance EC2 yang digunakan untuk deployment.

![AWS EC2](screenshots/AWS_running.png)

### 2. SSH Connection
Proses menghubungkan server EC2 menggunakan SSH.

![SSH Connection](screenshots/aws1.png)

### 3. Firewall Configuration
Konfigurasi firewall menggunakan UFW.

![UFW Configuration](screenshots/aws2.png)

### 4. Docker Containers
Menampilkan container Metabase, PostgreSQL, dan Caddy yang berjalan.

![Docker Containers](screenshots/aws3.png)

### 5. Metabase Setup
Halaman awal instalasi Metabase.

![Metabase Setup](screenshots/aws4.png)

### 6. GitHub Repository
Repository project deployment.

![GitHub Repository](screenshots/aws5.png)
