<div align="center">
  <img src="docs/assets/app_icon.png" width="100" alt="Logo Kazeru" />
  <h1>Kazeru</h1>

  <p>
    <a href="https://github.com/kouzen-neo/kazeru/releases/latest"><img src="https://img.shields.io/github/v/release/kouzen-neo/kazeru?style=for-the-badge&color=f0a43a" alt="Rilis terbaru"></a>
    <img src="https://img.shields.io/badge/Windows-10%2F11-0078D4.svg?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
    <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-000000.svg?style=for-the-badge&logo=apple&logoColor=white" alt="macOS">
    <img src="https://img.shields.io/badge/Linux-x86__64-FCC624.svg?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
    <img src="https://img.shields.io/badge/Rust-native-b7410e.svg?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  </p>

  <p>
    <a href="README.md"><img src="https://img.shields.io/badge/EN-6e7681.svg?style=for-the-badge" alt="English"></a>
    <a href="README.id.md"><img src="https://img.shields.io/badge/ID-0078D4.svg?style=for-the-badge" alt="Bahasa Indonesia"></a>
  </p>
</div>

Kazeru adalah penerjemah manga dan komik untuk desktop, dibuat dengan Rust. Kazeru menemukan balon
dialog dan teks bebas di halaman dengan AI di perangkat, menerjemahkannya dengan penyedia LLM
pilihanmu (atau yang lokal seperti Ollama atau LM Studio), menghapus tulisan aslinya, lalu
menata terjemahannya kembali di halaman. Ada editor halaman, pembaca, dan ekspor CBZ/PDF.

Repositori ini berisi **rilis** dan catatan perubahan; kode sumbernya privat.

---

## Unduh

