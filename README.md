# AkunKu

**Banyak akun AI, satu aplikasi. Satu grup, satu tim.**

AkunKu adalah aplikasi Android untuk mengelola banyak akun AI sekaligus dan menyuruh mereka bekerja bersama dalam grup — seperti punya tim sendiri di dalam HP. Tambahkan akun-akunmu, masukkan ke grup, tag `@nama`, dan mereka membalas langsung di grup yang sama.

Dikembangkan oleh **Muhammad Ade Apriansyah** · [github.com/adeapriansyah](https://github.com/adeapriansyah)

## 📸 Preview tampilan

| Buku Panduan | Chat Grup |
|---|---|
| ![Buku Panduan AkunKu](preview/buku-panduan.png) | ![Chat grup AkunKu](preview/chat-grup.png) |

| Bab Chat Grup | Tema |
|---|---|
| ![Bab chat grup di buku panduan](preview/bab-chat-grup.png) | ![Tema AkunKu](preview/tema.png) |

## ⬇️ Unduh

Ambil APK terbaru di halaman **[Releases](../../releases)**. Ukuran sekitar 53 MB.

## ✨ Fitur utama

- **Banyak akun dalam satu aplikasi** — login beberapa akun AI, tiap akun sesinya terisolasi, pindah akun tanpa logout-login lagi.
- **Grup tim** — masukkan akun ke grup, perintah cukup sekali, tag `@nama` untuk menyuruh anggota tertentu, balasan tampil di grup yang sama.
- **4 mode kerja grup:**
  - **Paralel** — semua anggota kerja barengan, cocok untuk QC dan kumpul pendapat.
  - **Tinjauan** — draf awal → tinjau silang → sintesis final, cocok mematangkan naskah/ide.
  - **Relay A2A** — estafet: anggota yang membalas men-tag anggota berikutnya, rantai jalan sendiri.
  - **Komandan** — satu anggota jadi ketua: membagi tugas, anggota jalan paralel, komandan merangkum hasil.
- **Approval otomatis** — permintaan izin dari akun anggota diterima otomatis, termasuk mode tanpa kecuali, lengkap dengan log audit.
- **Tetap jalan di latar** — keluar aplikasi pun tim tetap bekerja; ada notifikasi kecil penanda, dan balasan yang belum selesai dilanjutkan sinkronisasinya otomatis saat aplikasi dibuka lagi.
- **Buku panduan di dalam aplikasi** — menu Tur Panduan berisi daftar bab lengkap semua tombol dan fitur, tinggal gulir membaca.
- **Tema Senja Gradasi** dan tema warna lain, tampilan simpel mirip aplikasi chat.
- **Bahasa Indonesia penuh.**
- **Cadangan terenkripsi `.maam`** — ekspor semua akun, grup, dan sesi login dengan passphrase, impor di HP lain tanpa login ulang.
- **Pantau kuota** tiap akun langsung dari daftar kontak.

## 📱 Syarat

- Android 7.0 (API 24) ke atas
- Prosesor arm64 (hampir semua HP modern)
- Internet untuk login dan chat akun AI

## 🚀 Cara install

1. Unduh APK dari halaman [Releases](../../releases).
2. Buka berkas APK. Bila Android meminta izin **install dari sumber tidak dikenal**, izinkan untuk aplikasi file/browser yang kamu pakai.
3. Install seperti biasa. Update berikutnya tinggal install timpa APK baru — akun dan login tidak hilang.
4. Saat pertama menyuruh tim bekerja, izinkan **notifikasi** bila diminta, dan sebaiknya kecualikan AkunKu dari penghemat baterai agar proses latar tidak dimatikan. Jangan geser-bunuh AkunKu dari recent apps selagi tim bekerja.

## 🧭 Cara pakai singkat

1. **Tambah akun** — ketuk tombol `+`, beri nama tampilan, lalu login akun AI-mu di halaman masuk.
2. **Buat grup** — menu Kontak/Pesan → buat grup → pilih anggota.
3. **Suruh tim** — tulis perintah di grup, tag `@nama` untuk anggota tertentu atau kirim ke semua anggota. Pilih mode Paralel/Tinjauan/Relay/Komandan sesuai kebutuhan.
4. **Bingung?** Buka menu **Saya → Tur Panduan**, semua tombol dan fitur dijelaskan per bab.

## ⚠️ Peringatan penting — baca dulu

- AkunKu **bukan aplikasi resmi Muse/Meta** dan tidak berafiliasi dengan mereka.
- Login akun AI lewat aplikasi pihak ketiga seperti ini **berisiko akun kena flag, dibatasi, atau diblokir** oleh penyedia layanan. Risiko itu tanggung jawab pengguna.
- Sangat disarankan memakai **akun cadangan**, bukan akun utama.
- Jangan login banyak akun dari satu IP/jaringan yang sama secara berlebihan; gunakan dengan wajar.
- Approval otomatis tanpa kecuali akan menerima semua permintaan izin yang muncul — aktifkan hanya bila kamu paham risikonya, dan periksa log auditnya.

## 🔒 Privasi

Cookie dan sesi login akunmu tersimpan **lokal di HP kamu sendiri**. AkunKu tidak punya server pusat yang menampung akun pengguna. Rincian di [PRIVACY.md](PRIVACY.md).

## 📝 Riwayat versi

Lihat [CHANGELOG.md](CHANGELOG.md).

---

<sub>Sebagian komponen sumber terbuka multi-agent-account-manager digunakan di bawah Apache License 2.0; pemberitahuan hak cipta dan lisensi asal dipertahankan, teks lengkap: https://www.apache.org/licenses/LICENSE-2.0 — disediakan "sebagaimana adanya" tanpa jaminan.</sub>
