# Pasang ke Firebase Hosting (gratis, paket Spark)

Tampilan ada di `public/index.html`. Data masih dibaca dari Google Sheet (Apps Script), jadi tidak ada yang berubah di sisi data.

Di VPS (sekali saja, login dilakukan pemilik akun):

    npx -y firebase-tools@latest login --no-localhost

Pasang:

    git clone -b tampilan-terang https://github.com/oralinwd-lang/kas-casavera ~/kas-casavera
    cd ~/kas-casavera && npx -y firebase-tools@latest deploy --only hosting --project casavera-6393d

Alamat: https://casavera-6393d.web.app
Kembali ke versi sebelumnya: Firebase console > Hosting > riwayat rilis > Rollback.
