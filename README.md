# BrainstormIde

Papan ide sederhana untuk menangkap ide yang muncul tiba-tiba. Nanti bisa lupa beberapa hari kemudian — ini tempat mencatatnya dulu, biar nggak hilang.

## Fitur

- Input ide apa saja (bebas, tanpa struktur)
- Tiap item punya label umur: `baru sekarang`, `1 hari`, `n hari`
  - 🔥 merah = sudah ≥1 hari (semenit lama)
  - abu = ≥3 hari (dingin, belum dikerjakan)
- Tandai `Selesai` / batalkan
- Hapus item
- Simpan di `localStorage` browser
- Responsive, dark mode

## Teknologi

- Vanilla HTML / CSS / JavaScript (single `index.html`)
- localStorage
- No framework, no build step

## Jalankan

Buka `index.html` langsung di browser, atau deploy ke GitHub Pages.

## Deploy (GitHub Pages)

CI di `.github/workflows/pages.yml` — deploy otomatis saat push ke `main`.

## Arsitektur

```mermaid
flowchart LR
  A[index.html] --> B[localStorage<br>key: brainstormIde]
  B --> C[render list ide<br>+ label umur<br>baru / 🔥 / dingin]
  C --> D[Selesai / hapus]
  D --> B
  E[.github/workflows/pages.yml] --> F[GitHub Pages]
  A --> F
```

- `index.html` — satu-satunya asset; markup + CSS + JS.
- Data (list ide + flag selesai) di `localStorage` key `brainstormIde`.
- Umur item = `hariSejak(createdAt)`; label dingin jika ≥3 hari.
- GitHub Pages via Actions deploy `index.html` setelah push.
