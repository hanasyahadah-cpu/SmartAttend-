# 📖 Dokumentasi Persediaan — Sistem Kehadiran Pelajar RFID

Dokumen ini mengandungi panduan lengkap untuk menyediakan **sistem kehadiran pelajar berasaskan RFID**, dibahagikan kepada 2 bahagian:

1. [Bahagian 1: Persediaan Web (Laravel + Inertia + React)](#bahagian-1-persediaan-web)
2. [Bahagian 2: Persediaan IoT (ESP32 + RFID RC522)](#bahagian-2-persediaan-iot)

---

## Bahagian 1: Persediaan Web

### 1.1 Keperluan Perisian

| Perisian        | Versi Minimum | Keterangan             |
| --------------- | ------------- | ---------------------- |
| PHP             | 8.2+          | Runtime Laravel        |
| Composer        | 2.x           | Dependency manager PHP |
| Node.js         | 18+           | Runtime JavaScript     |
| npm             | 9+            | Package manager JS     |
| MySQL / MariaDB | 5.7+ / 10.3+  | Pangkalan Data         |
| Git             | 2.x           | Version control        |

> **Cadangan:** Gunakan [Laragon](https://laragon.org/) (Windows) kerana sudah include PHP, MySQL, dan Apache/Nginx.

### 1.2 Clone & Install Dependencies

```bash
# 1. Clone repository
git clone <url-repo> tugasrfid
cd tugasrfid

# 2. Install dependency PHP
composer install

# 3. Install dependency JavaScript
npm install
```

### 1.3 Konfigurasi Environment

```bash
# Salin fail environment
cp .env.example .env

# Generate application key
php artisan key:generate
```

Edit fail `.env` mengikut konfigurasi pangkalan data tempatan:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=tugasrfid
DB_USERNAME=root
DB_PASSWORD=
```

> **Penting:** Pastikan pangkalan data `tugasrfid` sudah dibuat di MySQL sebelum menjalankan migration.

### 1.4 Migrasi & Seeder Pangkalan Data

```bash
# Jalankan migration (buat tabel)
php artisan migrate
```

### 1.5 Menjalankan Server Development

```bash
# Cara 1: Jalankan semua sekaligus (recommended)
composer dev

# Cara 2: Jalankan manual satu per satu (buka 2 terminal)
# Terminal 1 — Laravel server
php artisan serve --host=0.0.0.0

# Terminal 2 — Vite dev server
npm run dev
```

> **`--host=0.0.0.0`** penting agar ESP32 boleh mengakses server dari rangkaian tempatan.

### 1.6 Semak IP Tempatan

ESP32 memerlukan IP tempatan komputer (bukan `localhost`):

```bash
# Windows
ipconfig

# Linux / Mac
ifconfig
```

Cari alamat IP pada adapter WiFi, contoh: `192.168.1.100` atau `10.105.53.133`.

Server akan bisa diakses di:

- **Browser lokal:** `http://localhost:8000`
- **ESP32 / device lain:** `http://192.168.x.x:8000`

### 1.7 Build untuk Production

```bash
npm run build
```

### 1.8 Struktur Jadual Pangkalan Data

```
students
├── id (PK)
├── name (string)
├── student_number (string, unique)
├── rfid_uid (string, unique)
└── timestamps

attendances
├── id (PK)
├── student_id (FK → students)
├── attendance_date (date)
├── check_in_time (time)
├── check_out_time (time, nullable)
├── status (enum: present, late, checkout)
└── timestamps

attendance_settings
├── id (PK)
├── check_in_time (time)
├── check_out_time (time)
├── tolerance_minutes (integer)
└── timestamps
```

### 1.9 API Endpoints

| Method | Endpoint                 | Fungsi                                      |
| ------ | ------------------------ | ------------------------------------------- |
| `POST` | `/api/attendance`        | Kehadiran (dari ESP32)                      |
| `POST` | `/api/rfid/scan-request` | Minta ESP32 masuk mod imbasan               |
| `GET`  | `/api/rfid/scan-status`  | ESP32 semak sama ada ada permintaan imbasan |
| `POST` | `/api/rfid/scan-result`  | ESP32 hantar UID hasil imbasan              |
| `GET`  | `/api/rfid/scan-result`  | Web ambil UID hasil imbasan                 |
| `POST` | `/api/rfid/scan-cancel`  | Batalkan mod imbasan                        |

### 1.10 Halaman Web

| URL                     | Halaman                | Fungsi                                         |
| ----------------------- | ---------------------- | ---------------------------------------------- |
| `/dashboard`            | Papan Pemuka           | Halaman utama                                  |
| `/attendance-dashboard` | Papan Pemuka Kehadiran | Lihat kehadiran hari ini (auto-refresh 5 saat) |
| `/students`             | Urus Pelajar           | CRUD pelajar + imbas RFID dari web             |
| `/attendance-settings`  | Tetapan Kehadiran      | Atur masa daftar masuk, keluar, toleransi      |

---

## Bahagian 2: Persediaan IoT

### 2.1 Keperluan Perkakasan

| No  | Komponen                 | Jumlah | Keterangan               |
| --- | ------------------------ | ------ | ------------------------ |
| 1   | ESP32 DevKit V1          | 1      | Mikrokontroler utama     |
| 2   | RFID RC522               | 1      | Modul pembaca kartu RFID |
| 3   | Kartu RFID / Tag         | 1+     | Kartu Mifare 13.56MHz    |
| 4   | LED Hijau 5mm            | 1      | Indikator sukses         |
| 5   | LED Merah 5mm            | 1      | Indikator error          |
| 6   | Active Buzzer 5V         | 1      | Indikator suara          |
| 7   | Resistor 220Ω            | 2      | Untuk LED Hijau & Merah  |
| 8   | Breadboard               | 1      | Papan rangkaian          |
| 9   | Kabel Jumper Male-Female | ±15    | Penghubung komponen      |
| 10  | Kabel USB Micro          | 1      | Upload program & power   |

### 2.2 Keperluan Perisian

| Perisian                                              | Keterangan                        |
| ----------------------------------------------------- | --------------------------------- |
| [Arduino IDE 2.x](https://www.arduino.cc/en/software) | IDE untuk menulis & muat naik kod |
| ESP32 Board Package                                   | Board support untuk ESP32         |

### 2.3 Install ESP32 Board di Arduino IDE

1. Buka **Arduino IDE** → **File** → **Preferences**
2. Pada **Additional Board Manager URLs**, tambahkan:
    ```
    https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
    ```
3. Buka **Tools** → **Board** → **Board Manager**
4. Cari **"esp32"**, install **"esp32 by Espressif Systems"**
5. Pilih board: **Tools** → **Board** → **ESP32 Dev Module**

### 2.4 Install Library Arduino

Buka **Sketch** → **Include Library** → **Manage Libraries**, kemudian install:

| Library         | Author          | Fungsi                  |
| --------------- | --------------- | ----------------------- |
| **MFRC522**     | GithubCommunity | Driver modul RFID RC522 |
| **ArduinoJson** | Benoit Blanchon | Parse & buat JSON       |

> `WiFi.h`, `HTTPClient.h`, dan `SPI.h` sudah **built-in** di ESP32, tidak perlu install.

### 2.5 Wiring / Litar

#### A. RFID RC522 → ESP32

```
RC522          ESP32
┌──────┐      ┌──────┐
│ SDA  │─────→│ G5   │  (GPIO 5)
│ SCK  │─────→│ G18  │  (GPIO 18)
│ MOSI │─────→│ G23  │  (GPIO 23)
│ MISO │─────→│ G19  │  (GPIO 19)
│ IRQ  │      │      │  ← TIDAK DISAMBUNG
│ GND  │─────→│ GND  │
│ RST  │─────→│ G22  │  (GPIO 22)
│ 3.3V │─────→│ 3V3  │  ← WAJIB 3.3V, JANGAN 5V!
└──────┘      └──────┘
```

> ⚠️ **Pin IRQ tidak digunakan.** Projek ini menggunakan kaedah **polling** (semak kad terus-menerus di loop), bukan interrupt. Pin IRQ boleh dibiarkan tidak tersambung.

#### B. LED Hijau → ESP32

```
GPIO 2 ──→ Resistor 220Ω ──→ Kaki (+/Anoda) LED Hijau ──→ Kaki (-/Katoda) LED ──→ GND
```

#### C. LED Merah → ESP32

```
GPIO 4 ──→ Resistor 220Ω ──→ Kaki (+/Anoda) LED Merah ──→ Kaki (-/Katoda) LED ──→ GND
```

#### D. Buzzer → ESP32

```
GPIO 15 ──→ Kaki (+) Active Buzzer ──→ Kaki (-) Buzzer ──→ GND
```

> 💡 **Tips mengenali kaki LED:** Kaki yang lebih panjang = (+) Anoda. Kaki yang lebih pendek = (-) Katoda.

#### E. Jadual Ringkasan Seluruh Wiring

| Komponen   | Pin Komponen | ESP32 Pin | Catatan           |
| ---------- | ------------ | --------- | ----------------- |
| RFID RC522 | SDA          | GPIO 5    | Chip Select       |
| RFID RC522 | SCK          | GPIO 18   | SPI Clock         |
| RFID RC522 | MOSI         | GPIO 23   | SPI Data Out      |
| RFID RC522 | MISO         | GPIO 19   | SPI Data In       |
| RFID RC522 | IRQ          | —         | Tidak disambung   |
| RFID RC522 | RST          | GPIO 22   | Reset             |
| RFID RC522 | GND          | GND       | Ground            |
| RFID RC522 | 3.3V         | 3V3       | **Jangan ke 5V!** |
| LED Hijau  | Anoda (+)    | GPIO 2    | Via resistor 220Ω |
| LED Hijau  | Katoda (-)   | GND       | —                 |
| LED Merah  | Anoda (+)    | GPIO 4    | Via resistor 220Ω |
| LED Merah  | Katoda (-)   | GND       | —                 |
| Buzzer     | (+)          | GPIO 15   | Active buzzer     |
| Buzzer     | (-)          | GND       | —                 |

### 2.6 Konfigurasi Kod ESP32

Buka fail `esp32/esp32_rfid_attendance.ino` di Arduino IDE, kemudian ubah bahagian konfigurasi:

```cpp
// Tukar mengikut WiFi tempatan anda
const char* WIFI_SSID     = "NAMA_WIFI_ANDA";
const char* WIFI_PASSWORD = "PASSWORD_WIFI_ANDA";

// Tukar dengan IP tempatan komputer yang menjalankan Laravel
const char* SERVER_BASE     = "http://192.168.x.x:8000";
const char* URL_ATTENDANCE  = "http://192.168.x.x:8000/api/attendance";
const char* URL_SCAN_STATUS = "http://192.168.x.x:8000/api/rfid/scan-status";
const char* URL_SCAN_RESULT = "http://192.168.x.x:8000/api/rfid/scan-result";
```

> **Cara semak IP:** Buka terminal di komputer pelayan, taip `ipconfig` (Windows) atau `ifconfig` (Linux/Mac).

### 2.7 Muat Naik ke ESP32

1. Sambungkan ESP32 ke komputer via kabel USB
2. Buka Arduino IDE, buka file `esp32/esp32_rfid_attendance.ino`
3. Pilih **Tools** → **Board** → **ESP32 Dev Module**
4. Pilih **Tools** → **Port** → pilih port COM yang muncul (misal `COM3`)
5. Klik tombol **Upload** (→)
6. Tunggu proses kompilasi dan upload selesai
7. Buka **Tools** → **Serial Monitor** (baud rate: **115200**)
8. Jika berhasil, akan muncul:
    ```
    ================================
      Sistem Absensi RFID - ESP32
    ================================
    Menyambungkan ke WiFi: NAMA_WIFI_KAMU
    Terhubung! IP address: 192.168.x.x
    Tempelkan kartu RFID...
    ```

### 2.8 Logika Penunjuk LED & Buzzer

| Situasi                                        | LED              | Buzzer                  | Durasi    |
| ---------------------------------------------- | ---------------- | ----------------------- | --------- |
| **Kehadiran berjaya** (daftar masuk / keluar)  | 🟢 Hijau ON      | Beep pendek 1x (100ms)  | 1 saat    |
| **Ralat** (RFID tidak berdaftar / sudah hadir) | 🔴 Merah ON      | Beep panjang 1x (500ms) | 1 saat    |
| **Mod pendaftaran sedia** (imbas kad baru)     | 🟢🔴 Keduanya ON | Beep pendek 2x          | ~0.8 saat |
| **Pendaftaran berjaya** (kad terbaca)          | 🟢 Hijau ON      | Beep pendek 1x (100ms)  | 1 saat    |

### 2.9 Mod Operasi ESP32

ESP32 memiliki **2 mode** yang berjalan otomatis:

#### Mode 1: Absensi (Default)

- ESP32 menunggu kartu RFID ditempelkan
- Saat kartu terdeteksi → kirim UID ke `POST /api/attendance`
- Server menentukan: check-in / check-out / ditolak
- LED & buzzer menyala sesuai hasil

#### Mode 2: Registrasi (Dipicu dari Web)

- Admin klik tombol **"Scan"** di halaman Kelola Siswa
- ESP32 mengecek server setiap 2 detik (`GET /api/rfid/scan-status`)
- Jika ada permintaan scan → **buzzer beep 2x** → tunggu kartu
- Kartu ditempelkan → UID dikirim ke `POST /api/rfid/scan-result`
- Field RFID UID di web **terisi otomatis**
- Timeout 15 detik jika tidak ada kartu

### 2.10 Penyelesaian Masalah

| Masalah                                 | Penyelesaian                                                                                                |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| ESP32 tidak dikesan di port COM         | Install [CP210x driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) atau CH340 driver |
| WiFi tidak tersambung                   | Pastikan SSID & password betul, ESP32 hanya support **WiFi 2.4GHz**                                         |
| Ralat HTTP / tidak boleh sambung server | Pastikan `php artisan serve --host=0.0.0.0`, semak IP, pastikan satu rangkaian WiFi                         |
| Kad RFID tidak terbaca                  | Semak wiring SPI (terutama SDA, SCK, MOSI, MISO), pastikan 3.3V bukan 5V                                    |
| LED tidak menyala                       | Semak polariti LED (kaki panjang = +), semak resistor terpasang                                             |
| Buzzer tidak berbunyi                   | Pastikan menggunakan **active buzzer**, semak polariti (+/-)                                                |

---

## Catatan Penting

1. **ESP32 dan komputer pelayan mesti berada di rangkaian WiFi yang sama.**
2. **Jangan gunakan `localhost`** di ESP32, sentiasa gunakan IP tempatan (misal `192.168.x.x`).
3. **RFID RC522 menggunakan 3.3V**, jangan sambungkan ke pin 5V kerana boleh merosakkan modul.
4. **Pin IRQ pada RC522 tidak perlu disambung** kerana projek ini menggunakan polling.
5. Semasa pembangunan, jalankan pelayan dengan `php artisan serve --host=0.0.0.0` agar boleh diakses oleh ESP32.
