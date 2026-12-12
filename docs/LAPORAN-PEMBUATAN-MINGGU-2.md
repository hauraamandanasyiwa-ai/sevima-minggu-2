# Laporan Pembuatan Sistem — Minggu 2

## Refinement UML, Use Case, Sequence Diagram & SOLID Lengkap

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Desain Arsitektur Sistem Akademis — Minggu 2  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 2:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-2  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-2.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-2/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-2.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Penyempurnaan paket desain arsitektur SEVIMA-Mini melalui pembuatan Use Case Diagram, Sequence Diagram (skenario PMB & Validasi KRS dengan alternate flow), audit kritik mandiri AI, refactoring God Object, serta penerapan prinsip SOLID lengkap (SRP, OCP, LSP, ISP, DIP) dan pola desain Factory, Observer, dan Strategy.

## 2. Komponen & Fitur Utama yang Dibangun

- Revisi Class Diagram bebas God Object (< 10 method/class) dengan SOLID lengkap, Service Layer, Factory (UserFactory), Observer (EventBus + IEventSubscriber), dan Strategy (IValidationRule).
- Use Case Diagram dengan pemisahan aktor peran (Calon Mahasiswa, Mahasiswa, Dosen Pengampu, Dosen PA, Admin Akademik, Sistem PMB, Layanan Bank) serta relasi <<include>> dan <<extend>>.
- Sequence Diagram PMB & Validasi KRS lengkap dengan loop, self-call, pesan asinkron, dan blok alt (alternate flow / error handling spesifik).
- Perbandingan visual Before (Minggu 1) vs After (Minggu 2) beserta 12 iterasi prompt terbaik dan refleksi OPAR.
- Kompilasi dokumen PDF resmi: ADR-001 s.d. ADR-007 (ADR-architecture-decisions.pdf) dan paket Final-UML-diagram.pdf.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`diagrams/class-diagram.mmd`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/blob/main/diagrams/class-diagram.mmd) | Class Diagram revisi final (SOLID, Factory, Observer, Strategy) |
| [`diagrams/usecase-diagram.mmd`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/blob/main/diagrams/usecase-diagram.mmd) | Use Case Diagram lengkap dengan System Boundary |
| [`diagrams/sequence-pmb.mmd`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/blob/main/diagrams/sequence-pmb.mmd) | Sequence Diagram alur PMB dengan alternate flow |
| [`diagrams/sequence-krs.mmd`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/blob/main/diagrams/sequence-krs.mmd) | Sequence Diagram validasi KRS dengan loop & alt |
| [`docs/Final-UML-diagram.pdf`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/blob/main/docs/Final-UML-diagram.pdf) | Kompilasi seluruh UML Diagram final (PDF) |
| [`docs/ADR-architecture-decisions.pdf`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/blob/main/docs/ADR-architecture-decisions.pdf) | Dokumen ADR-001 s.d. ADR-007 (PDF) |

## 4. Pengujian, Validasi & Cara Menjalankan

Sinkronisasi 100% antara nama class/method di Class Diagram dengan seluruh pesan pada Sequence Diagram, dilengkapi bukti visual Before-After PNG dan panduan Viva.

```bash
Buka docs/Final-UML-diagram.pdf dan docs/ADR-architecture-decisions.pdf langsung dari repositori GitHub.
```

## 5. Riwayat Commit GitHub (Minggu 2)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`9270b9b`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/commit/9270b9b) | 2026-11-20 | docs(adr): perbarui ADR PDF (ADR-001 s.d. ADR-007), Final UML PDF, panduan Viva, dan README Minggu 2 |
| [`2ae582c`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/commit/2ae582c) | 2026-11-20 | docs(prompts): tambahkan 6 iterasi prompt Minggu 2, before-after, dan refleksi OPAR |
| [`ce57aa9`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/commit/ce57aa9) | 2026-11-20 | refactor(diagram): sinkronkan Class Diagram dengan SOLID lengkap, Observer, DIP, ISP, dan Service Layer [AI-assisted] |
| [`3c91128`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/commit/3c91128) | 2026-11-20 | feat(diagram): tambahkan Sequence Diagram PMB dan Validasi KRS lengkap dengan alternate flow [AI-assisted] |
| [`b5b72ed`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/commit/b5b72ed) | 2026-11-20 | feat(diagram): tambahkan Use Case Diagram SEVIMA-Mini dengan relasi include dan extend [AI-assisted] |
| [`0264b7a`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/commit/0264b7a) | 2026-11-19 | docs(adr): tambahkan Architecture Decision Record (PDF) dan perbarui README final |

## 6. Lampiran Cuplikan Kode Utama (Minggu 2)

### `diagrams/usecase-diagram.mmd` ([Lihat kode lengkap di GitHub (92 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/blob/main/diagrams/usecase-diagram.mmd))

