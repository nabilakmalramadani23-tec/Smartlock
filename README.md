# Smartlock NFC

Aplikasi Flutter dan firmware ESP32-C3 berkomunikasi melalui MQTT TLS
(HiveMQ Cloud). Perintah `unlock` mengaktifkan solenoid selama 5 detik.

## Fitur

- Daftar, pindai, beri nama, dan hapus kartu NFC
- Penyimpanan daftar kartu secara lokal
- Validasi UID sebelum membuka kunci
- Status koneksi MQTT, kunci, dan pintu pada halaman utama
- MQTT terenkripsi TLS pada port 8883
- Firmware ESP32 dengan reconnect Wi-Fi/MQTT non-blocking
- PN532 ESP32 mengirim UID kartu melalui MQTT
- Pulsa solenoid otomatis selama 5 detik

## Alur sistem

```text
Ponsel Flutter -- lock/cmd: unlock --> HiveMQ Cloud --> ESP32-C3
Ponsel Flutter <-- status/door/log/nfc -- HiveMQ Cloud <-- ESP32-C3
                                                        |       ^
                                                  MOSFET/solenoid  PN532,
                                                          reed switch,
                                                          tombol manual
```

## Struktur penting

```text
smartlock_nfc/
├── android/                         Konfigurasi aplikasi Android
├── assets/images/                   Gambar splash screen
├── esp32/smartlock_mqtt_receiver/   Firmware ESP32
├── lib/
│   ├── config.dart                  Konfigurasi MQTT lokal (diabaikan Git)
│   ├── config.example.dart          Template konfigurasi MQTT
│   ├── models/                      Model kartu
│   ├── screens/                     Halaman utama dan daftar kartu
│   └── services/                    NFC, MQTT, dan penyimpanan lokal
├── test/                            Pengujian Flutter
├── tool/mqtt_diagnostic.dart        Tes koneksi HiveMQ
└── pubspec.yaml                     Dependency Flutter
```

## Kebutuhan

- Flutter SDK dan Android SDK
- VS Code dengan ekstensi Flutter dan Dart
- Ponsel Android yang mendukung NFC
- ESP32
- Driver MOSFET D4184 atau driver solenoid sejenis
- Solenoid 12 V dan catu daya 12 V yang memadai
- Akun/cluster HiveMQ Cloud
- Arduino IDE dengan board ESP32 dan library `PubSubClient`

> Jangan memberi daya solenoid langsung dari pin ESP32. Gunakan driver MOSFET,
> satukan GND ESP32 dengan GND catu daya, dan gunakan diode flyback bila modul
> driver belum memilikinya.

## 1. Menyiapkan aplikasi Flutter

Jalankan dari terminal PowerShell di folder proyek:

```powershell
Copy-Item .\lib\config.example.dart .\lib\config.dart
flutter pub get
```

Buka `lib/config.dart`, lalu isi host, username, dan password HiveMQ. Nilainya
harus sama dengan yang dipakai firmware di `esp32/smartlock_mqtt_receiver/secrets.h`.

```dart
static const String host = 'alamat-cluster-anda.s1.eu.hivemq.cloud';
static const int port = 8883;
static const String username = 'username-anda';
static const String password = 'password-anda';
```

Kontrak MQTT yang dipakai aplikasi dan ESP32:

| Topik | Arah | Payload | QoS | Retain |
|---|---|---|---:|---|
| `lock/cmd` | Aplikasi → ESP32 | `unlock` | 1 | tidak |
| `lock/status` | ESP32 → aplikasi | `LOCKED` / `UNLOCKED` | 0 | ya |
| `lock/door` | ESP32 → aplikasi | `CLOSED` / `OPEN` | 0 | ya |
| `lock/nfc` | ESP32 → aplikasi | UID heksadesimal huruf besar | 0 | tidak |
| `lock/log` | ESP32 → aplikasi | teks kejadian | 0 | tidak |
```

`lib/config.dart` dan firmware `secrets.h` diabaikan Git agar kredensial tidak
ikut terunggah.

## 2. Menyiapkan firmware ESP32

Salin template credential:

```powershell
Copy-Item `
  .\esp32\smartlock_mqtt_receiver\secrets.example.h `
  .\esp32\smartlock_mqtt_receiver\secrets.h
