# rupamod

Registry modul tambahan untuk bahasa pemrograman [Rupa](https://github.com/aidomx/rupa).

Repository ini bukan tempat pengembangan compiler atau stdlib. Modul bawaan
Rupa (`fs`, `math`, `dom`, `reactive`, `view`, `database`, dan lainnya) tetap
berada di folder `modules/` pada repo utama `aidomx/rupa` dan ikut dikemas ke
binary `rupa`. Modul di repo ini berdiri terpisah, tidak masuk arsip bawaan,
dan dipasang oleh pengguna sesuai kebutuhan.

## Struktur

Satu modul = satu direktori di root repository:

```text
rupamod/
├── <nama-modul>/
│   ├── module.json       # metadata modul (wajib)
│   ├── index.rp          # entry point paket (wajib)
│   ├── ...               # file .rp pendukung
│   └── README.md         # dokumentasi pemakaian (opsional)
└── ...
```

Contoh `module.json`:

```json
{
  "name": "querybuilder",
  "author": "Aidomx",
  "version": "1.0.0",
  "description": "Query builder sederhana untuk Rupa"
}
```

Ketentuan:

- Nama direktori sama dengan `name` di `module.json`.
- Gunakan nama huruf kecil, angka, `-`, atau `_`; hindari nama modul bawaan
  (`math`, `fs`, `dom`, `reactive`, `view`, `database`, `session`, `sys`,
  `moment`) dan nama `rupa`.
- `index.rp` adalah entry point paket; file lain boleh diimpor secara relatif
  dari dalam direktori modul.
- Jangan commit artefak build, cache, atau file environment seperti `build/`,
  `dist/`, `.cache/`, dan `.env`.

## Menambah modul

1. Fork repository ini dan buat branch baru.
2. Tambahkan direktori modul beserta `module.json` dan `index.rp`.
3. Uji modul dengan compiler Rupa sebelum mengajukan perubahan.
4. Buka pull request ke branch `main` dengan menjelaskan fungsi dan cara
   memakai modul.

## Instalasi lokal

Untuk mencoba modul dari checkout lokal:

```bash
bade install ./<nama-modul>
# atau dengan nama dan versi eksplisit:
bade add <nama-modul> ./<nama-modul> <versi>
```

Modul akan disalin ke arsip `~/.rupa/rupa_modules<ext>`. Perintah `bade list`
menampilkan isi arsip dan `bade remove <nama-modul>` menghapusnya kembali.

## Lisensi

Repository ini dilisensikan di bawah Apache License 2.0 — lihat
[`LICENSE`](./LICENSE).
