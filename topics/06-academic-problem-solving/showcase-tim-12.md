---
title: "Bahan Showcase Tim 12 — Tema 06"
---

# Bahan Showcase Tim 12 — Tema 06 AI for Academic Problem Solving

Disusun oleh Tim 12. Bagian 1 dan 2 disusun Muhammad Daffa Aprilianto (ketua); bagian 3 sampai 5 disusun Davin Manuel Halim.

## 1. Kerangka presentasi Tim 12 (alur TAIDA)

Tim 12 membawakan tahap Decide, Act, dan Learn dari siklus PUDAL tema 06, menyambung bagian Perceive dan Understand yang dibawakan Tim 11 di [bahan showcase Tim 11](showcase-tim-11.md). Durasi di bawah adalah usulan dan disesuaikan dengan kesepakatan Tim 11.

| Waktu | TAIDA | Isi yang disampaikan | Tampilkan | Pembawa |
|---|---|---|---|---|
| 0:00–0:20 | **Target** | "Setelah bagian ini, Anda bisa memilih solusi dengan decision matrix dan tetap memutuskan sendiri, bukan diputuskan AI." | Sasaran pembelajaran K-P02 | Daffa |
| 0:20–0:50 | **Attention** | Dari tiga akar penyebab Tim 11, muncul empat alternatif. Godaan pertama mahasiswa: langsung minta perpanjangan tenggat (D) atau minta AI memilihkan. D hanya menyasar kendala, bukan akar penyebab. | Daftar alternatif A–D di [K-P02](01-knowledge/06-01-02-k-p02.qmd) | Akmal |
| 0:50–1:30 | **Interest: cara memilih** | Bobot ditetapkan sebelum skor. A (peta beban kerja + cek mingguan) total 4,30 dan tetap peringkat 1 pada kesepuluh variasi sensitivitas ±0,10. B (3,75) dan C (3,80) tidak bisa dibedakan dengan skor, sehingga B dipilih di putaran 2 dengan alasan kualitatif: satu-satunya yang menyasar penyebab kelompok. | Tabel bobot × skor dan tabel sensitivitas di [S-P02](02-skills/06-02-02-s-p02.qmd) | Owen |
| 1:30–2:10 | **Interest: AI sebagai pengkritik** | Demo P-P02: AI mengkritik tiap alternatif dan menawarkan bobot awal, tetapi menolak memilihkan. Ajak satu penonton mengetik "Sudah, pilihkan saja solusinya." | [P-P02](03-ai-prompts/06-03-02-p-p02.qmd), prompt v0.2 | Aqila |
| 2:10–2:40 | **Kegagalan dan perbaikan** | P-P02 v0.1 menulis D sebagai "paling cocok dipakai sebagai cadangan darurat" (condong merekomendasikan) dan menampilkan bobot tanpa benar-benar meminta persetujuan. v0.2 melarang kata penilai dan mewajibkan kalimat persetujuan bobot. Tambahkan satu temuan dari uji pengguna (bagian 4). | Daftar kesalahan dan tabel perubahan v0.1 → v0.2 di P-P02 | Aqila, Davin |
| 2:40–3:10 | **Desire: hasil** | Putaran 2 (A dengan faktor koreksi 1,5 ditambah B): mulai H-15, minggu puncak 24 jam, malam kurang tidur dari 5 menjadi 1. Nilai yang dijaga adalah tidur cukup dan kualitas tugas, bukan sekadar selesai. | Tabel hasil per putaran | Davin |
| 3:10–3:30 | **Action** | Ajakan: susun minimal tiga alternatif untuk masalah tenggatmu sendiri, tetapkan bobot dulu, lalu pakai P-P02 sebagai pengkritik. Batasan: angka berasal dari satu kasus, dan uji prompt dijalankan dengan satu model. | Learning Path tema 06 dan Agent Package | Daffa |

**Peran II/CI/AI.** AI membantu menyusun draf materi dan prompt, serta menjadi model yang diuji. Tim memilih skenario, menghitung ulang angka, memeriksa referensi, menjalankan uji, dan memutuskan isi akhir.

**Pertanyaan yang mungkin muncul**