```

Buka `secrets.h`, lalu isi SSID dan password Wi-Fi. Pastikan host, username,
dan password HiveMQ di file ini sama dengan `lib/config.dart`. Pasang library
Arduino `PubSubClient` dan `Adafruit PN532`, lalu buka
`esp32/smartlock_mqtt_receiver/smartlock_mqtt_receiver.ino` di Arduino IDE,
pilih board serta port ESP32, kemudian unggah.

Firmware sudah berisi root CA publik untuk koneksi TLS. Jangan mengganti
`tlsClient.setCACert(...)` dengan `setInsecure()` pada penggunaan nyata.

### Pin dan logika solenoid

Konfigurasi bawaan:

```cpp
MOSFET_PIN = GPIO 5 (aktif HIGH)
REED_SWITCH_PIN = GPIO 4
PUSH_BUTTON_PIN = GPIO 3
PN532 SDA = GPIO 6, SCL = GPIO 7
```

Gunakan catu daya 12 V untuk solenoid dan driver MOSFET yang sesuai. Pin ESP32
hanya memberikan sinyal kontrol 3,3 V ke driver. Sesuaikan level aktif di
firmware jika rangkaian driver yang digunakan aktif LOW.

## 3. Menjalankan pada ponsel NFC

1. Aktifkan mode pengembang dan USB debugging pada ponsel.
2. Hubungkan ponsel dengan kabel data dan izinkan USB debugging.
3. Aktifkan NFC pada pengaturan ponsel.
4. Periksa perangkat:

   ```powershell
   flutter devices
   ```

5. Jalankan:

   ```powershell
   flutter run
   ```

6. Masuk ke **Daftar Kartu**, tekan tombol pindai, tempelkan kartu NFC, isi
   nama kartu, lalu simpan.
7. Kembali ke menu utama dan pindai kartu terdaftar untuk mengirim `unlock`.

Emulator Android dapat menampilkan UI, tetapi umumnya tidak dapat membaca kartu
NFC fisik. Pengujian NFC perlu ponsel asli.

## 4. Menguji MQTT tanpa aplikasi

Di HiveMQ Web Client, hubungkan memakai TLS, lalu publish:

```text
Topic   : lock/cmd
Payload : unlock
QoS     : 1
Retain  : false
```

PN532 mengirim UID dalam heksadesimal huruf besar tanpa pemisah ke `lock/nfc`.
Pada alur ini kartu hanya dilaporkan ke aplikasi; NFC pada ESP32 tidak membuka
kunci secara lokal. Tombol fisik tetap membuka solenoid selama 5 detik.

Anda juga dapat menguji konfigurasi Flutter:

```powershell
dart run tool/mqtt_diagnostic.dart
```

Jika web client dapat membuka solenoid tetapi aplikasi menampilkan MQTT
terputus, periksa host, port 8883, username/password, akses internet, serta
pastikan topic sama persis dan tidak ada spasi tambahan.

## 5. Validasi dan membuat APK

```powershell
flutter analyze
flutter test
flutter build apk --release
```

APK release berada di:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## 6. Mengunggah ke GitHub

Buat repository kosong di GitHub, lalu jalankan:

```powershell
git init
git add .
git commit -m "Initial Smartlock NFC project"
git branch -M main
git remote add origin https://github.com/USERNAME/smartlock_nfc.git
git push -u origin main
```

Sebelum `git push`, periksa:

```powershell
git status
git ls-files
```

Pastikan `lib/config.dart`, `secrets.h`, `local.properties`, keystore, dan
folder `build` tidak muncul dalam daftar file Git.

## Catatan keamanan

Proyek ini adalah prototipe. UID NFC dapat disalin pada sebagian jenis kartu,
jadi jangan menjadikannya satu-satunya faktor untuk keamanan tinggi. Untuk
produksi, gunakan autentikasi yang lebih kuat, ACL topic HiveMQ, rotasi
credential, audit log, pembatasan percobaan, dan mekanisme pembukaan darurat.
