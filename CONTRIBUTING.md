# 🤝 Panduan Kontribusi

Terima kasih sudah tertarik untuk berkontribusi di proyek Game Tebak Hewan! 🎉

## 📋 Cara Kontribusi

### 1. Fork Repository
Klik tombol **Fork** di kanan atas halaman GitHub

### 2. Clone Fork Kamu
```bash
git clone https://github.com/[username-kamu]/game-tebak-hewan.git
cd game-tebak-hewan
```

### 3. Buat Branch Baru
```bash
git checkout -b feature/nama-fitur-kamu
```

Naming convention untuk branch:
- `feature/` - untuk fitur baru
- `fix/` - untuk bug fixes
- `docs/` - untuk update dokumentasi
- `refactor/` - untuk refactoring code

Contoh:
- `feature/add-sound-effects`
- `fix/emoji-not-showing`
- `docs/update-readme`

### 4. Lakukan Perubahan
- Edit code sesuai kebutuhan
- Test di Unity untuk memastikan tidak ada error
- Ikuti coding guidelines di bawah

### 5. Commit Perubahan
```bash
git add .
git commit -m "Add: deskripsi singkat perubahan"
```

Format commit message:
- `Add:` - menambah fitur baru
- `Fix:` - memperbaiki bug
- `Update:` - update existing feature
- `Remove:` - menghapus code/fitur
- `Refactor:` - refactor code tanpa mengubah fungsionalitas

Contoh:
```bash
git commit -m "Add: sound effects untuk jawaban benar/salah"
git commit -m "Fix: emoji tidak muncul di Android build"
git commit -m "Update: README dengan instruksi build"
```

### 6. Push ke GitHub
```bash
git push origin feature/nama-fitur-kamu
```

### 7. Buat Pull Request
1. Buka repository fork kamu di GitHub
2. Klik **"Pull Request"**
3. Pilih branch kamu
4. Tulis deskripsi lengkap tentang perubahan
5. Submit!

## 📝 Coding Guidelines

### General
- Gunakan **bahasa Indonesia** untuk nama variable, function, dan comment (konsistensi dengan code existing)
- Gunakan **camelCase** untuk variable dan function: `namaHewan`, `muatSoal()`
- Gunakan **PascalCase** untuk class: `GameManager1`, `HewanData`
- Indentasi: **4 spasi** (bukan tab)

### Naming Conventions
```csharp
// ✅ GOOD
private int totalSoal = 10;
void MuatSoal() { }
public class GameManager1 { }

// ❌ BAD
private int TotalSoal = 10;  // Should be camelCase
void muatsooal() { }         // Typo + no camelCase
public class gamemanager { } // Should be PascalCase
```

### Comments
```csharp
// ✅ GOOD - Jelaskan "mengapa", bukan "apa"
// Gunakan List karena perlu dynamic resize saat runtime
private List<HewanData> daftarHewan = new List<HewanData>();

// ❌ BAD - Terlalu obvious
// Ini adalah list hewan
private List<HewanData> daftarHewan = new List<HewanData>();
```

### Code Organization
```csharp
public class GameManager1 : MonoBehaviour
{
    // 1. Public variables (Inspector)
    [Header("=== Settings ===")]
    public int totalSoal = 10;
    
    // 2. Private variables
    private int skor = 0;
    
    // 3. Unity lifecycle methods
    void Start() { }
    void Update() { }
    
    // 4. Public methods
    public void MulaiGame() { }
    
    // 5. Private methods
    private void MuatSoal() { }
    
    // 6. Helper methods
    private Vector2 V(float x, float y) => new Vector2(x, y);
}
```

## 🧪 Testing

Sebelum submit PR, pastikan:
- [ ] Code compile tanpa error
- [ ] Game bisa dijalankan di Unity Editor
- [ ] Tidak ada warning di Console (kecuali TextMeshPro warnings)
- [ ] Fitur baru sudah di-test secara manual
- [ ] Tidak ada regression (fitur lama masih jalan)

### Test Checklist
- [ ] Menu utama tampil dengan benar
- [ ] Bisa start game
- [ ] Gambar hewan muncul
- [ ] Pilihan jawaban benar
- [ ] Feedback benar/salah berfungsi
- [ ] Timer berjalan (jika enabled)
- [ ] Halaman hasil muncul
- [ ] Bisa main lagi
- [ ] Emoji muncul (jika emoji font di-set)

## 🎨 Menambah Fitur Baru

### Contoh: Menambah Sound Effects

1. **Buat branch baru**
```bash
git checkout -b feature/add-sound-effects
```

2. **Tambah AudioClip variables**
```csharp
[Header("=== Sound Effects ===")]
public AudioClip soundBenar;
public AudioClip soundSalah;
public AudioClip soundClick;
```

3. **Implement playback**
```csharp
void Jawab(int idx) {
    // ... existing code ...
    if (betul) {
        if (soundBenar != null) 
            AudioSource.PlayClipAtPoint(soundBenar, Camera.main.transform.position);
    }
}
```

4. **Update README.md**
Tambahkan section baru di README:
```markdown
## 🔊 Sound Effects (Optional)

1. Import audio files (.wav, .mp3) ke `Assets/Audio/`
2. Pilih GameController di Inspector
3. Drag audio files ke fields:
   - Sound Benar
   - Sound Salah
   - Sound Click
```

5. **Commit & Push**
```bash
git add .
git commit -m "Add: sound effects support untuk feedback"
git push origin feature/add-sound-effects
```

6. **Buat PR dengan deskripsi:**
```
## Perubahan
- Menambahkan support untuk sound effects
- Tambah 3 AudioClip fields di Inspector
- Implement playback saat jawab benar/salah

## Testing
- ✅ Test dengan file audio .wav
- ✅ Test tanpa audio (null check)
- ✅ Tidak ada error di Console
```

## 🐛 Melaporkan Bug

Buat **Issue** di GitHub dengan format:

**Judul:** [BUG] Deskripsi singkat

**Template:**
```markdown
## Deskripsi Bug
Jelaskan apa yang terjadi

## Langkah Reproduksi
1. Buka game
2. Klik tombol X
3. Error muncul

## Expected Behavior
Yang seharusnya terjadi

## Screenshots
(Jika ada)

## Environment
- Unity Version: 6.1
- OS: Windows 11
- Build: Editor / Standalone
```

## 💡 Request Fitur

Buat **Issue** di GitHub dengan label `enhancement`:

**Template:**
```markdown
## Fitur yang Diinginkan
Jelaskan fitur yang kamu mau

## Use Case
Kapan dan mengapa fitur ini berguna?

## Contoh Implementasi
(Opsional) Gimana menurut kamu cara implementasinya?
```

## 📚 Resources untuk Kontributor

### Unity Documentation
- [Unity Manual](https://docs.unity3d.com/Manual/index.html)
- [Unity Scripting API](https://docs.unity3d.com/ScriptReference/)
- [TextMeshPro](https://docs.unity3d.com/Manual/com.unity.textmeshpro.html)

### Git & GitHub
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Writing Good Commit Messages](https://chris.beams.io/posts/git-commit/)

## ❓ Pertanyaan?

Jika ada pertanyaan tentang kontribusi:
1. Cek [README.md](README.md) dulu
2. Lihat existing [Issues](https://github.com/username/game-tebak-hewan/issues)
3. Buat Issue baru dengan label `question`
4. Atau hubungi maintainer via email

---

Terima kasih sudah berkontribusi! 🙏
Setiap kontribusi, sekecil apapun, sangat berarti untuk proyek ini. 🎉
