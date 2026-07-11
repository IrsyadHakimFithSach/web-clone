# web-clone

Claude Code skill untuk meng-clone website/aplikasi dari **ide satu kalimat**, **URL referensi**, atau **screenshot** — dengan alur *blueprint dulu, baru coding*, memakai tools gratis.

> A Claude Code skill that turns an idea, a reference URL, or screenshots into a structured build blueprint (design, stack, per-tool prompts, chain of commands) before any code is written. Free tools only.

## Cara kerja

```
Ide / URL / Screenshot
        │
        ▼
  Pertanyaan singkat (maks 4 — stack TIDAK ditanya, diputuskan dengan alasan)
        │
        ▼
  blueprint.md  ← ide dipertajam, scope MVP, stack, design spec,
        │          prompt pack per tool, context pack, harness plan, prosedur
        ▼
  Konfirmasi ("lanjut")
        │
        ▼
  Chain of commands: AI Studio → Stitch → Figma → Claude Code → deploy
```

Tiga skenario input, semuanya didukung:

| Input | Jalur |
|---|---|
| Screenshot saja | Claude membaca gambar langsung → ekstrak layout, warna (hex), font, komponen |
| Nama/URL website | Riset via Google AI Studio → inventori fitur & flow |
| Ide murni tanpa referensi | Design spec dari tipe produk, blueprint dari ide yang dipertajam |

## Tools yang dipakai (semua gratis)

- **Claude Code** — planner & builder utama
- **Google AI Studio** (Gemini) — riset / reverse-engineering website referensi
- **Google Stitch** — generate UI dari prompt teks atau gambar referensi
- **Figma** (free) — rapikan hasil Stitch, kunci warna & spacing

## Instalasi

Salin folder skill ke direktori skills pribadi Claude Code, lalu mulai sesi baru:

```powershell
# Windows
Copy-Item -Recurse skills\web-clone "$env:USERPROFILE\.claude\skills\web-clone"
```

```bash
# macOS / Linux
cp -r skills/web-clone ~/.claude/skills/web-clone
```

## Pemakaian

Di Claude Code, ketik:

```
/web-clone saya ingin membuat website voice recording
/web-clone clone website ini https://contoh.com
/web-clone clone website dari gambar ini   (lampirkan screenshot)
```

Claude akan membuat `blueprint.md`, menunggu konfirmasi Anda, baru menjalankan chain of commands.

## Kombinasi dengan repo & plugin lain

Skill ini berdiri sendiri, tapi makin kuat jika dipadukan dengan:

<!-- OTHER-REPOS -->

- **[everything-claude-code (ECC)](https://github.com/affaan-m/everything-claude-code)** — `/ecc:plan-prd`, `/ecc:orch-build-mvp`, `/ecc:feature-dev` untuk fase plan & build
- **superpowers** (plugin resmi Claude Code) — brainstorming, TDD, systematic debugging
- **ui-ux-pro-max** — intelijen style/palette/font untuk design spec
- **vercel** (plugin resmi) — `/vercel:deploy` untuk output website

## Etika

Hanya clone website yang berhak Anda buat ulang — hormati hak cipta, merek, dan aset brand. Tiru struktur dan fungsinya, bukan logo, nama, atau konten milik orang lain.

## Lisensi

MIT