Ambil versi terbaru di **[Releases](https://github.com/kouzen-neo/kazeru/releases/latest)**.

| Sistem | File | Cara pasang |
|---|---|---|
| Windows 10/11 (64-bit) | `KZRS-Setup-<versi>-x64.exe` | Jalankan dan ikuti langkahnya (tidak perlu admin). `KZRS-<versi>-x64.msi` adalah aplikasi yang sama untuk IT / PC kantor. |
| Linux x86_64 (Ubuntu 24.04, Debian 13, Fedora 39, Mint 22 atau lebih baru) | `KZRS-<versi>-x86_64.AppImage` | Jadikan executable (`chmod +x`, atau Properties → Allow executing) lalu buka. Ada juga `.tar.gz` dengan `install.sh` untuk menu aplikasi. |
| macOS 13.4 atau lebih baru (Apple Silicon: M1 sampai M5) | `KZRS-<versi>-macos-arm64.dmg` | Buka `.dmg` lalu seret **Kazeru** ke **Applications**. Mac Intel belum didukung. |

Aplikasinya belum ditandatangani (code signing), jadi sistem akan bertanya sekali:

- **Windows**: "Windows protected your PC" → **More info** → **Run anyway**.
- **macOS**: buka Kazeru sekali, lalu **System Settings** → **Privacy & Security** → **Open Anyway**.
- **Linux AppImage**: kalau tidak mau jalan, pasang `libfuse2`, atau jalankan dengan `--appimage-extract-and-run`.

Inpainting Hayai sudah ada di aplikasi. Model OCR, LaMa, dan AI Upscaler (opsional) diunduh dari dalam aplikasi saat pertama kali dibutuhkan
(Settings > Models). AI Upscaler memakai Real-ESRGAN realesr-animevideov3, Copyright (c) 2021
Xintao Wang, BSD 3-Clause License.

---

## Fitur utama

- **Banyak format masukan**: gambar, folder, ZIP / CBZ, EPUB dan PDF.
- **Vision lokal**: deteksi balon, OCR, inpainting dan penataan teks berjalan di komputermu; yang
  dikirim ke penyedia terjemahan hanya potongan balon dan baris teksnya (satu gambar berisi potongan itu
  per permintaan), tidak pernah halaman utuh atau file-mu.
- **LLM apa saja atau tanpa API key**: Google Gemini, Anthropic Claude, OpenAI, OpenRouter, Zen,
  OpenCode Go, endpoint yang kompatibel dengan OpenAI (Ollama, LM Studio, vLLM...), Kazeru Local
  offline (KazeGemPT via llama.cpp), atau terjemahan mesin tanpa key (DeepL, Google Translate,
  Bing, Yandex), dengan cadangan offline Inggris ke Indonesia di belakangnya.
- **Hasil rapi**: inpainting Hayai / LaMa, pemenggalan baris sesuai balon, teks Jepang vertikal,
  22 font komik bawaan dan preset gaya.
- **Tampilan bahasa Indonesia dan Inggris**: mengikuti komputermu, atau pilih sendiri di Settings.
- **Editor halaman**: ketik langsung di kotak pada halaman, geser, ubah ukuran dan gaya, dan ratakan kotak, 16 balon dan bentuk yang bisa
  digambar, tebal / miring / warna / font / ukuran di dalam satu baris, Translate area, kuas dengan penghapusnya
  sendiri, restore / hapus, gambar dan layer, antrean Review, edit massal, undo per halaman.
- **Cadangan**: pengaturan, glosarium, gaya teks, dan font dalam satu file, ditambah proyek dan kunci API kalau mau.
- **Pembaca dan ekspor**: mode halaman atau webtoon, membuka PDF / CBZ / ZIP / EPUB dari file
  manager, ekspor ke CBZ, PDF, atau PSD berlayer (Pro), atau file proyek `.kz` yang menyimpan semua editan dan juga bisa
  dibuka di [Kazeko](https://github.com/kouzen-neo/kazeko) di Android.
- **Agen AI (Pro)**: server MCP dan CLI, supaya Claude Code, OpenCode, Codex atau Antigravity bisa
  memeriksa dan memperbaiki halaman untukmu.

---

## Tangkapan layar

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/translate-dark.webp"><img src="docs/assets/screenshots/translate.webp" width="900" alt="Translate"></picture></p>
<p align="center"><sub>Translate: masukkan halaman, pilih bahasa dan AI, lalu tekan Translate.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/progress-dark.webp"><img src="docs/assets/screenshots/progress.webp" width="900" alt="Tiap halaman menunjukkan sejauh mana prosesnya selama chapter diterjemahkan."></picture></p>
<p align="center"><sub>Tiap halaman menunjukkan sejauh mana prosesnya selama chapter diterjemahkan.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/editor-dark.webp"><img src="docs/assets/screenshots/editor.webp" width="900" alt="Editor"></picture></p>
<p align="center"><sub>Editor: tiap balon adalah kotak teks yang bisa diketik ulang, diubah gayanya atau digeser.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/projects-dark.webp"><img src="docs/assets/screenshots/projects.webp" width="900" alt="Projects"></picture></p>
<p align="center"><sub>Projects: tiap hasil terjemahan disimpan, bisa dibaca, diedit atau diekspor lagi.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/reader-dark.webp"><img src="docs/assets/screenshots/reader.webp" width="900" alt="Reader"></picture></p>
<p align="center"><sub>Reader: mode halaman atau webtoon, bisa berdampingan dengan versi aslinya.</sub></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/glossary-dark.webp"><img src="docs/assets/screenshots/glossary.webp" width="900" alt="Glossary"></picture></p>
<p align="center"><sub>Glossary: nama dan istilahmu, plus nama yang dipelajari Kazeru dari chapter-chapter kamu.</sub></p>

<p align="center"><sub>Halaman komik di tangkapan layar: Blue Archive © NEXON Games &amp; Yostar, hanya untuk menunjukkan aplikasinya. Kazeru tidak berafiliasi dengan mereka.</sub></p>

---

## Gratis dan Pro

Kazeru gratis dipakai. Paket dan beli kode Pro dengan QRIS atau PayPal di website: [kazeru.kouzen.my.id/id/supporter](https://kazeru.kouzen.my.id/id/supporter/).

---

## Masukan

Bug dan ide: [Issues](https://github.com/kouzen-neo/kazeru/issues), [Discord](https://discord.gg/ghD2aAU6nM) atau [Facebook](https://www.facebook.com/yannkiniku).

Perubahan tiap versi: [CHANGELOG.md](CHANGELOG.md).

---

## Dukungan

<a href="https://ko-fi.com/kouzenakashi"><img src="https://ko-fi.com/img/githubbutton_sm.svg" height="36" alt="Dukung di Ko-fi"></a>
<a href="https://github.com/kouzen-neo/kouzen-neo/blob/main/images/qris.png"><img src="https://raw.githubusercontent.com/kouzen-neo/kouzen-neo/main/images/qris-button.png" height="36" alt="Dukung dengan QRIS"></a>

Donasi tidak termasuk kode Pro; Pro dijual di [website](https://kazeru.kouzen.my.id/id/supporter/).

---

## Lisensi

Freeware proprietary. Hak cipta dilindungi.