````mermaid
%% SEVIMA-Mini Use Case Diagram (Minggu 2 - Refinement & Skenario)
%% Aktor: Calon Mahasiswa, Mahasiswa, Dosen Pengampu, Dosen PA, Admin Akademik, Sistem PMB, Layanan Pembayaran Bank
%% Relasi: Association (---), <<include>> (wajib: base --> included), <<extend>> (opsional: extension --> base)
flowchart LR
    %% ==========================================
    %% AKTOR EKSTERNAL (Di luar System Boundary)
    %% ==========================================
    CalonMahasiswa(["[Aktor] Calon Mahasiswa"])
    Mahasiswa(["[Aktor] Mahasiswa"])
    DosenPengampu(["[Aktor] Dosen Pengampu"])
    DosenPA(["[Aktor] Dosen PA"])
    Admin(["[Aktor] Admin Akademik"])
    SistemPMB(["[Sistem] Sistem PMB"])
    BankGateway(["[Sistem] Layanan Pembayaran Bank"])

    %% ==========================================
    %% SYSTEM BOUNDARY: SEVIMA-Mini
    %% ==========================================
    subgraph SEVIMA_Mini ["System Boundary: SEVIMA-Mini"]
        direction TB

        %% Modul PMB
        UC_Daftar(["Daftar Calon Mahasiswa"])
        UC_Unggah(["Unggah Berkas PMB"])
        UC_Verif(["Verifikasi Berkas PMB"])
        UC_NIM(["Terbitkan NIM & Akun"])

        %% Modul KRS
        UC_IsiKRS(["Isi KRS"])
        UC_CekPrasyarat(["Cek Prasyarat Mata Kuliah"])
        UC_CekSKS(["Cek Batas Maks 24 SKS"])
        UC_CekBentrok(["Cek Jadwal Bentrok"])
        UC_ApproveKRS(["Approve KRS"])
        UC_RevisiKRS(["Ajukan Revisi KRS"])

        %% Modul Akademik, Nilai & Presensi
        UC_InputNilai(["Input Nilai"])
        UC_Transkrip(["Generate Transkrip"])
        UC_KelolaJadwal(["Kelola Mata Kuliah & Jadwal"])
        UC_Presensi(["Catat Presensi QR"])

        %% Modul Keuangan / SPP
        UC_BayarSPP(["Bayar SPP"])
        UC_BayarDenda(["Bayar Denda Keterlambatan"])
    end

    %% ==========================================
    %% ASOSIASI AKTOR -> USE CASE
    %% ==========================================
    CalonMahasiswa --- UC_Daftar
    SistemPMB --- UC_Daftar
    SistemPMB --- UC_Verif
    Admin --- UC_Verif
    Admin --- UC_KelolaJadwal

# ... (dipotong untuk ringkasan laporan; total 92 baris — lihat lengkap di GitHub)
````
### `diagrams/sequence-krs.mmd` ([Lihat kode lengkap di GitHub (63 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-2/blob/main/diagrams/sequence-krs.mmd))

````mermaid
%% SEVIMA-Mini Sequence Diagram: Validasi & Pengajuan KRS
%% Partisipan sinkron dengan Class Diagram: KRSManager, KRSValidator, AkademikRepository, NotificationService
%% Mencakup Loop, Self-Call, Strategy Pattern, Pengumpulan Semua Error, Pesan Asinkron, dan Alternate Flow (alt)
sequenceDiagram
    autonumber
    actor Mahasiswa as Mahasiswa
    participant KRSManager as KRSManager
    participant KRSValidator as KRSValidator
    participant AkademikRepository as AkademikRepository
    participant NotificationService as NotificationService
    actor DosenPA as DosenPA

    Mahasiswa->>+KRSManager: submitKRS(mahasiswa, daftarCourse)
    KRSManager->>+KRSValidator: validasiKRS(mahasiswa, daftarCourse)

    %% ==========================================
    %% PROSES VALIDASI (LOOP + SELF-CALL)
    %% ==========================================
    KRSValidator->>+AkademikRepository: getRiwayatNilaiLulus(mahasiswa.nim)
    AkademikRepository-->>-KRSValidator: daftarCourseLulus

    KRSValidator->>+AkademikRepository: getEnrollmentAktif(mahasiswa.nim, semesterAktif)
    AkademikRepository-->>-KRSValidator: daftarEnrollmentAktif

    loop Untuk setiap Course dalam daftarCourse
        KRSValidator->>KRSValidator: cekPrasyarat(course, daftarCourseLulus)
        KRSValidator->>KRSValidator: cekDuplicateEnrollment(course, daftarEnrollmentAktif)
    end

    %% Self-call menghitung total SKS dan cek bentrok jadwal
    KRSValidator->>KRSValidator: hitungTotalSKS(daftarCourse, daftarEnrollmentAktif)
    KRSValidator->>KRSValidator: cekJadwalBentrok(daftarCourse, daftarEnrollmentAktif)
    Note right of KRSValidator: Best practice: kumpulkan SEMUA error<br/>ke dalam ValidationResult (jangan berhenti di error pertama)

    KRSValidator-->>-KRSManager: ValidationResult(isValid, daftarError)

    %% ==========================================
    %% ALTERNATE FLOW (HAPPY PATH & ERROR HANDLING)
    %% ==========================================
    alt Semua validasi LOLOS (daftarError kosong)
        KRSManager->>+AkademikRepository: simpanEnrollment(mahasiswa, daftarCourse, "PENDING_APPROVAL")
        AkademikRepository-->>-KRSManager: daftarEnrollmentTersimpan

        %% Pesan Asinkron via Observer Pattern
        KRSManager-)NotificationService: notifySubscribers("KRS_SUBMITTED", mahasiswa, dosenPA)
        KRSManager-->>Mahasiswa: KRS berhasil diajukan (Status: PENDING_APPROVAL)

        activate NotificationService
        NotificationService-)DosenPA: Notifikasi asinkron: Mahasiswa mengajukan KRS untuk direview
        deactivate NotificationService

    else Prasyarat mata kuliah belum lulus
        KRSManager-->>Mahasiswa: KRS Ditolak — Prasyarat belum lulus (misal: "Struktur Data wajib lulus Algoritma & Pemrograman")

    else Total SKS melebihi batas maksimal 24 SKS
# ... (dipotong untuk ringkasan laporan; total 63 baris — lihat lengkap di GitHub)
````
