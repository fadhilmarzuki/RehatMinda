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

**Cara B: dalam kod.** Tambah satu objek dalam senarai `GAMES` di `index.html`, iaitu bahagian yang bertanda `► GAMES`.

## Kaunter pengguna (Firebase Firestore)
1. Cipta projek Firebase dan daftarkan Web app. Salin config ke `CONFIG.firebase` dalam `index.html`.
2. Aktifkan Firestore dan tetapkan Rules berikut:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /myrehatminda_stats/{doc} {
      allow read: if true;
      allow create, update: if request.resource.data.size() < 40;
    }
    match /myrehatminda_harian/{day} {
      allow read: if true;
      allow create, update: if day.matches('^\\d{4}-\\d{2}-\\d{2}$') && request.resource.data.size() < 20;
    }
  }
}
```
3. Tetapkan `CONFIG.launchDate` kepada tarikh app mula digunakan.

Firestore hanya menyimpan kiraan. Nama, jawapan dan keputusan saringan individu tidak disimpan.