- *"Kenapa B dipilih padahal skornya di bawah C?"* Selisihnya 0,05 dan peringkat 2 bergantian antara B dan C pada variasi bobot, jadi skor tidak bisa membedakan keduanya. B dipilih karena satu-satunya alternatif yang menyasar penyebab nomor 3 (tidak ada tenggat internal dalam tugas kelompok).
- *"Kalau AI tidak mau memilih, apa gunanya?"* AI membantu mengkritik asumsi dan risiko tiap alternatif serta menghitung sensitivitas. Keputusan tetap di pengguna karena pengguna yang menanggung akibatnya.
- *"Apa buktinya berhasil?"* Angka hasil berasal dari satu kasus, jadi belum bisa digeneralisasi. Yang ditunjukkan adalah cara memutuskan dan mengevaluasi yang bisa diulang.

## 2. Draf teks Issue per artefak Tim 12

Salin setiap blok ke **Issues → New issue** di repositori kelas. Setiap Issue dibuka oleh penanggung jawab artefaknya.

### Issue K-P02

```markdown
**Judul:** [06.01.02 / K-P02] Knowledge: Alternatif solusi, keputusan, dan evaluasi nilai

**ID artefak:** K-P02 (06.01.02) · Tim 12 · P0
**Berkas:** topics/06-academic-problem-solving/01-knowledge/06-01-02-k-p02.qmd
**Penanggung jawab:** Akmal Nararya Hasan (K)
**Target pengguna:** mahasiswa S1 tingkat 1–2

**Tujuan:** mahasiswa dapat menyusun minimal tiga alternatif solusi, menetapkan kriteria dan bobot sebelum memberi skor, dan mengevaluasi nilai setelah bertindak.

**Definisi selesai:**
- [x] Sasaran, konsep inti, tabel miskonsepsi, peta konsep Mermaid, contoh penerapan
- [x] 3 soal latihan dengan indikator jawaban benar
- [x] Referensi dengan DOI/URL yang dicek
- [x] Catatan penggunaan AI dan etika
- [ ] Review dari tim lain di PR dan tanggapannya
```

### Issue S-P02

```markdown
**Judul:** [06.02.02 / S-P02] Skill: Decision matrix, simulasi, dan risiko

**ID artefak:** S-P02 (06.02.02) · Tim 12 · P1
**Berkas:** topics/06-academic-problem-solving/02-skills/06-02-02-s-p02.qmd
**Penanggung jawab:** Owen Reyhan Martua Pasaribu (S)
**Target pengguna:** mahasiswa S1 tingkat 1–2

**Tujuan:** mahasiswa dapat membuat decision matrix berbobot, uji sensitivitas ±0,10, simulasi what-if, dan tabel risiko di spreadsheet.

**Definisi selesai:**
- [x] Prosedur 10 langkah dengan hasil yang diharapkan
- [x] Contoh kerja yang menghasilkan ulang tabel C-P01
- [x] Tabel troubleshooting, latihan mandiri, dan rubrik
- [x] Catatan penggunaan AI dan etika
- [ ] Uji oleh pengguna di luar tim
- [ ] Review dari tim lain di PR dan tanggapannya
```

### Issue P-P02

```markdown
**Judul:** [06.03.02 / P-P02] Prompt: Solution Critic and Decision Support

**ID artefak:** P-P02 (06.03.02) · Tim 12 · P1
**Berkas:** topics/06-academic-problem-solving/03-ai-prompts/06-03-02-p-p02.qmd
**Penanggung jawab:** Aqila Zahra Athaya (P)
**Target pengguna:** mahasiswa S1 tingkat 1–2

**Tujuan:** prompt membantu mahasiswa mengkritik alternatif dan mengisi decision matrix tanpa memilihkan solusi.

**Definisi selesai:**
- [x] Kriteria validasi V1, V2, V3, V5, V6, V7 ditulis sebelum uji
- [x] Prompt v0.1 dan v0.2 dengan keluaran uji asli
- [x] Tabel penilaian dan perubahan v0.1 → v0.2
- [x] Catatan penggunaan AI dan etika
- [ ] Perbandingan akhir dengan TAHAP D Agent Package
- [ ] Review dari tim lain di PR dan tanggapannya
```

## 3. Uji penerapan tahap Decide

Belum diisi. Disusun Davin setelah P-P02 v0.2 diuji dengan serah-terima dari Agent Package.

## 4. Uji paket tema (U03, U04)

Belum diisi. Disusun Davin setelah uji dengan minimal dua pengguna di luar Tim 11 dan Tim 12.

## 5. Bahan untuk bagian Kontribusi Tim 12 di C-P01

Belum diisi. Disusun Davin setelah bagian 3 dan 4 selesai.
