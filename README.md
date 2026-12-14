# MyRehatMinda

X-Break dan kesejahteraan minda untuk warga JKN Kedah. Kandungan: gim minda, Saringan Minda Staf (boleh tanpa nama), borang rujukan kendiri UPsK (BKI/1/11) dan kaunter pengguna.

## Tambah game baharu
**Cara A: tanpa sentuh kod.** Buat fail `games.json` di repo ini:
```json
[
  { "id": "corak", "title": "Rebut Corak", "emoji": "🎯", "tag": "Sentuh", "color": "rose",
    "desc": "Cari corak secepat mungkin.", "type": "link",
    "url": "https://ncdjknkedah.github.io/rebut-corak/", "open": "frame" }
]
```
- `open: "frame"` membuka game di dalam app. `open: "tab"` membuka game di tab baharu.
- Jika `id` sama dengan kad "Akan Datang", kad itu tidak diganti. Buang dulu kad tersebut daripada `GAMES` dalam `index.html`.

**Syarat reka bentuk game baharu.** Syarat ini mengekalkan game sebagai rehat, bukan gangguan:
- Mesti ada penamat semula jadi, contohnya nyawa, pusingan atau masa tamat.
- Tiada leaderboard, streak harian, ganjaran kerana bermain lama, atau kemajuan yang terkumpul tanpa had (game *incremental* atau *idle*).
- Satu pusingan sepatutnya selesai dalam 1–3 minit.

**Had X-Break.** Tetapan berada dalam `XBREAK` di `index.html`:
- Setiap sesi 5 minit. Sesi boleh dilanjutkan 3 minit, sekali sahaja.
- Had 3 sesi sehari.
- Game yang ditanda `free: true`, seperti Tenang 1 Minit, tidak tertakluk kepada had ini.

**Video senaman.** Tambah satu baris dalam `VIDEOS` di `index.html`, iaitu kod YouTube dan kategori `xbreak` atau `chairobik`.

**Cara B: dalam kod.** Tambah satu objek dalam senarai `GAMES` di `index.html`, iaitu bahagian yang bertanda `► GAMES`.

## Kaunter pengguna (Firebase Firestore)
1. Cipta projek Firebase dan daftarkan Web app. Salin config ke `CONFIG.firebase` dalam `index.html`.
2. Aktifkan Firestore dan tetapkan Rules berikut:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    function isAdmin() {
      return request.auth != null && request.auth.token.email in ['ncdjkn.kdh@gmail.com'];
    }
    match /myrehatminda_stats/{doc} {
      allow read: if true;
      allow create, update: if request.resource.data.size() < 100;
    }
    match /myrehatminda_harian/{day} {
      allow read: if true;
      allow create, update: if day.matches('^\\d{4}-\\d{2}-\\d{2}$') && request.resource.data.size() < 30;
    }
    match /myrehatminda_penilaian/{id} {
      allow create, update: if request.resource.data.size() < 30;
      allow read, delete: if isAdmin();
    }
    match /myrehatminda_komen/{id} {
      allow create: if request.resource.data.teks is string && request.resource.data.teks.size() < 3000;
      allow read, delete: if isAdmin();
    }
  }
}
```
3. Tetapkan `CONFIG.launchDate` kepada tarikh app mula digunakan.

Firestore hanya menyimpan kiraan. Nama, jawapan dan keputusan saringan individu tidak disimpan.

## Penilaian app (Mod Penilai)
- Pautan untuk penilai: `https://fadhilmarzuki.github.io/RehatMinda/?penilai=1`
- Penilai mengisi nama dan jawatan, kemudian lengkapkan lima bahagian:
  - A: Tugasan penggunaan
  - B: Kesahan kandungan (CVA)
  - C: Kesahan muka (FVA)
  - D: SKAMA
  - E: Ulasan keseluruhan
- Butang **Komen** terapung tersedia di setiap skrin, dan lokasi skrin direkod secara automatik.
- Dalam Mod Penilai, kuota X-Break tidak dikenakan dan statistik penggunaan tidak dikira.
- Keputusan boleh dilihat di `#/penilaian`. Halaman ini memerlukan log masuk Google menggunakan emel yang disenaraikan dalam `CONFIG.adminEmails` **dan** dalam fungsi `isAdmin()` dalam Rules di atas. Halaman ini memaparkan I-CVI dan S-CVI, I-FVI dan S-FVI, skor SKAMA, serta butang eksport CSV.
- **Persediaan sekali sahaja dalam Firebase Console:**
  - Buka Authentication → Sign-in method dan aktifkan **Google**.
  - Buka Authentication → Settings → Authorized domains dan tambah `fadhilmarzuki.github.io`.
