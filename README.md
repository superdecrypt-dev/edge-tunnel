# edgetunnel 2.1

![Tampilan panel admin](./img.png)

[![Stars](https://img.shields.io/github/stars/cmliu/edgetunnel?style=flat-square&logo=github)](https://github.com/cmliu/edgetunnel/stargazers)
[![Forks](https://img.shields.io/github/forks/cmliu/edgetunnel?style=flat-square&logo=github)](https://github.com/cmliu/edgetunnel/network/members)
[![License](https://img.shields.io/github/license/cmliu/edgetunnel?style=flat-square)](https://github.com/cmliu/edgetunnel/blob/main/LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-Group-blue?style=flat-square&logo=telegram)](https://t.me/CMLiussss)
[![YouTube](https://img.shields.io/badge/YouTube-Channel-red?style=flat-square&logo=youtube)](https://www.youtube.com/watch?v=LeT4jQUh8ok)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/cmliu/edgetunnel)

---

## Gambaran Umum

**edgetunnel** adalah solusi tunnel/proxy berbasis Cloudflare Workers dan Cloudflare Pages. Proyek ini memproses lalu lintas jaringan di edge Cloudflare, menyediakan panel admin visual, serta mendukung konfigurasi node dan subscription secara fleksibel.

Demo panel admin: [https://EDT-Pages.github.io/admin](https://EDT-Pages.github.io/admin)

### Fitur Utama

- **Dukungan protokol**: VLESS, Trojan, Shadowsocks, serta transport WebSocket, gRPC, dan XHTTP.
- **Panel admin**: konfigurasi realtime, pengaturan subscription, log akses, dan statistik pemakaian.
- **Deployment fleksibel**: mendukung Cloudflare Workers dan Cloudflare Pages, baik lewat GitHub maupun upload file.
- **Generator subscription**: menghasilkan subscription untuk Clash, Sing-box, Surge, Loon, QuanX, dan format campuran.
- **Optimasi koneksi**: mendukung ProxyIP, SOCKS5, HTTP, HTTPS, TURN, SSTP, chained proxy, dan preferred IP/API.
- **Dukungan lintas perangkat**: Windows, Android, iOS, macOS, serta beberapa firmware router.

---

## Quick Deploy

> [!TIP]
> Panduan gambar dari upstream: [edgetunnel deployment guide](https://cmliussss.com/p/edt2/)

> [!WARNING]
> Jika muncul **Error 1101**, lihat penjelasan upstream: [video YouTube](https://www.youtube.com/watch?v=r4uVTEJptdE)

### Deploy Lewat Cloudflare Workers

<details>
<summary><code><strong>Panduan deploy Workers</strong></code></summary>

1. Buat Worker baru:
   - Buka dashboard Cloudflare Workers.
   - Buat Worker baru.
   - Salin isi file [_worker.js](./_worker.js) ke editor Worker.
   - Buka menu `Settings` > `Variables` > `Add variable`.
   - Tambahkan variable bernama `ADMIN` dengan nilai password admin Anda.
   - Simpan konfigurasi.

2. Bind KV namespace:
   - Buka tab `Bindings`.
   - Pilih `Add binding` > `KV namespace`.
   - Pilih KV yang sudah ada atau buat KV namespace baru.
   - Gunakan nama binding `KV`.
   - Simpan binding.

3. Pasang custom domain:
   - Buka tab `Triggers` pada Worker.
   - Klik `Add Custom Domain`.
   - Masukkan subdomain yang DNS-nya dikelola Cloudflare, misalnya `vless.example.com`.
   - Tunggu sertifikat aktif.

4. Masuk panel admin:
   - Buka `https://vless.example.com/admin`.
   - Masukkan password yang disimpan pada variable `ADMIN`.

</details>

### Deploy Lewat Cloudflare Pages Upload

Metode ini cocok jika Anda ingin deploy cepat tanpa menghubungkan repository GitHub.

<details>
<summary><code><strong>Panduan deploy Pages upload</strong></code></summary>

1. Deploy Cloudflare Pages:
   - Download file ZIP dari repository upstream: [main.zip](https://github.com/cmliu/edgetunnel/archive/refs/heads/main.zip).
   - Buka dashboard Cloudflare Pages.
   - Pilih `Upload assets`.
   - Beri nama project, lalu upload file ZIP tersebut.
   - Klik `Deploy site`.
   - Setelah deploy selesai, buka `Settings` > `Environment variables`.
   - Pada environment production, tambahkan variable `ADMIN` berisi password admin Anda.
   - Simpan variable.
   - Buka tab `Deployments`, lalu buat deployment baru agar variable production terbaca.

2. Bind KV namespace:
   - Buka `Settings` > `Bindings`.
   - Klik `Add` > `KV namespace`.
   - Pilih KV yang sudah ada atau buat KV baru.
   - Gunakan nama binding `KV`.
   - Simpan, lalu retry deployment jika diperlukan.

3. Pasang custom domain:
   - Buka tab `Custom domains` pada Pages.
   - Klik `Set up a custom domain`.
   - Masukkan subdomain, bukan root domain. Contoh: jika domain Anda `example.com`, gunakan `edge.example.com`.
   - Ikuti instruksi Cloudflare untuk menambahkan CNAME ke DNS.
   - Tunggu status domain aktif.

4. Masuk panel admin:
   - Buka `https://edge.example.com/admin`.
   - Masukkan password admin.

</details>

### Deploy Lewat Cloudflare Pages + GitHub

<details>
<summary><code><strong>Panduan deploy Pages + GitHub</strong></code></summary>

1. Hubungkan repository:
   - Fork repository ini ke akun GitHub Anda.
   - Buka dashboard Cloudflare Pages.
   - Pilih `Connect to Git`.
   - Pilih repository `edgetunnel`.
   - Klik `Begin setup`.
   - Pada bagian environment variables, tambahkan variable `ADMIN` berisi password admin.
   - Klik `Save and Deploy`.

2. Bind KV namespace:
   - Buka `Settings` > `Bindings`.
   - Klik `Add` > `KV namespace`.
   - Gunakan nama binding `KV`.
   - Simpan, lalu ulangi deployment bila Cloudflare meminta retry.

3. Pasang custom domain:
   - Buka tab `Custom domains`.
   - Klik `Set up a custom domain`.
   - Masukkan subdomain seperti `edge.example.com`.
   - Ikuti instruksi DNS dari Cloudflare sampai domain aktif.

4. Masuk panel admin:
   - Buka `https://edge.example.com/admin`.
   - Login memakai password `ADMIN`.

</details>

---

## Environment Variables

| Variable | Wajib | Contoh | Keterangan |
| :--- | :---: | :--- | :--- |
| **ADMIN** | Ya | `123456` | Password untuk login panel admin. |
| **KEY** | Tidak | `CMLiussss` | Secret path untuk quick subscription. Jika diisi, akses `/<KEY>` akan diarahkan ke subscription. |
| **UUID** | Tidak | `90cd4a77-141a-43c9-991b-08263cfe9c10` | Memaksa UUID tetap. Hanya mendukung format **UUIDv4**. |
| **PROXYIP** | Tidak | `proxyip.cmliussss.net:443` | ProxyIP global/custom reverse proxy IP. |
| **URL** | Tidak | `https://cloudflare-error-page-3th.pages.dev` | Halaman penyamaran default. Bisa berupa URL web atau `1101`. |
| **GO2SOCKS5** | Tidak | `blog.example.com,*.example.net,*google.com` | Daftar host yang dipaksa lewat SOCKS5. Gunakan `*` untuk wildcard. |
| **DEBUG** | Tidak | `1` atau `true` | Mengaktifkan log debug `console.log`. Default mati. |
| **OFF_LOG** | Tidak | `1` atau `true` | Mematikan pencatatan log ke KV. Default log aktif. |
| **BEST_SUB** | Tidak | `1` atau `true` | Mengaktifkan mode preferred subscription generator. Default mati. |

Catatan penting:

- `ADMIN` adalah variable paling penting. Tanpa `ADMIN`, aplikasi akan menampilkan halaman `noADMIN`.
- Binding KV harus bernama `KV`. Jika tidak ada KV dan tidak ada `UUID`, aplikasi akan menampilkan halaman `noKV`.
- `UUID` harus valid UUIDv4. Format yang salah dapat membuat node gagal digunakan.

---

## Tips Konfigurasi

Untuk mengubah **TOKEN subscription** dan **UUID validasi node**, gunakan salah satu cara berikut:

1. Ubah nilai `ADMIN` atau `KEY`. Token dan UUID turunan akan berubah otomatis.
2. Isi variable `UUID` agar UUID node tetap dan tidak berubah.

edgetunnel juga mendukung pergantian mode proxy lewat path atau query URL.

### Menggunakan ProxyIP

```url
/proxyip=proxyip.cmliussss.net
/?proxyip=proxyip.cmliussss.net
```

### Menggunakan SOCKS5

```url
/socks5=user:password@127.0.0.1:1080
/?socks5=user:password@127.0.0.1:1080
/socks://dXNlcjpwYXNzd29yZA==@127.0.0.1:1080
/socks5://user:password@127.0.0.1:1080
```

Path dengan format `socks://` atau `socks5://` akan mengaktifkan SOCKS5 global.

### Menggunakan HTTP Proxy

```url
/http=user:password@127.0.0.1:1080
/http://user:password@127.0.0.1:8080
```

### Menggunakan HTTPS, TURN, atau SSTP

```url
/https=user:password@127.0.0.1:443
/turn=user:password@127.0.0.1:3478
/sstp=user:password@127.0.0.1:443
```

Format global juga tersedia:

```url
/https://user:password@127.0.0.1:443
/turn://user:password@127.0.0.1:3478
/sstp://user:password@127.0.0.1:443
```

---

## Client yang Didukung

| Platform | Client rekomendasi | Catatan |
| :--- | :--- | :--- |
| **Windows** | [v2rayN](https://github.com/2dust/v2rayN), [FlClash](https://github.com/chen08209/FlClash), [mihomo-party](https://github.com/mihomo-party-org/mihomo-party), [Clash Verge Rev](https://github.com/ClashVerge/ClashVerge-Rev) | Didukung penuh. |
| **Android** | [ClashMetaForAndroid](https://github.com/MetaCubeX/ClashMetaForAndroid), [FlClash](https://github.com/chen08209/FlClash), [v2rayNG](https://github.com/2dust/v2rayNG) | Disarankan memakai core Meta. |
| **iOS** | [Surge](https://surgeapp.com/), [Shadowrocket](https://shadowrocket.com/), [Stash](https://stashapp.com/) | Didukung penuh. |
| **macOS** | [FlClash](https://github.com/chen08209/FlClash), [mihomo-party](https://github.com/mihomo-party-org/mihomo-party), [Clash Verge Rev](https://github.com/ClashVerge/ClashVerge-Rev), [Surge](https://surgeapp.com/) | Cocok untuk perangkat Apple Silicon. |

---

## File Penting

| File | Fungsi |
| :--- | :--- |
| [_worker.js](./_worker.js) | Kode utama Cloudflare Worker/Pages Functions. |
| [wrangler.toml](./wrangler.toml) | Konfigurasi Wrangler untuk deployment Worker. |
| [CHANGELOG](./CHANGELOG) | Riwayat perubahan versi. |
| [img.png](./img.png) | Screenshot panel admin. |

---

## Catatan Keamanan

- Gunakan password `ADMIN` yang kuat.
- Jangan membagikan URL subscription atau token ke publik.
- Jika memakai `cf.json` atau Telegram log, simpan token/API key dengan hati-hati.
- Gunakan hanya pada lingkungan dan jaringan yang Anda miliki izin untuk kelola.
- Pastikan penggunaan proyek ini mematuhi aturan Cloudflare dan hukum yang berlaku di wilayah Anda.

---

## Kredit dan Referensi Upstream

### Sponsor upstream

- [Alice](https://url.cmliussss.com/alice)
- [EasyLinks](https://www.vmrack.net?ref_code=5Zk7eNhbgL7)
- [ZMTO(VTEXS)](https://zmto.com/?affid=1532)

### Kode/proyek yang dirujuk upstream

- [zizifn/edgetunnel](https://github.com/zizifn/edgetunnel)
- [3Kmfi6HP/EDtunnel](https://github.com/6Kmfi6HP/EDtunnel)
- [SHIJS1999/cloudflare-worker-vless-ip](https://github.com/SHIJS1999/cloudflare-worker-vless-ip)
- [Stanley-baby](https://github.com/Stanley-baby)
- [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR/tree/master/Clash/config)
- [Workers/Pages Metrics](https://t.me/zhetengsha/3382)
- [ToiCF/CF-Workers-HTTPS](https://github.com/ToiCF/CF-Workers-HTTPS)
- [ToiCF/CF-Workers-TURN](https://github.com/ToiCF/CF-Workers-TURN)
- [ToiCF/CF-Workers-SoftEther](https://github.com/ToiCF/CF-Workers-SoftEther)
- [eooce/Cloudflare-proxy](https://github.com/eooce/Cloudflare-proxy)
- [Sukka IP](https://ip.skk.moe/)
- [zhangtaile](https://github.com/cmliu/edgetunnel/pull/999)
- [1345695/edcloudwasm](https://github.com/1345695/edcloudwasm)

---

## Disclaimer

1. Proyek **edgetunnel** hanya ditujukan untuk edukasi, riset, dan pengujian keamanan pribadi.
2. Pengguna wajib mematuhi hukum dan regulasi yang berlaku di wilayah masing-masing.
3. Pengembang upstream tidak bertanggung jawab atas penyalahgunaan kode ini.
4. Proyek ini tidak memberikan jaminan apa pun atas kerusakan langsung maupun tidak langsung akibat penggunaan.
5. Gunakan secara bertanggung jawab dan hanya pada sistem yang memang Anda miliki atau diberi izin untuk kelola.

---

Jika proyek ini membantu, silakan beri star pada repository upstream sebagai bentuk dukungan.
