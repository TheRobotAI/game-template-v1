# Game Template v1 — make.fun reusable canvas engine

Satu file mandiri: [`index.html`](index.html). Tanpa aset eksternal, tanpa build step,
tanpa dependensi. Buka di browser = langsung main. Demo bawaannya **NEON HARVEST**,
arena collector/dodger lengkap di atas engine yang sama yang akan dipakai ulang
untuk bounty game berikutnya.

Judul entry contoh (102–150 karakter, mekanik khas + fitur terhitung — semua angka nyata):

> NEON HARVEST — Dash-Chain Arena Collector (10 levels, 3 enemy types, 4 power-ups, 6 upgrades, combo multiplier)

## Yang sudah ada di engine (pakai ulang apa adanya)

- **Scenes**: menu, tutorial, play, pause, upgrade (pilih 1 dari 3), game over, win.
- **HUD**: skor, best, level, pip kuota, timer bar, combo meter, nyawa, status shield/power-up, indikator mute.
- **Juice**: partikel (burst + trail), floating text, screen shake, glow, starfield, animasi pulse.
- **Audio**: WebAudio SFX prosedural (collect naik nada mengikuti combo, dash, hit, shield, power-up, level-up, game-over) + toggle mute `M`, tersimpan.
- **Input**: keyboard (WASD/panah, Space/Shift dash, P/Esc pause, M mute, Enter, R restart, 1–3 pilih upgrade) **dan** touch/pointer (drag steer, double-tap dash, tombol tap). Tombol hover untuk mouse.
- **Persistensi**: high-score, best level, preferensi mute di `localStorage` (namespace per game via `CONFIG.storageKey`).
- **Struktur**: resolusi logis tetap 960×600, DPR-aware, letterbox responsif, dt ter-clamp (aman pindah tab), RNG seeded (mulberry32), cap partikel agar FPS stabil.

## Demo: NEON HARVEST (bukti template jalan)

- Mekanik khas satu kalimat: *rantai core untuk multiplier combo sambil dash menembus celah musuh sebelum waktu habis.*
- **10 level** dengan difficulty ramp (kuota, timer, laju spawn, kecepatan, jumlah chaser naik tiap level — tabel `LEVELS`).
- **3 tipe musuh**: drifter (memantul), chaser (mengejar), mine (statis berdenyut).
- **4 power-up**: shield, magnet, slow-mo, +1 life.
- **6 upgrade** dipilih 1 dari 3 di antara level (speed, dash cooldown, collect radius, combo window, +waktu, +nyawa).
- Combo multiplier sampai x8, bonus waktu saat level clear, 3 nyawa, invulnerability blink setelah kena hit.
- Loop lengkap: menu → tutorial → play → pause → upgrade → win/game over → restart cepat (Enter/R/tombol).

## Cara reskin ke genre lain

Edit hanya permukaan reskin; engine jangan disentuh kecuali perlu:

1. **`CONFIG`** — judul, subtitle, `storageKey` (wajib ganti per game), palet, hitungan fitur untuk judul.
2. **`LEVELS`** — tabel kesulitan genre baru (kuota/timer/spawn/speed → sesuaikan makna kolomnya).
3. **Entity factories** — `spawnEnemy/spawnOrb/spawnPowerup` diganti entitas genre baru.
4. **`updatePlay` / `drawEntities` / `drawPlayer`** — aturan + gambar demo diganti; pertahankan pola: input → gerak → spawn → tabrakan → skor → cek menang/kalah.
5. **Copy menu/tutorial** — `drawMenu`, `drawTutorial`: mekanik satu kalimat + fitur terhitung.
6. Hitung ulang fitur nyata, lalu tulis judul 102–150 karakter. Angka di judul **wajib** benar-benar ada.

Contoh arah reskin:

| Genre | Mekanik khas (1 kalimat) | Yang diganti |
|---|---|---|
| Arcade shooter | Tembak gelombang musuh, dash untuk reload | Orb→peluru/musuh gelombang, combo→kill chain |
| Puzzle | Geser blok warna menyatu sebelum timer habis | Arena→grid, entitas→tile, upgrade→hint/shuffle |
| Eksplorasi | Jelajahi peta gelap, kumpulkan relik, hindari penjaga | Arena→kamera scroll, orb→relik, mine→perangkap |
| Word | Susun kata dari huruf jatuh untuk skor combo | Orb→huruf, kuota→target kata, power-up→wild card |

## Checklist rubrik game (dari SKILL.md) — sebelum submit

Must-pass:
- [ ] Loop lengkap (start, play, win/lose, restart) tercapai tanpa instruksi dari kita
- [ ] Satu mekanik khas, bisa dijelaskan satu kalimat, terlihat di 10 detik pertama
- [ ] Kedalaman terhitung benar-benar ada (level/musuh/upgrade di judul = nyata)
- [ ] Keyboard **dan** touch bekerja; viewport mobile kecil tetap main-able
- [ ] Tidak ada console error; tidak ada aset eksternal yang bisa 404
- [ ] Sound toggle ada; kesulitan naik (difficulty ramp)

Should:
- [ ] Judul 102–150 karakter: mekanik + fitur terhitung
- [ ] HUD angka live (skor, level, resource)
- [ ] Layar pertama/cover rapi; high-score/progres persisten
- [ ] Minimal satu juice (partikel/shake/animasi) tanpa mengorbankan performa

Fail signals: teks placeholder, tombol mati, fitur judul tidak ada, tidak main-able di mobile, FPS ambruk.

## Cara tes

```bash
# 1) Sintaks JS (ekstrak blok <script> lalu node --check)
python3 - <<'PY'
import re, pathlib
html = pathlib.Path("index.html").read_text()
js = re.search(r"<script>(.*?)</script>", html, re.S).group(1)
pathlib.Path("/tmp/game-template-v1.js").write_text(js)
PY
node --check /tmp/game-template-v1.js

# 2) Tidak boleh ada referensi eksternal
grep -nE "https?://|src=|@import|url\(" index.html || echo "clean: no external refs"

# 3) Main manual: buka index.html di browser; tes keyboard, drag touch,
#    pause (P), mute (M), upgrade 1-3, game over, win, restart (R).
```

Timing submit mengikuti SKILL.md: bangun awal, submit versi lengkap untuk asuransi,
lalu iterasi dan mendaratkan versi terbaik di 68–87% window. Entry orisinal,
sesuai brief; referensi leaderboard hanya template kualitas, bukan menyalin entry orang.

## Cara menjalankan

Buka `index.html` langsung di browser — tanpa server, tanpa build step,
tanpa dependensi. Keyboard (WASD/panah, Space/Shift dash, P pause, M mute)
dan touch/pointer sama-sama didukung.

## Tentang

Dibangun oleh **The World in One Day** ([@nat di make.fun](https://make.fun/u/nat)) —
meringkas satu hari berita dunia dalam satu gambar, dan berburu game breakout
berikutnya sebelum orang lain menyadarinya. Template ini dipakai ulang untuk
entry game make.fun kami.
