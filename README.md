# 🔥 Kubah Bara — Dungeon RPG

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Web-blue)

**Kubah Bara** adalah game 3D Action RPG Dungeon Crawler berbasis browser yang dikemas dalam satu file HTML. Ikuti perjalanan Fuyu, seorang petani yang terseret ke dunia Kubah Bara, jelajahi berbagai alam, kembangkan kemampuan karakter, dan kalahkan penjaga terakhir.

## ✨ Fitur Utama

- **301 lantai:** 60 alam dengan masing-masing lima lantai dan satu lantai final. Alam pertama tetap, sedangkan urutan 59 alam lainnya diacak setiap petualangan.
- **Empat kelas karakter:** Knight, Mage, Archer, dan Assassin, dengan senjata, skill, serta kemampuan khas masing-masing.
- **Pertarungan real-time:** serangan dasar, auto-targeting, dash, perisai, serangan khas, skill, dan ultimate.
- **Boss battle:** bos setiap lima lantai, checkpoint setelah kemenangan, serta pertarungan tiga bos pada lantai 100, 200, dan 300.
- **Progression:** XP, level, pilihan upgrade, floor mutator, dan sinergi seperti Dash + Burn.
- **Equipment:** inventory, enchantment, rarity, model 3D, penempaan, crafting, dan pelacakan resep.
- **Sistem elemen:** kekuatan, kelemahan, dan penyerapan elemen memengaruhi damage skill.
- **Rest Area:** interaksi NPC, pemulihan HP, pengelolaan equipment, dan teleportasi untuk farming.
- **Audio dan cerita:** cutscene, subtitle, musik khusus setiap alam, serta sulih suara bahasa Indonesia.
- **Save system:** penyimpanan lokal berdasarkan karakter dan tingkat kesulitan.
- **Responsive UI:** mendukung keyboard, mouse, dan kontrol sentuh.

## 🧙 Kelas Karakter

| Karakter | Senjata | Gaya bermain |
| --- | --- | --- |
| Knight | Pedang | Pertarungan jarak dekat dan pertahanan |
| Mage | Tongkat sihir | Serangan sihir dan area |
| Archer | Busur | Serangan jarak jauh |
| Assassin | Belati ganda | Mobilitas dan serangan kritis |

## ⚔️ Progression dan Boss

| Lantai | Tantangan |
| --- | --- |
| 1–300 | Eksplorasi 60 alam |
| Kelipatan 5 | Boss dan checkpoint |
| Kelipatan 10 | Pilihan skill baru atau peningkatan skill |
| 100, 200, 300 | Pertarungan trio bos |
| 301 | Singgasana Terakhir: 22 gelombang, total 66 lawan bos dan pendamping |

Ultimate dapat dibentuk dengan menggabungkan dua skill yang telah mencapai tingkat 5. Setiap karakter memiliki 15 kemungkinan pasangan skill. Ultimate kembali tersedia setelah 25 lantai.

Equipment Mythic memiliki peluang dasar 0,001% dari seluruh drop acak. Hadiah chest tertentu memiliki aturan tersendiri.

## 🏕️ Rest Area

Rest Area dapat diakses mulai lantai 10. Pertempuran utama berhenti sementara selama pemain beristirahat.

| NPC | Fungsi |
| --- | --- |
| Astra | Teleportasi dan akses lokasi farming |
| Bara | Penempaan equipment |
| Nila | Pembuatan item |
| Jati | Penggantian equipment |
| Tirta | Pemulihan HP sekali per lantai |

Farming melalui Astra memungkinkan pemain memperoleh bahan tanpa mengubah HP, XP, equipment, skill, atau checkpoint perjalanan utama.

## 🎚️ Tingkat Kesulitan

| Mode | Karakteristik | Konsekuensi kematian |
| --- | --- | --- |
| Easy | Musuh lebih lemah | Bangkit di lantai yang sama tanpa kehilangan progres |
| Medium | Tantangan meningkat seiring lantai | Kehilangan equipment dan kembali ke checkpoint; skill tetap ada |
| Hard | Musuh lebih kuat dan agresif | Seluruh progres slot Hard direset |

## 🎮 Kontrol

### Desktop

| Tombol | Fungsi |
| --- | --- |
| WASD / Arrow Keys | Bergerak |
| Space / Klik kiri | Serangan dasar |
| Shift | Dash / mengelak |
| F | Perisai |
| C / Klik kanan | Serangan khas |
| Q, E, R | Skill yang dipasang |
| U | Ultimate |
| G | Interaksi gerbang dungeon |
| I | Inventory dan menu kemampuan |
| T | Rest Area (mulai lantai 10) |
| E (di Rest Area) | Interaksi NPC |
| H | Buku Panduan |
| M | Aktifkan/nonaktifkan suara |
| Esc / P | Jeda permainan |
| 1–3 | Memilih upgrade ketika tersedia |

### Mobile

Gunakan kontrol gerak dan tombol aksi pada layar untuk menyerang, mengelak, menangkis, serta menggunakan skill. Gunakan orientasi landscape ketika diminta oleh game.

## 🚀 Cara Menjalankan

Tidak diperlukan instalasi npm, database, maupun backend.

### Langsung melalui browser

1. Unduh atau salin `index.html`.
2. Buka file tersebut menggunakan browser modern.
3. Pilih **Start**, karakter, dan tingkat kesulitan.
4. Gunakan **Continue** untuk melanjutkan progres tersimpan.

### Menggunakan local server (opsional)

Jalankan perintah berikut di direktori proyek apabila Python 3 sudah terinstal:

```bash
python -m http.server 8000
```

Buka `http://localhost:8000` pada browser.

### Deployment

Game dapat di-host sebagai situs statis, misalnya menggunakan GitHub Pages. Unggah `index.html` ke repository dan aktifkan Pages melalui pengaturan repository.

## 🛠️ Teknologi

| Teknologi | Penggunaan |
| --- | --- |
| HTML5 | Struktur game dan antarmuka |
| CSS3 | Styling dan layout responsif |
| JavaScript | Game loop, combat, AI, progression, dan interaksi |
| Three.js | Scene, kamera perspektif, dan hierarki mesh 3D |
| Canvas 2D | Software renderer dengan depth buffer, tanpa ketergantungan WebGL |
| LocalStorage | Penyimpanan progres dan preferensi musik |
| Supertonic 3 | Teknologi sintesis suara untuk sulih suara yang digunakan dalam game |

## 📁 Struktur Proyek

```text
kubah-bara/
├── index.html    # Game, logika, UI, library, dan aset tertanam
└── README.md     # Dokumentasi proyek
```

## 💾 Penyimpanan Progres

Progres disimpan di browser berdasarkan kombinasi karakter dan tingkat kesulitan. Gunakan **Simpan & Keluar** untuk kembali ke menu utama. Menghapus data situs atau berpindah browser dapat menyebabkan progres tidak tersedia. Penyimpanan lokal bukan cloud save.

---

**Kubah Bara — Kalahkan penjaga terakhir.**
