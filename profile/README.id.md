<p align="center">
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.md">English</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh.md">中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ko.md">한국어</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.zh-HK.md">繁體中文</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.es.md">Español</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.fr.md">Français</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.de.md">Deutsch</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.pt.md">Português</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ru.md">Русский</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ar.md">العربية</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.hi.md">हिन्दी</a> ·
  <b>Bahasa Indonesia</b> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.it.md">Italiano</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.tr.md">Türkçe</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.pl.md">Polski</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.nl.md">Nederlands</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.th.md">ไทย</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.vi.md">Tiếng Việt</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.sv.md">Svenska</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.nb.md">Norsk</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.da.md">Dansk</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.fi.md">Suomi</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.he.md">עברית</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.cs.md">Čeština</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.el.md">Ελληνικά</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.hu.md">Magyar</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.ro.md">Română</a> ·
  <a href="https://github.com/pandanpc-inc/.github/blob/main/profile/README.uk.md">Українська</a>
</p>

<p align="center">
  <img src="https://pandanpc.com/logo.png" width="112" alt="PandaNpc" />
</p>

<h1 align="center">PandaNpc</h1>

<p align="center">
  <b>Agen coding Anda, mesin Anda, jaringan pribadi Anda — dapat diakses dari mana saja.</b><br />
  Claude Code · Codex CLI · DeepSeek harness · Pi — dikendalikan dari ponsel, browser, atau desktop Anda.
</p>

<p align="center">
  <a href="https://pandanpc.com"><b>pandanpc.com</b></a> ·
  <a href="https://pandanpc.com/download">Unduh</a> ·
  <a href="https://pandanpc.com/docs">Dokumentasi</a> ·
  <a href="https://pandanpc.com/leaderboard">Papan Peringkat</a>
</p>

---

Agen coding Anda terus berjalan di mesin Anda sendiri — file Anda, git checkout Anda, lingkungan Anda. PandaNpc menjalankan bridge kecil di sampingnya dan memberi Anda koneksi langsung dari mana saja, sehingga Anda dapat mengirim prompt, menyetujui panggilan alat, atau membaca diff tanpa harus berada di meja tersebut.

Di sekitarnya terdapat fitur aplikasi lainnya: jaringan perangkat pribadi, chat multi-model, catatan, terminal, penjadwalan agen, email yang dapat dibaca agen Anda, dan papan peringkat model langsung.

## Kendalikan dari jarak jauh agen yang sudah Anda jalankan

| Mesin | Yang Anda dapatkan |
| :-- | :-- |
| **Claude Code** | Kendalikan sesi langsung dari ponsel Anda: kirim prompt, jawab permintaan izin, amati subagen, baca diff. Terminal Anda tetap pada percakapan yang sama, sehingga Anda dapat menyerahkan di tengah tugas ke arah mana pun. |
| **Codex CLI** | Sesi jarak jauh, persetujuan, dan riwayat yang sama untuk OpenAI Codex CLI yang berjalan di mesin Anda sendiri. |
| **DeepSeek harness (CLI)** | Terhubung dengan cara yang sama, tanpa pengaturan terpisah di sisi ponsel. |
| **Pi agent** | Juga didukung, melalui koneksi yang sama. |

### Berfungsi saat kontrol jarak jauh resmi tidak berfungsi

Kontrol Jarak Jauh milik Anthropic mengharuskan sesi Anda berbicara langsung ke `api.anthropic.com` pada paket Pro, Max, Tim, atau Enterprise. Dokumentasinya mencantumkan hal-hal yang menonaktifkannya: autentikasi kunci API, Amazon Bedrock, Agent Platform Google Cloud, Microsoft Foundry, dan `ANTHROPIC_BASE_URL` kustom apa pun yang mengarah ke gateway atau proxy LLM — bahkan jika Anda masuk dengan claude.ai.

PandaNpc berbicara ke CLI di mesin Anda, bukan ke penyedia model. Apa pun endpoint, gateway, atau model yang Anda konfigurasikan, koneksinya tetap berfungsi sama — **dan kode Anda tidak pernah meninggalkan mesin Anda.**

## Perangkat Anda dalam satu jaringan pribadi

Setiap mesin tempat Anda masuk — desktop, server, dan **ponsel** Anda — bergabung ke dalam satu mesh terenkripsi. Perangkat saling menemukan dan berkomunikasi **secara langsung**, **tanpa IP publik dan tanpa penerusan port**. Agen yang disebarkan di mesin yang berbeda saling menemukan satu sama lain melalui jaringan yang sama.

- Instalasi satu baris di macOS / Linux / Windows: aplikasi ini menginstal klien, masuk, dan menggabungkan perangkat ke mesh Anda — tidak ada lagi yang perlu dikonfigurasi.
- Daftar perangkat dengan status online, ganti nama, dan cabut akses.
- Kunci autentikasi (sekali pakai atau dapat digunakan ulang, dengan masa berlaku) untuk bergabung dengan server headless tanpa browser.
- Perangkat baru harus disetujui oleh Anda sebelum dapat bergabung.

## Lainnya di aplikasi

| | |
| :-- | :-- |
| **Bagikan sesi langsung** | Berikan koneksi yang sedang berjalan kepada rekan satu tim atau anggota keluarga — mereka mengendalikan agen Anda tanpa kata sandi Anda. Dapat dicabut, dengan masa berlaku yang Anda pilih. |
| **Terminal & SSH** | Akses server jarak jauh tanpa meninggalkan aplikasi: manajemen kunci SSH, transfer SFTP, cuplikan perintah, perekaman sesi. |
| **Chat AI multi-model** | ChatGPT, Claude, Gemini, DeepSeek, Grok, dan lainnya dalam satu antarmuka, dengan balasan streaming dan gambar seret-dan-lepas. Tidak diperlukan kunci API — atau gunakan penyedia dan endpoint Anda sendiri. |
| **Catatan & basis pengetahuan** | Editor WYSIWYG dengan blok kode, gambar, pencarian teks lengkap, dan tag. Simpan apa pun dari percakapan ke basis pengetahuan Anda sendiri dalam satu klik. |
| **Penjadwalan agen** | Berikan agen sebuah prompt dan jadwal — cron, atau bahasa sederhana seperti "hari kerja pukul 18.00" — dan ia akan berjalan di mesin yang Anda pilih, saat Anda sedang pergi. |
| **Email yang dapat dibaca agen Anda** | Hubungkan kotak surat melalui IMAP, termasuk riwayat, sehingga agen Anda dapat mencarinya dan menjawab pertanyaan tentangnya. |
| **Papan peringkat model** | Enam belas papan — chat, coding, gambar, video, TTS, ASR, agen, dan lainnya — dari arena.ai, OpenRouter, dan Artificial Analysis. |
| **Tangkapan layar & OCR** | Tangkap, beri anotasi, sematkan ke layar, ekstrak teks dan terjemahkan, dengan tanda air. |
| **Server MCP** | Kendalikan PandaNpc dari klien apa pun yang mendukung MCP. |

## Di mana ia berjalan

**Windows · macOS · Linux · iOS · browser apa pun** — dengan 29 bahasa antarmuka dan desain Liquid Glass ala Apple dalam mode terang dan gelap.

<p align="center">
  <sub><a href="https://pandanpc.com">pandanpc.com</a></sub>
</p>
