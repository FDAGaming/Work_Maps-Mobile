# Work Maps 🗺️

Aplikasi mobile direktori workspace dan kafe berbasis Flutter. Memudahkan pengguna menemukan tempat yang nyaman untuk bekerja, belajar, atau nongkrong di sekitar kampus.

---

## Fitur Utama

### Pengguna Umum
- **Beranda** — Daftar tempat dengan filter kategori dan pencarian
- **Peta Interaktif** — Visualisasi lokasi tempat menggunakan OpenStreetMap
- **Detail Tempat** — Info lengkap: foto, rating, fasilitas, jam operasional, ulasan
- **Navigasi** — Buka Google Maps langsung dengan titik asal dari GPS pengguna
- **Favorit** — Simpan dan kelola tempat favorit
- **Ulasan** — Tulis ulasan dan beri rating untuk tempat yang dikunjungi
- **Profil** — Lihat statistik favorit dan ulasan

### Autentikasi
- Login dan registrasi akun
- JWT token-based authentication

### Panel Admin
- Dashboard statistik (tempat, user, ulasan, kategori)
- Manajemen tempat (tambah, edit, hapus, verifikasi)
- Manajemen kategori (CRUD dengan icon dan warna)
- Manajemen user (ubah role, aktifkan/nonaktifkan akun)

---

## Teknologi

| Komponen | Detail |
|---|---|
| Framework | Flutter 3.29.2+ |
| Bahasa | Dart 3.7.2+ |
| Platform | Android |
| Backend | REST API (Railway) |
| Peta | OpenStreetMap via `flutter_map` |

### Dependencies

| Package | Kegunaan |
|---|---|
| `flutter_map` ^8.3.0 | Peta interaktif OpenStreetMap |
| `latlong2` ^0.9.1 | Model koordinat LatLng |
| `geolocator` ^14.0.2 | Akses GPS perangkat |
| `url_launcher` ^6.3.2 | Buka Google Maps & telepon |
| `http` ^1.2.2 | HTTP client untuk REST API |
| `shared_preferences` ^2.3.3 | Penyimpanan lokal |

---

## Struktur Project

```
lib/
├── main.dart                    # Entry point & routing
├── models/
│   ├── place_model.dart         # Model data tempat
│   ├── category_model.dart      # Model data kategori
│   └── review_model.dart        # Model data ulasan
├── services/
│   ├── api_service.dart         # HTTP client singleton
│   └── review_counter.dart      # Counter ulasan lokal
└── screens/
    ├── home_screen.dart         # Beranda + bottom navigation
    ├── map_screen.dart          # Peta interaktif
    ├── detail_screen.dart       # Detail tempat & ulasan
    ├── favorite_screen.dart     # Daftar favorit
    ├── profile_screen.dart      # Profil pengguna
    ├── login_screen.dart        # Login
    ├── register_screen.dart     # Registrasi
    └── admin/
        ├── admin_screen.dart        # Panel admin
        ├── admin_dashboard_tab.dart # Dashboard statistik
        ├── admin_places_tab.dart    # Manajemen tempat
        ├── admin_categories_tab.dart# Manajemen kategori
        ├── admin_users_tab.dart     # Manajemen user
        └── admin_edit_place_screen.dart
```

---

## Instalasi & Menjalankan

### Prasyarat
- [Flutter SDK](https://flutter.dev/docs/get-started/install) versi 3.29.2 atau lebih baru
- [Android SDK](https://developer.android.com/studio) (bisa tanpa Android Studio)
- Dart 3.7.2+

### Clone & Setup

```bash
# Clone repository
git clone <repository-url>
cd work_maps

# Install dependencies
flutter pub get
```

### Menjalankan di Emulator/Device

```bash
# Cek device yang tersedia
flutter devices

# Jalankan aplikasi
flutter run
```

### Build APK Release

```bash
flutter build apk --release
```

File APK tersedia di:
```
build/app/outputs/flutter-apk/app-release.apk
```

---

## Konfigurasi API

Base URL API dikonfigurasi di `lib/services/api_service.dart`:

```dart
static const String baseUrl = 'https://campus-directory.up.railway.app/api';
```

Ganti URL tersebut jika menggunakan backend sendiri.

### Endpoint yang Digunakan

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/auth/login` | Login |
| POST | `/auth/register` | Registrasi |
| GET | `/auth/me` | Data user login |
| GET | `/categories` | Daftar kategori |
| GET | `/places` | Daftar tempat |
| GET | `/places/:id` | Detail tempat |
| GET | `/places/nearby` | Tempat terdekat |
| GET/POST/DELETE | `/favorites` | Kelola favorit |
| GET/POST | `/places/:id/reviews` | Ulasan tempat |
| GET/POST/PUT/DELETE | `/admin/*` | Endpoint admin |

---

## Permission Android

Aplikasi membutuhkan permission berikut (sudah dikonfigurasi di `AndroidManifest.xml`):

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
```

---

## Navigasi Aplikasi

```
HomeScreen (Bottom Nav)
├── Tab Home      → Daftar tempat → DetailScreen
├── Tab Peta      → MapScreen → DetailScreen
├── Tab Favorit   → FavoriteScreen → DetailScreen
└── Tab Profil    → ProfileScreen → AdminScreen (admin only)
                               → LoginScreen
```

---

## Kontribusi

1. Fork repository ini
2. Buat branch fitur baru: `git checkout -b fitur/nama-fitur`
3. Commit perubahan: `git commit -m 'Tambah fitur X'`
4. Push ke branch: `git push origin fitur/nama-fitur`
5. Buat Pull Request

---

## Lisensi

Project ini dibuat untuk keperluan praktikum. Seluruh hak cipta milik tim pengembang.
