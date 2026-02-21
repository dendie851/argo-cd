# Tutorial ArgoCD dengan GitOps

## Latar Belakang: Mengapa GitOps Diperlukan?

Dalam praktik deployment tradisional, tim DevOps sering menghadapi berbagai masalah: tidak ada audit trail yang jelas (siapa yang deploy apa dan kapan?), configuration drift akibat perubahan manual yang tidak terdokumentasi, kesulitan rollback saat terjadi bug di production, dan inkonsistensi konfigurasi antara environment. GitOps hadir sebagai solusi dengan menjadikan Git sebagai single source of truth untuk semua konfigurasi infrastruktur. Dengan ArgoCD, setiap perubahan tercatat di Git, rollback menjadi semudah `git revert`, dan sistem secara otomatis memastikan state di cluster selalu sesuai dengan yang didefinisikan di Git (self-healing). Hasilnya: deployment lebih cepat, aman, dan dapat diandalkan.

---


## Daftar Isi

1. [Pendahuluan](#1-pendahuluan)
   - 1.1 [Apa itu GitOps?](#11-apa-itu-gitops)
   - 1.2 [Apa itu ArgoCD?](#12-apa-itu-argocd)
   - 1.3 [Cara Kerja ArgoCD](#13-cara-kerja-argocd)
2. [Persiapan Environment](#2-persiapan-environment)
   - 2.1 [Kebutuhan Sistem](#21-kebutuhan-sistem)
   - 2.2 [Setup Docker Desktop dengan Kubernetes](#22-setup-docker-desktop-dengan-kubernetes)
3. [Instalasi dan Konfigurasi ArgoCD](#3-instalasi-dan-konfigurasi-argocd)
   - 3.1 [Manajemen Kubernetes Cluster](#31-manajemen-kubernetes-cluster)
   - 3.2 [Instalasi ArgoCD](#32-instalasi-argocd)
   - 3.3 [Akses ArgoCD Dashboard](#33-akses-argocd-dashboard)
4. [Setup Kubernetes Dashboard](#4-setup-kubernetes-dashboard)
   - 4.1 [Instalasi Kubernetes Dashboard](#41-instalasi-kubernetes-dashboard)
   - 4.2 [Membuat Admin User](#42-membuat-admin-user)
   - 4.3 [Akses Dashboard](#43-akses-dashboard)
5. [Deploy Aplikasi dengan Manifest](#5-deploy-aplikasi-dengan-manifest)
   - 5.1 [Deploy NGINX Manual](#51-deploy-nginx-manual)
   - 5.2 [Verifikasi Deployment](#52-verifikasi-deployment)
6. [Setup Repository Gitea](#6-setup-repository-gitea)
   - 6.1 [Deploy Gitea dengan Docker Compose](#61-deploy-gitea-dengan-docker-compose)
   - 6.2 [Konfigurasi Repository](#62-konfigurasi-repository)
   - 6.3 [Clone dan Push Manifest](#63-clone-dan-push-manifest)
7. [Integrasi ArgoCD dengan Gitea](#7-integrasi-argocd-dengan-gitea)
   - 7.1 [Mendaftarkan Repository](#71-mendaftarkan-repository)
   - 7.2 [Membuat Aplikasi ArgoCD](#72-membuat-aplikasi-argocd)
   - 7.3 [Testing GitOps Workflow](#73-testing-gitops-workflow)

---

## 1. Pendahuluan

### 1.1 Apa itu GitOps?

**GitOps** adalah metodologi modern untuk mengelola infrastruktur dan aplikasi menggunakan Git sebagai single source of truth. Dengan GitOps:

- **Deklaratif**: Semua konfigurasi infrastruktur dan aplikasi ditulis dalam bentuk kode (Infrastructure as Code)
- **Version Control**: Setiap perubahan tercatat di Git dengan history lengkap
- **Automated Deployment**: Sistem secara otomatis mendeteksi perubahan di repository dan men-deploy ke environment
- **Self-Healing**: Jika ada perubahan manual di cluster, sistem akan otomatis mengembalikan ke state yang didefinisikan di Git

**Keuntungan GitOps:**
- ✅ Audit trail yang jelas untuk setiap perubahan
- ✅ Rollback mudah dengan Git revert
- ✅ Konsistensi antara environment
- ✅ Collaboration yang lebih baik melalui Pull Request
- ✅ Disaster recovery yang cepat

### 1.2 Apa itu ArgoCD?

**ArgoCD** adalah tool GitOps berbasis Kubernetes yang berfungsi sebagai Continuous Delivery (CD) tool. ArgoCD:

- 🔄 Memantau repository Git secara terus-menerus
- 🎯 Membandingkan state yang diinginkan (di Git) dengan state aktual (di Kubernetes)
- 🚀 Secara otomatis men-sync aplikasi ke state yang diinginkan
- 📊 Menyediakan UI dashboard untuk monitoring dan manajemen
- 🔐 Mendukung berbagai metode autentikasi dan authorization

**Fitur Utama ArgoCD:**
- Automated deployment dan sync
- Support untuk Helm, Kustomize, dan plain YAML
- Multi-cluster management
- SSO Integration
- RBAC (Role-Based Access Control)
- Webhook integration
- Health assessment
- Rollback capabilities

### 1.3 Cara Kerja ArgoCD

Berikut adalah arsitektur dan workflow ArgoCD dalam implementasi GitOps:

![Arsitektur ArgoCD](design/arsitekur.png)

**Penjelasan Arsitektur:**

1. **Source Code Repository (Gitea)**
   - Developer menyimpan manifest Kubernetes (YAML files) di Git repository
   - Gitea berfungsi sebagai Git server lokal untuk menyimpan konfigurasi aplikasi
   - Setiap perubahan pada manifest akan terdeteksi oleh ArgoCD

2. **Environment Local DevOps**
   - Developer melakukan push manifest YAML ke repository Gitea
   - Manifest berisi definisi deployment, service, dan resource Kubernetes lainnya

3. **Container Registry (Docker Hub)**
   - Menyimpan Docker images yang akan di-deploy
   - ArgoCD akan menggunakan image dari registry ini saat deployment

4. **Environment Kubernetes**
   - **ArgoCD**: Berjalan sebagai aplikasi di dalam Kubernetes cluster
   - **Automatic Deploy**: ArgoCD secara otomatis mendeteksi perubahan di Git repository
   - **Kubernetes Cluster**: Target deployment untuk aplikasi

**Workflow GitOps dengan ArgoCD:**

```
┌─────────────┐      ┌──────────────┐      ┌─────────────────┐
│  Developer  │─────▶│ Git (Gitea)  │◀────▶│     ArgoCD      │
└─────────────┘      └──────────────┘      └─────────────────┘
     Push                 Monitor                    │
   Manifest                                          │ Deploy
                                                     ▼
                                            ┌─────────────────┐
                                            │   Kubernetes    │
                                            │     Cluster     │
                                            └─────────────────┘
```

**Proses Step-by-Step:**
1. Developer membuat/mengubah manifest Kubernetes (deployment.yaml, service.yaml, dll)
2. Developer push perubahan ke Git repository (Gitea)
3. ArgoCD mendeteksi ada perubahan di repository (auto-detection)
4. ArgoCD membandingkan state di Git dengan state di Kubernetes
5. Jika ada perbedaan, ArgoCD otomatis men-sync (deploy) ke Kubernetes
6. Kubernetes menjalankan aplikasi sesuai manifest yang baru
7. ArgoCD terus memantau dan memastikan state tetap sesuai dengan Git (self-healing)

---

## 2. Persiapan Environment

### 2.1 Kebutuhan Sistem

Sebelum memulai, pastikan sistem Anda memenuhi spesifikasi berikut:

**Hardware Requirements:**
- **RAM**: Minimum 8 GB (Recommended 16 GB)
- **Storage**: Minimum 5 GB ruang kosong untuk:
  - Instalasi awal images: ~1-2 GB
  - Data runtime & logs: ~500 MB - 1 GB
  - Total aman: 3-5 GB
- **CPU**: Minimum 4 cores

**Software Requirements:**
- Docker Desktop (latest version)
- Kubernetes enabled di Docker Desktop
- Git client
- Web browser (Chrome/Firefox/Edge)

**Estimasi Penggunaan Storage:**

Menjalankan Kubernetes di Docker Desktop memang cukup "makan" tempat, tapi biasanya yang paling terasa adalah penggunaan RAM dibandingkan storage SSD/Harddisk.

- **Instalasi Awal (Images)**: Saat pertama kali klik Apply & Restart, Docker akan mengunduh berbagai system images (seperti kube-apiserver, etcd, coredns, dll). Ini biasanya memakan sekitar **1 GB sampai 2 GB**.

- **Data Runtime & Logs**: Seiring berjalannya waktu, Kubernetes akan menyimpan logs dan data internal. Jika hanya untuk belajar (cluster kosong), tambahannya sangat kecil, mungkin hanya sekitar **500 MB - 1 GB**.

- **Total Aman**: Siapkan ruang kosong sekitar **3 GB hingga 5 GB** di drive instalasi Docker agar prosesnya lancar tanpa kendala disk full.

### 2.2 Setup Docker Desktop dengan Kubernetes

#### Langkah 1: Buka Docker Desktop Settings

![Docker Desktop Settings](ss/1-docker-setup-kubernetas.png)

Buka Docker Desktop dan klik icon **Settings** (gear icon) untuk masuk ke menu konfigurasi.

#### Langkah 2: Enable Kubernetes

![Enable Kubernetes](ss/2-docker-setup-kubernetas.png)

1. Pilih menu **Kubernetes** di sidebar kiri
2. Centang opsi **Enable Kubernetes**
3. Pilih **Kubernetes** sebagai default orchestrator
4. Klik **Apply & Restart**

Docker Desktop akan mulai mengunduh dan menginstal komponen Kubernetes. Proses ini membutuhkan waktu beberapa menit tergantung kecepatan internet.

#### Langkah 3: Verifikasi Instalasi

![Kubernetes Running](ss/3-docker-setup-kubernetas.png)

Setelah restart selesai, Anda akan melihat indikator hijau di bagian bawah Docker Desktop yang menandakan Kubernetes sudah running.

#### Langkah 4: Cek Status di Terminal

![Kubernetes Status](ss/4-docker-setup-kubernetas.png)

Buka terminal dan jalankan perintah untuk memverifikasi Kubernetes sudah berjalan dengan baik.

#### Langkah 5: Verifikasi Cluster Info

![Cluster Info](ss/5-docker-setup-kubernetas.png)

Gunakan kubectl untuk melihat informasi cluster dan memastikan semua komponen berjalan normal.

---

## 3. Instalasi dan Konfigurasi ArgoCD

### 3.1 Manajemen Kubernetes Cluster

#### Melihat Daftar Cluster

Untuk melihat semua cluster yang tersedia:

```bash
kubectl config get-contexts
```

![Current Cluster](ss/9-docker-kubernetas-current-cluster.png)

Perintah ini menampilkan daftar semua Kubernetes context yang terkonfigurasi di sistem Anda.

#### Memilih Cluster

Untuk beralih ke cluster Docker Desktop:

```bash
kubectl config use-context docker-desktop
```

#### Cek Cluster Aktif

Untuk memverifikasi cluster yang sedang aktif:

```bash
kubectl config current-context
```

Output akan menampilkan `docker-desktop` jika Anda menggunakan Kubernetes dari Docker Desktop.

### 3.2 Instalasi ArgoCD

#### Langkah 1: Membuat Namespace ArgoCD

![Show Namespace](ss/7-docker-kubernetas-show-namespace.png)

Pertama, lihat namespace yang sudah ada dengan perintah:

```bash
kubectl get namespace
```

Kemudian buat namespace khusus untuk ArgoCD:

```bash
kubectl create namespace argocd
```

![Create Namespace dan Install ArgoCD](ss/8-docker-kubernetas-create-name-space-install-argo-cd.png)

Namespace adalah cara Kubernetes untuk memisahkan resources dalam satu cluster. Dengan membuat namespace `argocd`, semua komponen ArgoCD akan terisolasi dari aplikasi lain.

#### Langkah 2: Install ArgoCD

Jalankan perintah berikut untuk menginstall ArgoCD:

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

![ArgoCD Installation](ss/6-docker-argo-cd-install.png)

Perintah ini akan:
- Mengunduh manifest instalasi ArgoCD terbaru
- Membuat semua resources yang diperlukan (Deployments, Services, ConfigMaps, dll)
- Men-deploy ArgoCD ke namespace `argocd`

Proses instalasi membutuhkan waktu beberapa menit untuk mengunduh images dan membuat pods.

#### Langkah 3: Verifikasi Instalasi

![ArgoCD Running](ss/10-docker-kubernetas-argo-cd-running.png)

Cek status pods ArgoCD untuk memastikan semua komponen berjalan:

```bash
kubectl get pods -n argocd
```

Tunggu hingga semua pods menunjukkan status `Running` dan `Ready 1/1`.

### 3.3 Akses ArgoCD Dashboard

#### Langkah 1: Mendapatkan Password Admin

Untuk login ke ArgoCD, Anda perlu mendapatkan password default yang di-generate otomatis:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
```

**Credentials Default:**
- Username: `admin`
- Password: (hasil dari perintah di atas, contoh: `0y9vsTTFtWGqqgqw`)

> **💡 Tips**: Simpan password ini di tempat yang aman atau segera ganti setelah login pertama kali.

#### Langkah 2: Port Forwarding

![Port Forwarding ArgoCD](ss/11-docker-kubernetas-argo-cd-openport.png)

ArgoCD server berjalan di dalam cluster dan tidak langsung accessible dari luar. Untuk mengaksesnya, gunakan port forwarding:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Perintah ini akan:
- Membuka port 8080 di localhost
- Meneruskan traffic ke service ArgoCD di port 443
- Terminal akan tetap running (jangan ditutup)

#### Langkah 3: Akses Dashboard

![ArgoCD Dashboard Login](ss/12-argo-cd-dashboard.png)

Buka browser dan akses:
```
http://127.0.0.1:8080
```

Login menggunakan credentials yang sudah didapatkan sebelumnya.

![ArgoCD Dashboard](ss/12-argo-cd.png)

Setelah login berhasil, Anda akan melihat dashboard ArgoCD yang menampilkan:
- Daftar aplikasi yang ter-deploy
- Status sync dan health
- Informasi cluster
- Menu untuk manajemen aplikasi dan settings

---

## 4. Setup Kubernetes Dashboard

Kubernetes Dashboard adalah web-based UI untuk manajemen cluster Kubernetes. Dashboard ini memudahkan untuk melihat resources, logs, dan melakukan troubleshooting.

### 4.1 Instalasi Kubernetes Dashboard

Deploy Kubernetes Dashboard dengan perintah:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
```

![Kubernetes Dashboard](ss/13-kubernetas-gui.png)

Perintah ini akan menginstall semua komponen yang diperlukan untuk menjalankan Kubernetes Dashboard.

### 4.2 Membuat Admin User

#### Langkah 1: Membuat Service Account

![Create Admin User](ss/14-kubernetas-gui-create-admin.png)

Buat service account dengan nama `admin-user`:

```bash
kubectl create serviceaccount admin-user -n kubernetes-dashboard
```

Service account adalah identitas yang digunakan oleh aplikasi untuk berinteraksi dengan Kubernetes API.

#### Langkah 2: Membuat Cluster Role Binding

![Create Cluster Role Binding](ss/15-kubernetas-gui-create-cluster-role-binding.png)

Berikan akses cluster-admin ke service account:

```bash
kubectl create clusterrolebinding admin-user --clusterrole=cluster-admin --serviceaccount=kubernetes-dashboard:admin-user
```

Cluster role binding memberikan permission penuh (cluster-admin) kepada user untuk mengelola semua resources di cluster.

#### Langkah 3: Generate Token

Buat token untuk login ke dashboard:

```bash
kubectl -n kubernetes-dashboard create token admin-user
```

Token yang dihasilkan akan berbentuk JWT (JSON Web Token) yang panjang. Contoh:
```
eyJhbGciOiJSUzI1NiIsImtpZCI6IlNUQlo5TGhVc0xwZ3FhQnVTRE1zZjZheUFxRkZETWdPU0NBZDFmWlZBSDgifQ...
```

> **⚠️ Penting**: Token ini bersifat sementara. Untuk membuat token baru, jalankan kembali perintah di atas.

### 4.3 Akses Dashboard

#### Langkah 1: Jalankan Proxy

![Kubectl Proxy](ss/16-kubernetas-gui-proxy.png)

Jalankan kubectl proxy untuk membuka akses ke dashboard:

```bash
kubectl proxy
```

![Proxy Running](ss/16-kubernetas-gui-proxy-2.png)

Output akan menampilkan:
```
Starting to serve on 127.0.0.1:8001
```

#### Langkah 2: Buka Dashboard

Akses dashboard melalui URL berikut:
```
http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
```

Pilih opsi **Token** dan paste token yang sudah di-generate sebelumnya.

#### Langkah 3: Explore Dashboard

![Kubernetes Dashboard - ArgoCD Pods](ss/16-kubernetas-gui-pod-argo-cd.png)

Setelah login, Anda dapat:
- Melihat semua pods yang berjalan (termasuk ArgoCD pods)
- Monitoring resource usage (CPU, Memory)
- Melihat logs dari pods
- Mengelola deployments, services, dan resources lainnya
- Troubleshooting issues

Dashboard menampilkan semua pods ArgoCD yang berjalan di namespace `argocd`, termasuk:
- argocd-application-controller
- argocd-dex-server
- argocd-redis
- argocd-repo-server
- argocd-server

---

## 5. Deploy Aplikasi dengan Manifest

Sebelum menggunakan GitOps, mari kita coba deploy aplikasi secara manual untuk memahami cara kerja Kubernetes manifest.

### 5.1 Deploy NGINX Manual

#### Membuat Manifest File

Buat file `nginx-deployment.yaml` dengan konten berikut:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```

#### Apply Manifest

![Apply NGINX Deployment](ss/17-kubernetas%20-apply-nginx.png)

Deploy NGINX ke cluster dengan perintah:

```bash
kubectl apply -f nginx-deployment.yaml -n default
```

![Apply NGINX Output](ss/18-kubernetas%20-apply-nginx-2.png)

Perintah ini akan:
- Membuat Deployment dengan 3 replicas NGINX
- Membuat Service untuk expose NGINX
- Deploy ke namespace `default`

### 5.2 Verifikasi Deployment

#### Cek Pods

![NGINX Pods Running](ss/19-kubernetas%20-apply-nginx-3.png)

Verifikasi bahwa pods NGINX sudah berjalan:

```bash
kubectl get pods -n default
```

Anda akan melihat 1 pods NGINX dengan status `Running`.

#### Cek Services

![NGINX Service](ss/19-kubernetas%20-apply-nginx-4.png)

Lihat service yang sudah dibuat:

```bash
kubectl get svc -n default
```

Service `nginx-service` akan menampilkan EXTERNAL-IP untuk akses dari luar cluster.

#### Verifikasi di Docker Desktop

![Docker Containers](ss/20-docker-check-kontainer-kubernetas-running.png)

Anda juga dapat melihat containers yang berjalan di Docker Desktop. Setiap pod Kubernetes akan muncul sebagai container di Docker.

---

## 6. Setup Repository Gitea

Gitea adalah self-hosted Git service yang ringan dan mudah digunakan. Kita akan menggunakan Gitea sebagai repository untuk menyimpan manifest Kubernetes.

### 6.1 Deploy Gitea dengan Docker Compose

#### Membuat docker-compose.yaml

Buat file `docker-compose.yaml` untuk Gitea:

```yaml
version: "3"

services:
  gitea:
    image: gitea/gitea:latest
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
    restart: always
    volumes:
      - ./gitea:/data
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "3001:3000"
      - "222:22"
```

#### Deploy Gitea

Jalankan Gitea dengan Docker Compose:

```bash
docker-compose up -d
```

Akses Gitea di browser:
```
http://localhost:3001
```

### 6.2 Konfigurasi Repository

#### Langkah 1: Setup Gitea

![Gitea Setup](ss/21-repostiory-gittea.png)

Saat pertama kali akses, Gitea akan menampilkan halaman initial configuration. Lakukan setup awal:
- Database: SQLite (default)
- Server Domain: localhost
- SSH Port: 222
- HTTP Port: 3001
- Buat admin account

#### Langkah 2: Buat Repository Baru

![Create Repository](ss/21-repostiory-gittea-2.png)

Setelah login, buat repository baru:
1. Klik tombol **+** di pojok kanan atas
2. Pilih **New Repository**
3. Isi nama repository: `my-gitops-infra`
4. Pilih **Public** atau **Private**
5. Klik **Create Repository**

![Repository Created](ss/21-repostiory-gittea-3.png)

Repository berhasil dibuat dan siap untuk menyimpan manifest Kubernetes.

### 6.3 Clone dan Push Manifest

#### Langkah 1: Clone Repository

![Clone Repository](ss/21-repostiory-gittea-cloning-4.png)

Clone repository ke local:

```bash
git clone http://localhost:3001/dendie/my-gitops-infra.git
cd my-gitops-infra
```

#### Langkah 2: Buat Struktur Folder

![Repository Structure](ss/21-repostiory-gittea-cloning-5.png)

Buat folder untuk menyimpan manifest aplikasi:

```bash
mkdir nginx-app
cd nginx-app
```

#### Langkah 3: Tambahkan Manifest

Buat file `deployment.yaml` di folder `nginx-app`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```

#### Langkah 4: Push ke Repository

![Push to Gitea](ss/23-repostiory-gittea-cloning-6.png)

Commit dan push manifest ke Gitea:

```bash
git add .
git commit -m "Add nginx deployment manifest"
git push origin main
```

Manifest Kubernetes sekarang sudah tersimpan di Git repository dan siap untuk di-deploy oleh ArgoCD.

---

## 7. Integrasi Gitea ArgoCD Kubernetes 

Sekarang kita akan mengintegrasikan ArgoCD dengan Gitea untuk mengimplementasikan GitOps workflow.

### 7.1 Mendaftarkan Repository

#### Langkah 1: Buka Settings Repository

![ArgoCD Settings](ss/24-argocd-to-repo-gitea.png)

Di ArgoCD Dashboard:
1. Klik menu **Settings** (icon gerigi)
2. Pilih **Repositories**
3. Klik tombol **+ CONNECT REPO**

#### Langkah 2: Konfigurasi Koneksi

![Connect Repository](ss/24-argocd-to-repo-gitea-2.png)

Isi form koneksi repository:

**Connection Method**: Via HTTPS

**Repository Details:**
- **Type**: git
- **Project**: default
- **Repository URL**: `http://host.docker.internal:3001/dendie/my-gitops-infra.git`
  
  > **💡 Tips**: Gunakan `host.docker.internal` untuk akses dari container ke localhost

- **Username**: (isi jika repository private)
- **Password**: (isi jika repository private)

Klik **CONNECT**

#### Langkah 3: Verifikasi Koneksi

![Repository Connected](ss/25-argocd-to-repo-gitea-succes-connect-3.png)

Setelah berhasil connect, repository akan muncul di daftar dengan status:
- **Connection Status**: Successful (hijau)
- **Last Sync**: Timestamp terakhir sync

ArgoCD sekarang dapat membaca manifest dari repository Gitea.

### 7.2 Membuat Aplikasi ArgoCD

#### Langkah 1: Login ke ArgoCD Dashboard

![ArgoCD Dashboard Login](ss/12-argo-cd-dashboard.png)

Sebelum membuat aplikasi, pastikan Anda sudah login ke ArgoCD Dashboard di `http://127.0.0.1:8080` menggunakan credentials admin.

![ArgoCD Dashboard](ss/12-argo-cd.png)

Setelah login berhasil, Anda akan melihat dashboard ArgoCD yang menampilkan:
- Daftar aplikasi (masih kosong jika baru pertama kali)
- Menu **Applications** untuk membuat aplikasi baru
- Menu **Settings** untuk konfigurasi repository dan cluster

#### Langkah 2: Konfigurasi Source Repository

![New Application](ss/26-argocd-to-repo-gitea-apps.png)

Di ArgoCD Dashboard:
1. Klik menu **Applications**
2. Klik tombol **+ NEW APP**

Form konfigurasi aplikasi akan muncul. Kita akan mengisi bagian **Source** terlebih dahulu.

![Application Source Configuration](ss/27-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas.png)

**Konfigurasi Source (Repository Git):**

Pada bagian **Source**, isi konfigurasi berikut:
- **Repository URL**: Pilih repository Gitea yang sudah didaftarkan sebelumnya
  - URL: `http://host.docker.internal:3001/dendie/my-gitops-infra.git`
- **Revision**: `main` (atau `master` sesuai branch default)
- **Path**: `nginx-app` (folder yang berisi manifest Kubernetes)

ArgoCD akan otomatis mendeteksi file YAML manifest di folder `nginx-app` yang berisi:
- `deployment.yaml` - Definisi deployment NGINX
- `service.yaml` - Definisi service untuk expose NGINX

**Isi juga General Settings:**
- **Application Name**: `nginx-belajar`
- **Project**: `default`
- **Sync Policy**: `Automatic`
  - ✅ Centang **PRUNE RESOURCES** (hapus resource yang tidak ada di Git)
  - ✅ Centang **SELF HEAL** (auto-sync jika ada perubahan manual)

#### Langkah 3: Konfigurasi Destination Kubernetes

![Application Destination Configuration](ss/27-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas.png)

**Konfigurasi Destination (Target Deployment):**

Pada bagian **Destination**, tentukan cluster Kubernetes mana yang akan menjadi target deployment:

- **Cluster URL**: `https://kubernetes.default.svc` 
  - Ini adalah cluster Kubernetes lokal yang berjalan di Docker Desktop
- **Namespace**: `default`
  - Namespace di Kubernetes tempat aplikasi akan di-deploy

Setelah semua konfigurasi terisi:
1. Review kembali semua setting (Source dan Destination)
2. Klik tombol **CREATE** di bagian atas

#### Langkah 4: Monitoring Deployment Workflow (Git → ArgoCD → Kubernetes → Browser)

![Application Created](ss/29-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas-3.png)

**A. ArgoCD Membaca dari Git**

Setelah klik **CREATE**, ArgoCD akan:
1. ✅ Membaca manifest dari repository Gitea (`nginx-app/deployment.yaml`)
2. ✅ Parsing file YAML untuk mendapatkan konfigurasi deployment
3. ✅ Membandingkan dengan state yang ada di Kubernetes cluster

![Application Syncing](ss/30-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas-4.png)

**B. ArgoCD Men-deploy ke Kubernetes**

ArgoCD mulai proses synchronization:
- **Status**: Syncing → Synced (ArgoCD sedang men-deploy ke Kubernetes)
- **Health**: Progressing → Healthy (Aplikasi sedang di-deploy dan berjalan)

Proses yang terjadi:
1. ArgoCD mengirim manifest ke Kubernetes API
2. Kubernetes membuat Deployment dengan 3 replicas NGINX
3. Kubernetes membuat Service untuk expose NGINX
4. Kubernetes membuat Pods sesuai jumlah replicas

![Application Details](ss/31-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas-4.png)

**C. Verifikasi di ArgoCD Dashboard**

Klik pada aplikasi `nginx-belajar` untuk melihat detail deployment.

Dashboard akan menampilkan:
- **Sync Status**: Synced (hijau) - Artinya state di Git sama dengan state di Kubernetes
- **Health Status**: Healthy (hijau) - Artinya aplikasi berjalan dengan baik
- **Resources**: Visualisasi semua resource yang ter-deploy:
  - 📦 **Deployment**: nginx-deployment
  - 🌐 **Service**: nginx-service  
  - 🔄 **ReplicaSet**: Mengelola pods
  - 🟢 **Pods**: 3 pods NGINX yang berjalan
- **Resource Tree**: Hierarki hubungan antar resources

**D. Verifikasi di Kubernetes**

Cek pods yang berjalan di Kubernetes:

```bash
kubectl get pods -n default
```

Output:
```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          2m
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          2m
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          2m
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          2m

```

Cek service:

```bash
kubectl get svc -n default
```

Output akan menampilkan `nginx-service` dengan EXTERNAL-IP (localhost untuk Docker Desktop).

**E. Akses NGINX di Browser**

Untuk mengakses NGINX yang sudah ter-deploy:

1. Dapatkan port dari service:
```bash
kubectl get svc nginx-service -n default
```

2. Jika menggunakan LoadBalancer di Docker Desktop, akses:
```
http://localhost:80
```

Atau gunakan port-forward:
```bash
kubectl port-forward svc/nginx-service -n default 8081:80
```

Kemudian buka browser:
```
http://localhost:8081
```

Anda akan melihat halaman **"Welcome to nginx!"** yang menandakan deployment berhasil.

**📊 Ringkasan Workflow:**

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│   Git    │───▶│  ArgoCD  │───▶│Kubernetes│───▶│ Browser  │
│ (Gitea)  │    │          │    │          │    │  (NGINX) │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
   Manifest      Auto-Detect     Deploy Pods     Access App
   YAML Files    & Sync          & Services      via HTTP
```

**Proses Lengkap:**
1. 📝 **Git (Gitea)**: Menyimpan manifest YAML (deployment.yaml)
2. 🔄 **ArgoCD**: Membaca manifest, membandingkan state, dan men-sync
3. ☸️ **Kubernetes**: Menjalankan pods NGINX sesuai manifest
4. 🌐 **Browser**: User dapat akses aplikasi NGINX yang sudah running

### 7.3 Testing GitOps Workflow

#### Langkah 1: Ubah Manifest di Git

![GitOps Test](ss/28-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas-2.png)

Untuk menguji GitOps workflow, ubah manifest di repository:

```bash
cd my-gitops-infra/nginx-app
# Edit deployment.yaml, ubah replicas dari 2 menjadi 4
git add .
git commit -m "Scale nginx to 4 replicas"
git push origin main
```

#### Langkah 2: ArgoCD Auto-Detect Changes

Karena sync policy diset ke **Automatic**, ArgoCD akan:
1. Mendeteksi perubahan di Git (dalam beberapa detik)
2. Membandingkan dengan state di cluster
3. Otomatis men-sync perubahan
4. Scale pods dari 3 menjadi 5

#### Langkah 3: Verifikasi

Cek di ArgoCD Dashboard atau kubectl:

```bash
kubectl get pods -n default
```

Anda akan melihat 5 pods NGINX berjalan, sesuai dengan manifest di Git.

#### Testing Self-Healing

Coba hapus pod secara manual:

```bash
kubectl delete pod nginx-deployment-xxxxx -n default
```

ArgoCD akan mendeteksi perbedaan dan otomatis membuat pod baru untuk memastikan jumlah replicas tetap 5 (self-healing).

---

## Kesimpulan

Selamat! Anda telah berhasil mengimplementasikan GitOps workflow dengan ArgoCD. Berikut yang telah dipelajari:

✅ **GitOps Fundamentals**
- Konsep GitOps dan keuntungannya
- Git sebagai single source of truth
- Automated deployment dan self-healing

✅ **ArgoCD Setup**
- Instalasi ArgoCD di Kubernetes
- Konfigurasi dashboard dan akses
- Manajemen aplikasi melalui UI

✅ **Kubernetes Management**
- Setup Kubernetes di Docker Desktop
- Deploy aplikasi dengan manifest
- Monitoring dengan Kubernetes Dashboard

✅ **GitOps Implementation**
- Setup Gitea sebagai Git server
- Integrasi ArgoCD dengan Git repository
- Automated sync dan deployment
- Testing GitOps workflow

**Best Practices:**
- 📝 Selalu commit manifest ke Git sebelum deploy
- 🔄 Gunakan automatic sync untuk environment development
- 🔒 Gunakan manual sync untuk production
- 📊 Monitor health dan sync status secara berkala
- 🏷️ Gunakan Git tags untuk versioning
- 🔐 Implementasikan RBAC untuk production environment

**Next Steps:**
- Explore Helm charts integration
- Implement multi-environment (dev, staging, prod)
- Setup notification webhooks
- Implement SSO authentication
- Explore multi-cluster management

---

**Referensi:**
- [ArgoCD Official Documentation](https://argo-cd.readthedocs.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [GitOps Principles](https://opengitops.dev/)
- [Gitea Documentation](https://docs.gitea.io/)

---

*Tutorial ini dibuat berdasarkan praktik hands-on dengan ArgoCD, Kubernetes, dan Gitea. Semua screenshot diambil dari implementasi aktual.*