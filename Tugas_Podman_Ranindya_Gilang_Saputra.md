# TUGAS ARTIKEL

## TUTORIAL PENGGUNAAN PODMAN

### Disusun oleh:
**RANINDYA GILANG SAPUTRA**  
NIM: 185410147  
Universitas Teknologi Digital Indonesia  

---

# TUTORIAL PENGGUNAAN PODMAN

## Pendahuluan
Seiring dengan perkembangan teknologi informasi, penggunaan container dalam pengembangan perangkat lunak menjadi semakin populer. Container memberikan solusi untuk menjalankan aplikasi dalam lingkungan yang terisolasi sehingga memudahkan proses deployment dan portabilitas. Docker telah lama menjadi container engine yang dominan, namun saat ini muncul alternatif lain yaitu **Podman (Pod Manager)**, yang bersifat open-source dan dikembangkan oleh Red Hat. Podman menawarkan fitur yang lebih aman karena dapat berjalan tanpa daemon serta mendukung rootless container. Artikel ini akan membahas secara terperinci mulai dari konsep dasar, instalasi, perintah dasar, hingga penggunaan lanjutan Podman.

## Konsep Dasar Podman
Podman adalah container engine yang kompatibel dengan Docker CLI. Artinya, sebagian besar perintah Docker dapat dijalankan menggunakan Podman. Berbeda dengan Docker yang menggunakan daemon (dockerd), Podman bersifat daemonless. Setiap container yang dijalankan adalah proses anak dari pengguna yang menjalankannya. Selain itu, Podman juga mendukung pembuatan pod, yaitu sekelompok container yang berjalan dalam satu namespace jaringan. Konsep pod ini mirip dengan pod pada Kubernetes, sehingga Podman menjadi lebih fleksibel untuk pengembangan berbasis cloud-native.

## Instalasi Podman
Instalasi Podman dapat dilakukan pada berbagai sistem operasi. Berikut langkah instalasi pada sistem operasi yang umum digunakan:

| Sistem Operasi | Perintah Instalasi |
|----------------|--------------------|
| Ubuntu/Debian | `sudo apt update && sudo apt install -y podman` |
| Fedora | `sudo dnf install -y podman` |
| Arch Linux | `sudo pacman -S podman` |
| macOS (brew) | `brew install podman` |
| Windows (WSL2) | Gunakan package manager **scoop** atau **winget** |

## Menjalankan Container
Setelah instalasi berhasil, pengguna dapat langsung menjalankan container. Contoh sederhana untuk menjalankan container nginx adalah:

```bash
podman run -d -p 8080:80 nginx
```

Perintah tersebut menjalankan container nginx secara background (*detached mode*), dengan port 8080 pada host diarahkan ke port 80 dalam container. Hasilnya, pengguna dapat membuka browser dan mengakses `http://localhost:8080` untuk melihat halaman default nginx. Podman juga mendukung image dari Docker Hub, sehingga tidak perlu khawatir terkait kompatibilitas image.

## Manajemen Container
Podman menyediakan berbagai perintah untuk mengelola container. Berikut beberapa perintah penting:

| Perintah | Keterangan |
|----------|------------|
| `podman ps` | Melihat daftar container yang sedang berjalan |
| `podman ps -a` | Melihat semua container termasuk yang berhenti |
| `podman stop <ID_CONTAINER>` | Menghentikan container |
| `podman start <ID_CONTAINER>` | Menjalankan kembali container |
| `podman restart <ID_CONTAINER>` | Me-restart container |
| `podman rm <ID_CONTAINER>` | Menghapus container |
| `podman images` | Melihat daftar image yang tersedia |
| `podman rmi <ID_IMAGE>` | Menghapus image |

## Membuat dan Menggunakan Pod
Salah satu fitur unggulan Podman adalah dukungan untuk pod. Pod adalah kumpulan container yang berbagi namespace jaringan. Misalnya, jika kita ingin membuat pod bernama `myapp` dan menambahkan container nginx ke dalamnya:

```bash
podman pod create --name myapp -p 8080:80
podman run -d --pod myapp nginx
```

Dengan perintah tersebut, container nginx akan berjalan dalam pod `myapp`. Semua container dalam pod tersebut dapat saling berkomunikasi menggunakan localhost. Konsep ini sangat berguna ketika menjalankan beberapa container yang saling terkait, misalnya aplikasi web dan database.

## Membangun Image dengan Podman
Selain menjalankan image yang sudah ada, Podman juga dapat digunakan untuk membangun image baru menggunakan Dockerfile. Contoh perintah:

```bash
podman build -t myimage:latest .
```

Perintah tersebut akan membangun image berdasarkan Dockerfile di direktori saat ini dan memberi nama image `myimage:latest`. Podman juga mendukung registri privat untuk menyimpan image hasil build.

## Integrasi dengan Systemd
Podman memiliki fitur unik yaitu integrasi dengan **systemd**. Fitur ini memungkinkan container dijalankan sebagai service systemd. Dengan demikian, container dapat dijalankan otomatis saat sistem booting. Contoh membuat systemd unit file:

```bash
podman generate systemd --name mycontainer --files --new
```

Perintah di atas akan menghasilkan file unit systemd untuk container dengan nama `mycontainer`. File tersebut dapat dipindahkan ke direktori `/etc/systemd/system/` untuk dikelola menggunakan `systemctl`.

## Kesimpulan
Podman merupakan container engine modern yang menawarkan keamanan lebih baik melalui rootless container dan fleksibilitas tinggi dengan dukungan pod. Dengan kompatibilitas perintah Docker, transisi dari Docker ke Podman menjadi lebih mudah. Artikel ini telah membahas konsep dasar, instalasi, perintah penting, pembuatan pod, pembangunan image, hingga integrasi dengan systemd. Dengan memahami Podman secara mendalam, pengguna dapat memanfaatkannya untuk membangun aplikasi yang portabel, aman, dan siap untuk lingkungan cloud-native.
