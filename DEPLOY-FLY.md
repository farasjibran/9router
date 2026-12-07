# Deploy 9Router ke Fly.io

Konfigurasi `fly.toml` menjalankan satu Machine di `iad` dengan 256 MB RAM, HTTPS, auto-stop, dan volume untuk database. Ini bukan jaminan tagihan $0: Fly Free Plan memiliki batas penggunaan bulanan dan dapat otomatis pindah ke paket berbayar. Baca [Free Plan](https://fly.io/docs/about/free-plan/) dan periksa Billing, termasuk biaya remote build, volume, trafik keluar, dan aplikasi lain dalam organisasi. Volume dan penyimpanan Machine tetap dapat dikenakan biaya saat Machine berhenti.

## Persiapan

1. Instal [flyctl](https://fly.io/docs/flyctl/install/) lalu jalankan `fly auth login`.
2. Jalankan perintah berikut dari root repository. Pilih nama aplikasi yang unik; ganti `nama-unik-9router` dan, bila perlu, tambahkan `--org <nama-organisasi>` saat membuat aplikasi.

```bash
export FLY_APP=nama-unik-9router
fly apps create "$FLY_APP"
fly volumes create router_data --app "$FLY_APP" --region iad --size 1
fly ips allocate-v4 --app "$FLY_APP" --shared
fly ips allocate-v6 --app "$FLY_APP"
```

Volume 1 GB tetap ditagih meskipun aplikasi berhenti. Gunakan shared IPv4, bukan dedicated IPv4 yang berbayar. Jangan membuat volume atau Machine kedua jika targetnya menekan biaya; satu volume tidak memiliki redundansi otomatis. Simpan backup di luar Fly secara berkala.

## Secrets dan deploy

Jalankan perintah berikut di shell Bash. Masukkan password dashboard yang kuat saat diminta; jangan simpan password atau secret di repository. Perintah `secrets import` mengirim nilainya melalui stdin, bukan argumen command line.

```bash
read -r -s -p 'Password dashboard: ' INITIAL_PASSWORD; echo
if [ -z "$INITIAL_PASSWORD" ]; then
  echo 'Password tidak boleh kosong' >&2
else
  {
    printf 'INITIAL_PASSWORD=%s\n' "$INITIAL_PASSWORD"
    printf 'JWT_SECRET=%s\n' "$(openssl rand -hex 32)"
    printf 'API_KEY_SECRET=%s\n' "$(openssl rand -hex 32)"
    printf 'MACHINE_ID_SALT=%s\n' "$(openssl rand -hex 32)"
  } | fly secrets import --app "$FLY_APP" --stage
fi
unset INITIAL_PASSWORD
```

Jika perintah secrets gagal atau password kosong, ulangi sebelum deploy. Secret ini penting untuk keamanan dan sebaiknya tidak diubah sembarangan setelah digunakan.

```bash
fly deploy --app "$FLY_APP" --ha=false
fly status --app "$FLY_APP"
fly volumes list --app "$FLY_APP"
fly logs --app "$FLY_APP"
```

`--ha=false` mencegah pembuatan Machine cadangan pada deploy awal. Build jarak jauh membutuhkan resource tambahan sementara; pantau Billing. Kunjungi `https://<nama-aplikasi>.fly.dev/dashboard`. Setelah login, pastikan pengaturan **Require API Key** aktif dan buat API key sebelum memakai endpoint `/v1`. Default database baru mengaktifkannya, tetapi pengaturan database yang dipindahkan mungkin berbeda. Jangan pernah mengekspos token provider atau secret di log atau chat.

## Operasional

- Permintaan pertama setelah idle mungkin lambat karena Machine harus menyala lagi. Jika 256 MB tidak cukup, periksa log/OOM sebelum menaikkan RAM; RAM lebih besar menambah biaya.
- `fly status --app "$FLY_APP"` dan `fly logs --app "$FLY_APP"` membantu diagnosis. Jangan melakukan polling terus-menerus karena trafik dapat membangunkan Machine.
- Database berada di volume `/app/data`. Menghapus app atau volume dapat menghapus data dan kredensial; backup terlebih dahulu. Satu volume tidak melindungi dari kegagalan host.
- Monitor Billing Fly secara berkala dan baca [Cost Management](https://fly.io/docs/about/cost-management/). Auto-stop bukan batas biaya dan tidak menjamin $0.
