# PallVibe Android — original Kotlin project

**Preview 0.2.0 (belum full Auvalys).** Tidak menggunakan hasil modifikasi APK Auvalys.

## Yang sudah diimplementasikan

- Pencarian katalog musik Audius dan streaming audio dengan Media3; katalog bukan YouTube Music, API dapat berubah atau meminta API key.
- Library musik lokal: pilih file atau pindai file musik di HP (dengan izin).
- Koleksi favorit, artwork album online, mini player dan background music service.
- Pencarian dan lirik sinkron via LRCLIB jika lagu ditemukan.
- Chord chart manual tersinkron, transpose dan capo. **Belum ada analisis chord otomatis.**
- Kerangka Google OAuth Firebase, Room Firestore, interkom LiveKit. **Memerlukan konfigurasi proyek server/kredensial sendiri.** AI noise isolation manusia belum jadi.

## Source dan APK

Android Studio source disimpan dalam `source/PallVibe-Original-source.tar.xz` dan dapat diunduh pula sebagai ZIP dari percakapan. GitHub Actions otomatis membangun APK debug dari archive tersebut. Build sukses tidak otomatis membuktikan seluruh fitur sudah berjalan di perangkat.

Developer: PallX • Package: `com.pallx.pallvibe`
