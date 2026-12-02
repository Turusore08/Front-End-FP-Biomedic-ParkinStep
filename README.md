<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/parkinstep_lockup_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/parkinstep_lockup_light.svg">
    <img alt="ParkinStep Logo" src="assets/branding/parkinstep_lockup_light.svg" width="320">
  </picture>

  <h3>On-Device Edge-AI Freezing of Gait (FoG) Screening & Rhythmic Cueing Companion for Parkinson's Disease</h3>

  <p>
    <img src="https://img.shields.io/badge/Flutter-Mobile%20App-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
    <img src="https://img.shields.io/badge/Dart-%5E3.14.0-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart ^3.14.0" />
    <img src="https://img.shields.io/badge/Edge--AI-ONNX%20Runtime%20Mobile-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime" />
    <img src="https://img.shields.io/badge/Architecture-Clean%20Architecture%20%2B%20DDD-234085?style=flat-square" alt="Clean Architecture" />
    <img src="https://img.shields.io/badge/Accessibility-WCAG%202.1%20AA%2FAAA-22D399?style=flat-square" alt="WCAG 2.1" />
    <img src="https://img.shields.io/badge/Mode-100%25%20Offline--First-0077B6?style=flat-square" alt="Offline-First" />
  </p>

  <p>
    Aplikasi mobile biomedis <strong>offline-first</strong> untuk skrining <em>Freezing of Gait (FoG)</em> pasien penyakit Parkinson menggunakan kamera smartphone monokular standar (<code>15 Hz</code>), inferensi <strong>Edge-AI lokal</strong> (<code>YOLO26n-Pose</code> + <code>LightGBM+FFT</code>), stimulasi ritmis <strong>RAS Metronome</strong>, serta pelaporan klinis <strong>PDF/CSV</strong> untuk dokter spesialis saraf.
  </p>
</div>

---

## Daftar Isi

