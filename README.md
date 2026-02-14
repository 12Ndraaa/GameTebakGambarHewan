# 🐾 Game Tebak Gambar Hewan

Game edukasi interaktif untuk anak-anak yang mengajarkan nama-nama hewan melalui gambar. Dibuat dengan Unity dan dirancang dengan tampilan colorful dan animasi yang menarik.

![Unity Version](https://img.shields.io/badge/Unity-6.1-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Mac%20%7C%20Linux-lightgrey)
![License](https://img.shields.io/badge/License-MIT-green)

## 📸 Screenshot

*(Tambahkan screenshot game di sini)*

## ✨ Fitur

- 🎨 **Tampilan Colorful** - UI yang menarik untuk anak-anak dengan warna cerah
- 🎭 **Animasi Interaktif** - Bounce effects, konfeti, dan efek bintang
- ⏱️ **Timer Challenge** - Mode dengan batas waktu (dapat dinonaktifkan)
- 🎯 **Multiple Choice** - 4 pilihan jawaban per soal
- ⭐ **Sistem Scoring** - Rating bintang berdasarkan performa
- 🔄 **Random Questions** - Urutan soal teracak setiap sesi
- 📱 **Responsive UI** - Menyesuaikan berbagai ukuran layar
- 🌈 **Emoji Support** - Dukungan penuh untuk emoji colorful (opsional)

## 🎮 Cara Bermain

1. Klik tombol **"MULAI MAIN"**
2. Lihat gambar hewan yang ditampilkan
3. Pilih nama hewan yang benar dari 4 pilihan
4. Jawab sebanyak mungkin dalam waktu yang tersedia
5. Lihat hasil akhir dan rating bintang kamu!

## 🛠️ Teknologi

- **Unity 6.1** (6000.1.12f1)
- **TextMeshPro** - Untuk rendering teks yang lebih baik
- **C# Scripting** - 100% code-based UI generation
- **Resources System** - Dynamic asset loading

## 📋 Persyaratan Sistem

### Untuk Development:
- Unity 6.1 atau lebih baru
- .NET Framework / .NET Core compatible
- TextMeshPro package (built-in dengan Unity)
- 2GB+ free disk space

### Untuk Bermain:
- Windows 10/11, macOS 10.13+, atau Linux (64-bit)
- 512MB RAM minimum
- DirectX 11 / OpenGL 4.1 / Metal support

## 🚀 Setup Proyek

### 1. Clone Repository

```bash
git clone https://github.com/[username]/game-tebak-hewan.git
cd game-tebak-hewan
```

### 2. Buka dengan Unity

1. Buka **Unity Hub**
2. Klik **"Add"** → Pilih folder proyek
3. Pilih Unity versi **6.1** atau lebih baru
4. Klik proyek untuk membuka

### 3. Import TextMeshPro Essentials

Jika muncul popup TextMeshPro:
- `Window > TextMeshPro > Import TMP Essential Resources`
- Klik **Import**

### 4. Setup Scene

Scene sudah dikonfigurasi secara otomatis! Cukup:
1. Buka `Assets/Scenes/SampleScene`
2. Pastikan ada **GameController** dengan script **GameManager1**
3. Pastikan ada **EventSystem** di Hierarchy
4. Tekan **▶ Play**

## 📁 Struktur Proyek

```
GameTebakGambar/
├── Assets/
│   ├── Fonts/                      # Font files
│   │   └── NotoColorEmoji.ttf     # Font emoji (optional)
│   ├── Resources/
│   │   ├── Animals/               # 🎨 GAMBAR HEWAN DI SINI
│   │   │   ├── Image1.png        # Landak
│   │   │   ├── Image2.png        # Bebek
│   │   │   └── ...               # (19 gambar total)
│   │   └── Fonts/                # Font assets untuk TMP
│   │       └── EmojiFont SDF.asset  # (optional)
│   ├── Scenes/
│   │   └── SampleScene.unity     # Main scene
│   ├── GameManager1.cs           # 🎯 MAIN SCRIPT
│   └── ...
├── Packages/
├── ProjectSettings/
└── README.md
```

## 🎨 Menambah/Mengganti Gambar Hewan

### Langkah 1: Siapkan Gambar
- Format: PNG atau JPG
- Resolusi: Minimal 512x512px (recommended 1024x1024px)
- Background: Transparan (PNG) atau putih

### Langkah 2: Import ke Unity
1. Taruh gambar di `Assets/Resources/Animals/`
2. Nama file harus sesuai mapping di script (lihat di bawah)

### Langkah 3: Update Mapping Nama

Buka `GameManager1.cs`, cari bagian `NAMA_HEWAN`:

```csharp
private static readonly Dictionary<string, string> NAMA_HEWAN
    = new Dictionary<string, string>
{
    { "Image1",  "Landak"       },  // Ganti nama sesuai hewan
    { "Image2",  "Bebek"        },
    { "Image3",  "Bunglon"      },
    // ... dst
    { "Image20", "Nama Baru"    },  // Tambah hewan baru
};
```

**Catatan:** Nama file (tanpa extension) harus match dengan key di dictionary!

## 🎨 Daftar Hewan Saat Ini

| File | Nama Hewan | File | Nama Hewan |
|------|------------|------|------------|
| Image1.png | Landak | Image11.png | Ikan |
| Image2.png | Bebek | Image12.png | Siput |
| Image3.png | Bunglon | Image13.png | Berang-berang |
| Image4.png | Kuda Laut | Image14.png | Harimau |
| Image5.png | Kucing Hutan | Image15.png | Ular |
| Image6.png | Laba-laba | Image16.png | Tupai |
| Image7.png | Singa | Image17.png | Elang |
| Image8.png | Rubah | Image18.png | Katak |
| Image9.png | Kelelawar | Image19.png | Kura-kura |
| Image10.png | Panda Merah | | |

## ⚙️ Konfigurasi Game

Di Unity Inspector (pilih GameController):

### Pengaturan Soal
- **Total Soal**: Jumlah pertanyaan per game (default: 10)
- **Acak Urutan**: Randomize soal setiap sesi (default: true)

### Timer
- **Waktu Per Soal**: Detik per soal (0 = unlimited)
  - 15s = Easy
  - 10s = Medium  
  - 5s = Hard
  - 0 = No timer

### Font Emoji (Optional)
- **Emoji Font**: Drag `EmojiFont SDF` untuk emoji support

## 🎨 Setup Emoji (Opsional)

Untuk menampilkan emoji dengan benar:

### 1. Download Font Emoji
- [Noto Color Emoji](https://fonts.google.com/noto/specimen/Noto+Color+Emoji) (Recommended)
- Atau download langsung: [NotoColorEmoji.ttf](https://github.com/googlefonts/noto-emoji/raw/main/fonts/NotoColorEmoji.ttf)

### 2. Import Font
1. Taruh file `.ttf` di `Assets/Fonts/`
2. Klik font di Unity → Inspector
3. Set **Font Size: 90**, **Character Set: Unicode**
4. Klik **Apply**

### 3. Generate Font Asset
1. `Window > TextMeshPro > Font Asset Creator`
2. Setting:
   - **Source Font**: NotoColorEmoji
   - **Atlas Resolution**: 2048 x 2048
   - **Character Set**: Unicode Range (Hex)
   - **Character Sequence**: 
   ```
   1F600-1F64F,2B50,231A-231B,23F0-23F3,2600-2601,2614,26A1,2728,1F389-1F38A,1F3AE,1F3E0,1F4AA,1F44F,1F60A,1F62D,1F914,1F525,1F3C6,1F4A1,1F308,1F31F,1F94C,1F451
   ```
3. Klik **Generate Font Atlas** (tunggu 1-2 menit)
4. **Save** ke `Assets/Resources/Fonts/EmojiFont SDF`

### 4. Assign ke GameManager
1. Pilih **GameController** di Hierarchy
2. Drag `EmojiFont SDF` ke field **Emoji Font** di Inspector
3. Play! Emoji akan muncul dengan benar 🎉

## 🎯 Customisasi

### Ubah Warna Tema

Edit di Inspector atau langsung di kode (`GameManager1.cs`):

```csharp
[Header("=== Warna Tema ===")]
public Color warnaUtama = new Color(0.20f, 0.47f, 0.95f);  // Biru
public Color warnaBenar = new Color(0.15f, 0.78f, 0.45f);  // Hijau
public Color warnaSalah = new Color(0.93f, 0.25f, 0.25f);  // Merah
```

### Ubah Jumlah Pilihan Jawaban

Saat ini: 4 pilihan per soal (tetap)  
*Untuk mengubah ini, diperlukan modifikasi di kode BuildGame() dan layout grid*

### Tambah Sound Effects

Tambahkan AudioSource dan AudioClip di script:

```csharp
public AudioClip soundBenar;
public AudioClip soundSalah;

void Jawab(int idx) {
    // ...
    if (betul) {
        AudioSource.PlayClipAtPoint(soundBenar, Camera.main.transform.position);
    }
}
```

## 🐛 Troubleshooting

### Emoji Muncul Sebagai Kotak
- ✅ Pastikan font emoji sudah di-generate dengan benar
- ✅ Cek lokasi file: `Assets/Resources/Fonts/EmojiFont SDF.asset`
- ✅ Pastikan nama file PERSIS `EmojiFont SDF` (case-sensitive)
- ✅ Drag font ke field di Inspector GameController

### Gambar Hewan Tidak Muncul
- ✅ Cek gambar ada di `Assets/Resources/Animals/`
- ✅ Pastikan nama file match dengan mapping di script
- ✅ Cek Console untuk error log

### Error TextMeshPro
- ✅ Import TMP Essential Resources: `Window > TextMeshPro > Import TMP Essential Resources`

### UI Berantakan / Tidak Terlihat
- ✅ Pastikan ada Canvas, EventSystem di scene
- ✅ Cek Canvas Scaler reference resolution: 1080x1920
- ✅ Hapus duplicate EventSystem jika ada

### Script Error saat Compile
- ✅ Pastikan Unity version 2021.3 atau lebih baru
- ✅ Cek namespace `using TMPro;` ada di script
- ✅ Clear cache: `Edit > Preferences > External Tools > Regenerate project files`

## 📝 TODO / Ideas untuk Pengembangan

- [ ] Tambah kategori hewan (darat, laut, udara)
- [ ] Mode multiplayer lokal
- [ ] Leaderboard dengan PlayerPrefs
- [ ] Sound effects (benar/salah/klik)
- [ ] Background music
- [ ] Animasi transisi antar soal
- [ ] Hints system (tampilkan huruf pertama)
- [ ] Achievement badges
- [ ] Export score as image untuk share
- [ ] Localization (multi-bahasa)
- [ ] Level difficulty (Easy/Medium/Hard)
- [ ] Save progress system

## 🤝 Kontribusi

Contributions are welcome! Untuk kontribusi:

1. Fork repository ini
2. Buat branch baru (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

### Coding Guidelines
- Gunakan bahasa Indonesia untuk variable/function names (konsistensi)
- Comment untuk logika yang kompleks
- Test sebelum commit
- Update README.md jika menambah fitur baru

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

## 👥 Authors

- **[Nama Kamu]** - *Initial work* - [GitHub Profile](https://github.com/username)

## 🙏 Acknowledgments

- Font: [Noto Color Emoji](https://fonts.google.com/noto/specimen/Noto+Color+Emoji) by Google
- Unity Technologies untuk game engine
- TextMeshPro untuk text rendering

## 📞 Contact

Ada pertanyaan? Hubungi:
- Email: your.email@example.com
- GitHub Issues: [Create an issue](https://github.com/username/game-tebak-hewan/issues)

---

⭐ Jika proyek ini membantu, jangan lupa kasih star ya! ⭐