1. [Ringkasan Eksekutif & Konteks Klinis](#1-ringkasan-eksekutif--konteks-klinis)
2. [Fitur Utama](#2-fitur-utama)
3. [Arsitektur Sistem](#3-arsitektur-sistem)
4. [Spesifikasi Edge-AI & DSP Biomedis](#4-spesifikasi-edge-ai--dsp-biomedis)
5. [Tech Stack & Dependensi](#5-tech-stack--dependensi)
6. [Struktur Direktori](#6-struktur-direktori)
7. [Peta Navigasi & Layar Aplikasi](#7-peta-navigasi--layar-aplikasi)
8. [Design System & Aksesibilitas Parkinson](#8-design-system--aksesibilitas-parkinson)
9. [Panduan Instalasi, Konfigurasi & Build](#9-panduan-instalasi-konfigurasi--build)
10. [Pengujian & Jaminan Kualitas](#10-pengujian--jaminan-kualitas)
11. [Indeks Dokumentasi Teknis](#11-indeks-dokumentasi-teknis)
12. [Privasi Data, Keselamatan Klinis & Disclaimer](#12-privasi-data-keselamatan-klinis--disclaimer)
13. [Alur Kerja Kontribusi](#13-alur-kerja-kontribusi)

---

## 1. Ringkasan Eksekutif & Konteks Klinis

**ParkinStep (Mobile-FOG)** dirancang untuk menjembatani kesenjangan pemantauan klinis pasien penyakit Parkinson (*Parkinson's Disease / PD*) di rumah maupun fasilitas kesehatan primer tanpa ketergantungan pada sensor *wearable* IMU rumah sakit yang mahal.

- **Urgensi Klinis:** *Freezing of Gait (FoG)*—sensasi kaki mendadak "terkunci di lantai"—memicu sekitar **60% kejadian jatuh** pada pasien PD dan paling sering muncul saat berputar di tempat (*turning-in-place*). Secara biomekanik, FoG ditandai pergeseran energi spektral tungkai bawah dari pita lokomosi normal (**0,5–3,0 Hz**) ke pita getaran *freezing* (**3,5–7,0 Hz** @ 15 Hz sampling).
- **Kesenjangan Akses Neurologi:** Rasio dokter spesialis saraf di Asia Tenggara hanya sekitar **0,3 neurolog per 100.000 penduduk**. ParkinStep membekali pasien dan *caregiver* dengan alat skrining objektif **100% *offline-first*** yang menghasilkan ringkasan longitudinal **ON vs OFF Levodopa** bagi neurolog.
- **Repositori Terkait:** Model dan pipeline pelatihan riset berada pada repositori saudara `FP-BIOMEDIC---Parkinson-Mobile-FOG`, sedangkan repositori ini adalah aplikasi frontend mobile produksi berbasis Flutter.

### Persona Pengguna

| Persona | Peran | Kebutuhan Utama |
| :--- | :--- | :--- |
| **`PATIENT`** | Pasien Parkinson / Lansia (55–80+ thn) | Antarmuka kontras tinggi, tombol besar ramah tremor (`>= 56–64 dp`), panduan suara Bahasa Indonesia, dan metronom RAS anti-beku. |
| **`CAREGIVER`** | Pendamping Keluarga / Kader Kesehatan | Panduan *framing* kamera, *pre-flight safety checklist*, pencatatan jadwal obat Levodopa, dan ekspor laporan untuk kontrol poli saraf. |
| **`CLINICIAN`** | Dokter Spesialis Saraf | Metrik objektif `FoG%`, jumlah & durasi episode, *Moore's Freeze Index*, perbandingan sesi `ON` vs `OFF`, serta berkas laporan **PDF A4** & **CSV**. |

---

## 2. Fitur Utama

- **3 Protokol Skrining Video 2 Menit Terpandu:**
  - **Tes Berputar 360° (`TURNING_360_2MIN`)** — protokol utama pemicu FoG dengan instruksi ganti arah berkala.
  - **Tes Berjalan Bolak-Balik (`WALK_BACK_AND_FORTH_2MIN`)** — pemantauan langkah lurus dan berbalik arah pada jalur 3 meter.
  - **Tes Duduk-Berdiri (`SIT_TO_STAND_2MIN`)** — evaluasi inisiasi gerak dan keseimbangan transisi duduk-berdiri.
  - Dilengkapi **Pre-Flight Safety Checklist** (4 syarat keamanan ruang & status obat) serta panduan suara **Android TTS Bahasa Indonesia** pada detik ke-`0`, `30`, `60`, `90`, dan `110`.
- **On-Device Edge-AI Pipeline (`B_15hz`):**
  - Perekaman video lokal yang bebas *frame drop*, diikuti ekstraksi frame `15 Hz` via decoder natif, inferensi pose `YOLO26n-Pose` di background `Isolate` (`PoseWorker`), DSP Skenario B *Whole-Trial Batch Exact* (`126` fitur FFT/kinematik), dan klasifikasi `LightGBM+FFT` secara lokal via **ONNX Runtime Mobile**.
- **Rhythmic Auditory Stimulation (RAS) Metronome:**
  - Metronom ritmis **60–110 BPM** dengan visual *pulse ring* tersinkronisasi dan kontrol **diamond stepper 45°** yang dirancang khusus untuk penderita tremor tangan.
- **Analitik Klinis & Pemutar Replay Skeleton:**
  - Grafik probabilitas FoG 120 detik (`fl_chart`), spektrum *Moore's Freeze Index* (`0,5–3,0 Hz` vs `3,5–7,0 Hz`), grafik tren **ON vs OFF Levodopa**, pemutar ulang video dengan *overlay* 17 COCO keypoints + sorotan 6 sendi tungkai bawah (**LB6**), serta ekspor video dengan *skeleton* tertanam (*burned-in*).
- **Ekspor Laporan Klinis Offline (PDF A4 & CSV):**
  - Menghasilkan laporan klinis A4 terstruktur untuk dokter saraf serta data tabular CSV langsung di perangkat tanpa koneksi internet.
- **Mode Simulasi Deterministik (*Synthetic Preview*):**
  - Memungkinkan pengembangan UI, demonstrasi klinis, dan pengujian otomatis tanpa perangkat keras kamera maupun akselerator NPU.

---

## 3. Arsitektur Sistem

ParkinStep dibangun menggunakan **Clean Architecture** dan **Domain-Driven Design (DDD)** dengan penegakan ketat **The Dependency Rule**: ketergantungan kode sumber hanya mengarah ke dalam (*inward*) menuju `lib/domain/`.

- **`lib/domain/` (Layer 1 — Innermost):** Pure Dart 100% bebas dari import `flutter/*`, `riverpod`, `onnxruntime`, atau paket I/O. Berisi *entities*, *value objects*, *enums*, *failures*, dan *clinical copy*.
- **`lib/application/` (Layer 2):** *Abstract ports* (kontrak antarmuka), *use cases*, *coordinators*, dan *Finite State Machine* (`ClinicalSessionFsm`).
- **`lib/infrastructure/` (Layer 3):** Implementasi konkret *adapters* untuk Edge-AI ONNX (`OnnxVideoSessionAdapter`, `PoseWorker`, `FogFeatureExtractor`, `OnnxFogClassifier`), media & playback video, cueing/TTS, persistensi lokal (`SharedPreferences`), serta ekspor PDF/CSV.
- **`lib/presentation/` (Layer 4):** Layar fitur, *CustomPainter* skeleton HUD, grafik `fl_chart`, tema WCAG 2.1, dan 17 komponen *Design System* reusable.
- **`lib/di/` (Composition Root):** Integrasi dependensi *compile-time* menggunakan **Riverpod 3**.

### Alur Pipeline Video-First On-Device Edge-AI

```mermaid
flowchart LR
    subgraph UI["Presentation Layer (Flutter 60 FPS)"]
        CAM["Camera Preview + Standing Guide\n(30 FPS, No Live AI Lag)"]
        REP["Session Report\nCharts + Skeleton Video Replay + PDF/CSV"]
    end

    subgraph NATIVE["Android Native Kotlin Channels"]
        DEC["VideoFrameExtractor.kt\n(MediaMetadataRetriever / 15 Hz)"]
        EXP["SkeletonVideoExporter.kt\n(Burned-in 17-COCO & LB6)"]
        TTS["AndroidTtsChannel.kt\n(Bahasa Indonesia Voice Cues)"]
    end

    subgraph EDGE["Edge-AI Pipeline (Dart Isolate + ONNX Runtime)"]
        YOLO["PoseWorker Isolate\nyolo26n-pose.onnx\n[1, 3, 640, 640] -> 17 COCO KP"]
        DSP["FogFeatureExtractor\nScenario B Batch Exact DSP\nHampel(w=7) + LB6 Norm + 126 FFT"]
        LGBM["OnnxFogClassifier\nlgbm_b15hz.onnx\nRaw X [1, 126] -> p_fog (thr=0.26)"]
        FSM["ClinicalSessionFsm\nmin_run=2 Debounce + Risk Calibration"]
    end

    CAM -->|".mp4 lokal"| DEC
    DEC -->|"YUV/RGB @ 15 Hz"| YOLO
    YOLO -->|"Main-Person 17 KP"| DSP
    DSP -->|"126 Fitur (ddof=0)"| LGBM
    LGBM --> FSM
    FSM -->|"RecordedPoseTrack + Metrics"| REP
    REP -.->|"Opsional Ekspor Video"| EXP
    TTS -.->|"Cue Detik 0/30/60/90/110"| CAM
```

### Finite State Machine (FSM) Sesi Rekaman (`SessionStage`)

```mermaid
stateDiagram-v2
    [*] --> readyToRecord: Buka Kamera & Panduan Berdiri
    readyToRecord --> countdown: User tekan Mulai Rekam
    countdown --> recordingActive: Hitung mundur selesai
    recordingActive --> reviewRecorded: Timer 120s selesai / User tekan Selesai
    reviewRecorded --> readyToRecord: User tekan Ulangi (Retake)
    reviewRecorded --> analyzingVideo: User tekan Kirim untuk Analisis
    analyzingVideo --> reviewRecorded: User batalkan analisis
    analyzingVideo --> summaryReady: Batch Exact DSP + LightGBM selesai
    summaryReady --> [*]: Navigasi ke /session-report/:sessionId
```

### Native Platform Channels (Android Kotlin)

Implementasi natif terletak di `android/app/src/main/kotlin/id/parkinstep/parkinstep/`:

| File Kotlin | Tanggung Jawab |
| :--- | :--- |
| `MainActivity.kt` | Registrasi seluruh `MethodChannel` & lifecycle bridge Flutter ↔ Android. |
| `VideoFrameExtractor.kt` | Ekstraksi frame terukur pada interval `15 Hz` + timestamp aktual dari rekaman `.mp4`. |
| `SkeletonVideoExporter.kt` | Merender ulang rekaman `.mp4` dengan *overlay* 17 COCO keypoints & sorotan LB6 secara offline. |
| `AndroidVideoPlayerChannel.kt` | Pemutar video natif ter-sinkronisasi untuk halaman analitik laporan sesi. |
| `AndroidTtsChannel.kt` | *Text-to-Speech* natif Bahasa Indonesia untuk panduan keselamatan dan instruksi protokol 2 menit. |

---

## 4. Spesifikasi Edge-AI & DSP Biomedis

Seluruh konstanta matematika dan prapemrosesan sinyal dikunci agar mencapai **paritas numerik** terhadap pipeline pelatihan riset (`B_15hz`). Detail kontrak lengkap tersedia di [docs/EDGE_ML_SPEC.md](docs/EDGE_ML_SPEC.md).

### Inventaris Model Produksi (`assets/models/`)

| Model | File Aset | Ukuran | Input Tensor | Input Scaling | Ambang (`thr`) | Peran |
| :--- | :--- | :---: | :--- | :---: | :---: | :--- |
| **`YOLO26n-Pose`** | `assets/models/yolo26n-pose.onnx` | `12 MB` | `float32[1, 3, 640, 640]` RGB NCHW | `/ 255.0` (Letterbox pad `114`) | `det_conf = 0.25` | Ekstraksi 17 COCO keypoints + *Main-Person Selection* (`area * conf * center_penalty`). |
| **`LightGBM+FFT`** | `assets/models/lgbm_b15hz.onnx` | `119 KB` | `float32[1, 126]` | **RAW `X` (UNSCALED)** | `thr_val = 0.26` | Classifier FoG primer (54 trees, `Test F1_pp = 0.6390`, `LOSO F1_pp = 0.6843`). |

### Invarian DSP Skenario B (`B_15hz`)

- **Topologi LB6:** 6 sendi tungkai bawah dari 17 COCO keypoints: `[11: L_Hip, 12: R_Hip, 13: L_Knee, 14: R_Knee, 15: L_Ankle, 16: R_Ankle]`.
- **9 Kanal Tensor (`C = 0..8`):** `x, y, conf, dx, dy, ddx, ddy, bone_x, bone_y` dinormalisasi terhadap median `pelvis_center` dan median `leg_length`.
- **Filter & Windowing:**
  - Interpolasi linear untuk titik `conf < 0.20` (`CONF_VALID_THRES`).
  - Filter Hampel (`HAMPEL_WINDOW = 7`, `HAMPEL_SIGMA = 3.0`, pengali MAD `1.4826`).
  - Filter Butterworth 9 Hz **dilewati** pada `15 Hz` (hanya aktif jika `fs >= 25.0 Hz`).
  - Panjang window `2.0 s` (`T = 30` frame @ 15 Hz), *stride* `1.0 s` (`15` frame, overlap 50%), *debounce* konfirmasi **`MIN_RUN_WINDOWS = 2`**.
- **126 Fitur `LightGBM+FFT` (`Column_0 .. Column_125`, `ddof = 0`):**
  - `0..71` (72 fitur): `mean`, `std (ddof=0)`, `max(|·|)` pada kanal `[x, y, dx, dy]` × 6 sendi.
  - `72..107` (36 fitur): Spektrum *unnormalized RFFT* (`psd = |rfft|^2`) pada `[dx, dy]` × 6 sendi — `log1p(e_loco)` (bin `1..6` = `0,5–3,0 Hz`), `log1p(e_freeze)` (bin `7..14` = `3,5–7,0 Hz`), dan `log1p(e_freeze / e_loco)`.
  - `108..119` (12 fitur): Jarak bilateral & asimetri kecepatan pasangan `(L_Hip, R_Hip)`, `(L_Knee, R_Knee)`, `(L_Ankle, R_Ankle)`.
  - `120..125` (6 fitur): Rata-rata `conf` per sendi LB6.
- **Kalibrasi Skor Risiko UI (`0–100%`):** Probabilitas mentah `p` dipetakan secara *piecewise linear* sehingga `p == thr_val (0.26)` tepat berada pada **`50%`** (ambang zona Normal vs zona FoG).

---

## 5. Tech Stack & Dependensi

| Kategori | Paket / Teknologi | Versi (`pubspec.yaml`) | Kegunaan |
| :--- | :--- | :---: | :--- |
| **Core SDK** | Flutter & Dart SDK | Dart `^3.14.0` | Framework UI lintas platform dengan *Impeller* renderer & AOT ARM64. |
| **State & DI** | `flutter_riverpod` | `^3.5.0` | State management reaktif & *compile-time dependency injection*. |
| **Navigation** | `go_router` | `^18.1.4` | Routing deklaratif, *StatefulShellRoute*, dan *onboarding redirect guard*. |
| **On-Device AI** | `onnxruntime`, `ffi` | `^1.4.1`, `^2.1.0` | Eksekusi lokal `yolo26n-pose.onnx` & `lgbm_b15hz.onnx` (NNAPI / XNNPACK / CPU). |
| **Camera** | `camera` | `^0.12.2` | Akuisisi preview & perekaman video `.mp4` kamera belakang. |
| **Clinical Charts** | `fl_chart` | `^1.3.1` | Timeline FoG 120s, spektrum Freeze Index, dan tren ON/OFF medikasi. |
| **Report Export** | `pdf`, `csv` | `^3.13.1`, `^8.0.0` | Generator laporan klinis A4 PDF & data tabular CSV offline. |
| **Local Storage** | `shared_preferences` | `^2.5.6` | Persistensi status onboarding, preferensi UU PDP, riwayat sesi, dan log obat. |
| **UI & Typography** | `google_fonts`, `flutter_svg`, `material_ui` | `^9.0.0`, `^2.5.0`, `^1.1.0` | Tipografi `Plus Jakarta Sans`, aset vektor SVG merek ParkinStep, & komponen Material. |
| **Code Quality** | `flutter_lints` | `^6.0.0` | Linting + analyzer ketat (`strict-casts`, `strict-inference`, `strict-raw-types`). |

---

## 6. Struktur Direktori

```text
Front-End-FP-Biomedic-ParkinStep/
├── android/                                   # Konfigurasi Gradle (Java 17) & Kotlin Platform Channels
│   └── app/src/main/kotlin/id/parkinstep/parkinstep/
│       ├── MainActivity.kt
│       ├── VideoFrameExtractor.kt             # Ekstraksi frame 15 Hz dari .mp4
│       ├── SkeletonVideoExporter.kt           # Ekspor video dengan overlay skeleton
│       ├── AndroidVideoPlayerChannel.kt       # Native video playback
│       └── AndroidTtsChannel.kt               # Native TTS Bahasa Indonesia
├── ios/                                       # Konfigurasi Runner iOS (Xcode / Swift)
├── assets/
│   ├── branding/                              # SVG lockup terang/gelap, ikon master, & mono klinis
│   └── models/
│       ├── yolo26n-pose.onnx                  # Pose estimator 17 COCO keypoints (12 MB)
│       └── lgbm_b15hz.onnx                    # Classifier FoG 126 fitur (119 KB)
├── docs/                                      # Spesifikasi teknis lengkap (PRD, Arsitektur, Edge-ML, UI/UX)
├── lib/
│   ├── main.dart                              # Entry point & ProviderScope bootstrap
│   ├── app/                                   # ParkinStepApp & GoRouter (router.dart)
│   ├── domain/                                # LAYER 1: Pure Dart (entities, enums, value_objects, errors)
│   ├── application/                           # LAYER 2: Ports, use_cases, controllers, clinical_session_fsm.dart
│   ├── infrastructure/                        # LAYER 3: Concrete adapters
│   │   ├── edge_ai/                           # ONNX adapters, PoseWorker, YoloPoseCodec, FogFeatureExtractor
│   │   ├── cueing/                            # System cueing, voice guide (TTS), emergency alert
│   │   ├── export/                            # ClinicalPdfExporter & ClinicalCsvExporter
│   │   ├── persistence/                       # Local onboarding & dashboard repositories
│   │   ├── network/                           # Auth gateway adapter
│   │   └── video/                             # Recorded media & native video player adapters
│   ├── presentation/                          # LAYER 4: Theme, 17 design-system widgets, & feature screens
│   │   ├── theme/                             # app_colors.dart, app_typography.dart, app_theme.dart
│   │   ├── widgets/design_system/             # ParkinPrimaryPillButton, ParkinRiskGauge, dll.
│   │   └── features/                          # onboarding, home, session_prep, metronome, live_session, analytics, history, help, settings
│   └── di/                                    # Composition root Riverpod providers
├── test/                                      # Unit, FSM, golden parity, export, & widget test suites
│   ├── domain/
│   ├── application/
│   ├── infrastructure/                        # Termasuk test paritas 126 fitur FFT & YOLO codec
│   ├── presentation/
│   └── fixtures/fog_golden_pdfe16_1.json      # Golden fixture uji paritas numerik
├── AGENT_RULES.md                             # Guardrails rekayasa & aturan kontributor
├── analysis_options.yaml                      # Aturan Dart analyzer & linter ketat
└── pubspec.yaml                               # Manifest paket & aset Flutter
```

---

## 7. Peta Navigasi & Layar Aplikasi

Navigasi dikelola secara deklaratif oleh `GoRouter` ([lib/app/router.dart](lib/app/router.dart)) dengan *redirect guard* otomatis berbasis status penyelesaian onboarding & persetujuan UU PDP:

| Rute | Layar (`Screen`) | Keterangan |
| :--- | :--- | :--- |
| `/welcome` | `WelcomeScreen` | Layar sambutan gelap (`#0B1B2B`), pilihan masuk akun atau mode lokal offline. |
| `/consent` | `ConsentScreen` | Persetujuan granular privasi data **UU PDP** & kebijakan *Zero Raw-Video Retention*. |
| `/home` | `HomeDashboardScreen` | Tab Beranda (3 kartu aksi utama, pengingat harian, ringkasan sesi terakhir, carousel riwayat, *Medication Log Sheet*, *Privacy Shield*). |
| `/history` | `HistoryTabScreen` | Tab Riwayat longitudinal seluruh sesi skrining & filter status medikasi `ON`/`OFF`. |
| `/help` | `HelpTabScreen` | Tab Bantuan panduan pemasangan kamera `2–3 m`, penjelasan FoG, & keselamatan pasien. |
| `/settings` | `SettingsTabScreen` | Tab Pengaturan preferensi privasi, suara, dan profil pengguna. |
| `/select-test` | `TestSelectionScreen` | Pemilihan 1 dari 3 protokol skrining 2 menit (`360°`, `Bolak-Balik`, `Duduk-Berdiri`). |
| `/pre-flight` | `PreFlightChecklistScreen` | Checklist 4 syarat keselamatan lantai/ruang + pemilihan status obat Levodopa (`ON`/`OFF`). |
| `/metronome` | `MetronomeRasScreen` | Metronom RAS mandiri (`60–110 BPM`) dengan *pulse ring* dan kontrol *diamond stepper* `45°`. |
| `/session-live` | `LiveSessionScreen` | Kamera preview + *Standing Guide*, perekaman 2 menit terpandu suara, review, dan progres analisis Edge-AI. |
| `/session-report/:sessionId` | `SessionReportScreen` | Laporan klinis lengkap: *Risk Gauge*, 3 grafik `fl_chart`, replay video+skeleton, dan ekspor **PDF/CSV**. |

---

## 8. Design System & Aksesibilitas Parkinson

Antarmuka ParkinStep mengikuti spesifikasi [docs/UI_UX_SPEC.md](docs/UI_UX_SPEC.md) dan [docs/DESIGN.md](docs/DESIGN.md) yang dioptimalkan bagi lansia `60+ tahun` dengan tremor tangan dan bradikinesia:

### Sistem Warna Terverifikasi WCAG 2.1

| Peran | Token | HEX | Kontras Terukur | Penggunaan |
| :--- | :--- | :---: | :---: | :--- |
| **Kanvas Gelap** | `bg/dark-canvas` | `#0B1B2B` | `17.41:1` (AAA vs Putih) | Layar Welcome, Kamera, dan konteks kontras tinggi. |
| **Wibawa Klinis** | `brand/royal-navy` | `#234085` | `9.80:1` (AAA vs Putih) | Judul layar terang, *diamond stepper*, jarum gauge, teks PDF. |
| **Aksi Utama** | `brand/clinical-azure` | `#0077B6` | `4.87:1` (AA vs Putih) | Tombol CTA primer, kartu fitur vertikal, kurva garis utama. |
| **Aksen Ritmis** | `brand/rhythm-aqua` | `#1AEAD8` | `11.45:1` (AAA vs `#0B1B2B`) | Cincin pulse metronom RAS, sorotan instruksi gerak, bar progres. |
| **Permukaan Es** | `surface/soft-ice` | `#D8F1FC` | `8.35:1` (AAA vs Navy) | Tombol sekunder, latar kartu informasi halus. |
| **Semantik Klinis** | Normal / Warning / Alert | `#22D399` / `#F59E0B` / `#DC2626` | AA–AAA | Status Normal, status OFF Obat/Peringatan, dan status FoG Aktif (selalu didampingi ikon + teks). |

### Prinsip Ergonomi Motorik

- **Target Sentuh Besar:** Seluruh tombol aksi utama memiliki tinggi minimum **`56–64 dp`** dan diletakkan konsisten di zona ibu jari.
- **Zero Thin Sliders / Mandatory Swipes:** Kontrol angka (seperti BPM metronom) menggunakan tombol **diamond stepper 45°** berjarak lapang, bukan slider tipis yang sulit dioperasikan saat tremor.
- **Tipografi Keterbacaan Tinggi:** Menggunakan `Plus Jakarta Sans` dengan angka **tabular (`fontFeatures: [FontFeature.tabularFigures()]`)** agar timer `02:00` dan skor tidak bergoyang, serta teruji terhadap *font scaling* hingga **`1.5×`** pada viewport `360×640 dp`.

---

## 9. Panduan Instalasi, Konfigurasi & Build

### Prasyarat (*Prerequisites*)

- **Flutter SDK** dengan **Dart SDK `^3.14.0`**
- **Android Studio / Android SDK** dengan **JDK 17** (`sourceCompatibility = JavaVersion.VERSION_17`)
- **Xcode** (opsional, khusus kompilasi target iOS)
- Perangkat Android fisik (disarankan ARM64, RAM >= 4 GB) untuk pengujian kamera & ONNX Runtime secara nyata

### Instalasi Dependensi

```bash
git clone <repository-url>
cd Front-End-FP-Biomedic-ParkinStep
flutter pub get
```

### Variabel Build-Time (`--dart-define`)

Aplikasi tidak menyimpan *hardcoded secrets* di dalam kode. Seluruh konfigurasi mode inferensi dan integrasi disuntikkan saat *compile time*:

| Flag `--dart-define` | Nilai Valid | Default | Deskripsi |
| :--- | :--- | :---: | :--- |
| `PARKIN_EDGE_MODE` | `onnx` \| *(kosong)* | *(kosong)* | Mengaktifkan kamera nyata + inferensi lokal `yolo26n-pose.onnx` & `lgbm_b15hz.onnx`. Jika kosong, aplikasi berjalan dalam mode **Synthetic Preview** deterministik. |
| `PARKIN_POSE_EP` | `nnapi` \| `xnnpack` \| `cpu` | `nnapi` | Memilih *Execution Provider* ONNX Runtime untuk model pose. |
| `PARKIN_ORT_BENCH` | `true` \| `false` | `false` | Mengaktifkan pencatatan benchmark latensi inferensi ONNX Runtime (`OrtBenchmark`). |
| `PARKINSTEP_API_BASE_URL` | URL HTTPS | *(kosong)* | Base URL opsional untuk sinkronisasi backend API (kosongkan untuk 100% lokal). |

### Menjalankan Aplikasi (*Run*)

```bash
# 1. Mode Synthetic Preview (pengembangan UI cepat / emulator tanpa kamera)
flutter run

# 2. Mode Produksi On-Device Edge-AI (kamera nyata + ONNX Runtime NNAPI)
flutter run --dart-define=PARKIN_EDGE_MODE=onnx

# 3. Mode On-Device Edge-AI dengan XNNPACK CPU + logging benchmark latensi
flutter run \
  --dart-define=PARKIN_EDGE_MODE=onnx \
  --dart-define=PARKIN_POSE_EP=xnnpack \
  --dart-define=PARKIN_ORT_BENCH=true
```

### Build Rilis (*Production Build*)

```bash
# Build Android Release APK (dengan On-Device ONNX aktif)
flutter build apk --release --dart-define=PARKIN_EDGE_MODE=onnx

# Build Android App Bundle (AAB) untuk distribusi Play Store
flutter build appbundle --release --dart-define=PARKIN_EDGE_MODE=onnx

# Build Split-per-ABI APK (ukuran installer lebih ramping per arsitektur)
flutter build apk --release --split-per-abi --dart-define=PARKIN_EDGE_MODE=onnx
```

---

## 10. Pengujian & Jaminan Kualitas

Repositori menerapkan piramida pengujian berlapis di direktori `test/` beserta konfigurasi analyzer ketat di [analysis_options.yaml](analysis_options.yaml) (`strict-casts`, `strict-inference`, `strict-raw-types`, `avoid_print`):

| Lapisan Tes | Direktori | Cakupan Utama |
| :--- | :--- | :--- |
| **Domain Unit Tests** | `test/domain/` | Validasi entitas sesi, preferensi UU PDP, `RecordedPoseTrack`, dan kalibrasi skor risiko. |
| **Application & FSM Tests** | `test/application/` | Transisi `ClinicalSessionFsm`, *use cases* onboarding, dashboard, dan koordinator sesi. |
| **Infrastructure & Parity Tests** | `test/infrastructure/` | Paritas 126 fitur FFT terhadap *golden fixture* (`test/fixtures/fog_golden_pdfe16_1.json`), dekoder `YoloPoseCodec`, serta generator PDF/CSV. |
| **Presentation Widget Tests** | `test/presentation/` | Pengujian widget seluruh layar utama (onboarding, beranda, pre-flight, metronom, live session, analitik, dan riwayat). |

### Menjalankan Verifikasi

```bash
# Analisis statis (wajib 0 error & 0 warning sebelum merge)
dart analyze

# Jalankan seluruh test suite
flutter test

# Jalankan khusus uji paritas Edge-AI & DSP
flutter test test/infrastructure/fog_feature_extractor_test.dart test/infrastructure/yolo_pose_codec_test.dart

# Jalankan seluruh test dengan laporan coverage
flutter test --coverage
```

---

## 11. Indeks Dokumentasi Teknis

Seluruh keputusan arsitektur, kontrak matematika, privasi, dan desain visual terdokumentasi sebagai *Single Source of Truth* pada direktori `docs/`:

| Dokumen | Fokus & Cakupan |
| :--- | :--- |
| [docs/PRD.md](docs/PRD.md) | *Product Requirements Document*, persona, ruang lingkup MVP vs Fase 2, FR & NFR. |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Blueprint Clean Architecture, batas modul, *concurrency*, dan *state machine*. |
| [docs/EDGE_ML_SPEC.md](docs/EDGE_ML_SPEC.md) | Kontrak bit-exact Edge-ML (`YOLO26n-Pose`, `LightGBM+FFT`, LB6, 126 fitur FFT, `StandardScaler`). |
| [docs/UI_UX_SPEC.md](docs/UI_UX_SPEC.md) | Spesifikasi antarmuka 10 layar, komponen reusable, dan standar aksesibilitas Parkinson. |
| [docs/DESIGN.md](docs/DESIGN.md) | Arah desain visual, sistem warna WCAG 2.1, tipografi, dan catatan keputusan desain. |
| [docs/DATA_PRIVACY_AND_CLINICAL_SAFETY.md](docs/DATA_PRIVACY_AND_CLINICAL_SAFETY.md) | Kepatuhan UU PDP Indonesia, kebijakan *Zero Raw-Video Retention*, dan protokol keselamatan klinis. |
| [docs/LOCAL_STORAGE_AND_SYNC.md](docs/LOCAL_STORAGE_AND_SYNC.md) | Desain penyimpanan lokal *offline-first* dan antrean sinkronisasi *outbox*. |
| [docs/API_CONTRACT.md](docs/API_CONTRACT.md) | Kontrak REST API, *idempotency*, dan format payload sinkronisasi backend. |
| [docs/TESTING_AND_BENCHMARK_PLAN.md](docs/TESTING_AND_BENCHMARK_PLAN.md) | Strategi pengujian, uji paritas numerik 14 trial, dan target benchmark perangkat. |
| [AGENT_RULES.md](AGENT_RULES.md) | Guardrails rekayasa, larangan perubahan sepihak invarian DSP, dan aturan kontributor. |

---

## 12. Privasi Data, Keselamatan Klinis & Disclaimer

- **Privacy by Default (UU PDP):** ParkinStep dirancang beroperasi 100% lokal di perangkat. Secara default, aplikasi menerapkan kebijakan ***Zero Raw-Video Retention*** (tidak mengunggah video mentah ke cloud dan tidak menyimpannya ke galeri publik tanpa tindakan eksplisit pengguna) serta melarang pencetakan PII maupun koordinat pose mentah ke log sistem.
- **Keselamatan Fisik Saat Pengujian:** Setiap sesi tes diwajibkan melewati *Pre-Flight Safety Checklist* (lantai kering bebas kabel, ruang gerak aman, keberadaan kursi kokoh/pendamping, dan alas kaki stabil).
- **Clinical Disclaimer:** *ParkinStep adalah perangkat lunak skrining biomedis dan alat bantu stimulasi ritmis (RAS) non-diagnostik. Hasil probabilitas FoG, Freeze Index, serta laporan PDF/CSV yang dihasilkan **bukan merupakan diagnosis medis** dan tidak menggantikan evaluasi, penyesuaian dosis obat, maupun keputusan klinis dokter spesialis saraf.*

---

## 13. Alur Kerja Kontribusi

Kontributor wajib mematuhi seluruh aturan pada [AGENT_RULES.md](AGENT_RULES.md):

1. **Conventional Commits:** Gunakan format `<type>(<scope>): <description>` (contoh: `feat(edge-dsp): tambah validasi paritas bin FFT 15 Hz`, `fix(ui): perbaiki kontras lencana status ON/OFF`).
2. **Larangan Ubah Invarian ML Sepihak:** Konstanta topologi LB6, parameter Hampel (`w=7, sigma=3.0`), `ddof=0`, rentang bin FFT (`3,5–7,0 Hz`), dan aturan *unscaled input* `LightGBM+FFT` tidak boleh diubah tanpa pelatihan ulang model dan kelulusan uji paritas numerik.
3. **Syarat Pre-Merge:**
   - `dart analyze` lulus tanpa *warning* atau *error*.
   - Seluruh `flutter test` lulus 100%.
   - Perubahan UI wajib mematuhi standar kontras WCAG 2.1 dan target sentuh ramah tremor (`>= 56–64 dp`).
