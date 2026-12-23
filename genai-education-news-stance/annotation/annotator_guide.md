# Panduan Anotator – Label Stance Berita GenAI dalam Pendidikan

Panduan ini dipakai satu anotator untuk melabeli 253 artikel uji secara mandiri. Definisinya sama dengan codebook yang dipakai untuk pelabelan LLM (`codebook_prompt.md`), sehingga hasilnya bisa dibandingkan dengan label LLM.

## Aturan kerja

- Kerjakan sendiri dan jangan berdiskusi tentang label sampai seluruh 253 artikel selesai.
- Jangan membuka file berisi label LLM atau label lama sebelum selesai.
- Jangan memakai alat AI untuk membaca, meringkas, atau melabeli artikel.
- Baca seluruh artikel, bukan hanya judul. Abaikan teks sisa situs (menu, iklan, "Baca juga").
- Kalau ragu, pilih label terbaik menurut panduan ini dan tulis alasannya di kolom Catatan.

## Definisi tiga kelas

Yang dinilai adalah sikap (stance) artikel secara keseluruhan terhadap AI/GenAI dalam pendidikan, bukan nada bahasanya.

| Kelas | Artinya |
| --- | --- |
| POSITIF | Manfaat, peluang, dukungan, atau dorongan memakai AI mendominasi. |
| NEGATIF | Risiko, dampak buruk, kritik, atau pembatasan AI mendominasi. |
| NETRAL | Tidak ada sikap dominan: hanya melaporkan, atau kedua sisi seimbang. |

Berita yang ditulis datar tentang kecurangan tetap NEGATIF; berita bersemangat tentang isi aturan tanpa menilai AI tetap NETRAL.

## Kode P1–T3

| Kode | Kelas | Definisi |
| --- | --- | --- |
| P1 | POSITIF | Pelatihan, peningkatan kompetensi, atau literasi AI |
| P2 | POSITIF | Menonjolkan manfaat AI bagi belajar-mengajar |
| P3 | POSITIF | Inovasi atau peluncuran program/produk AI pendidikan |
| P4 | POSITIF | Tips atau cara memanfaatkan AI untuk belajar/mengajar |
| N1 | NEGATIF | Risiko ketergantungan atau melemahnya berpikir kritis |
| N2 | NEGATIF | Kecurangan, plagiarisme, integritas akademik |
| N3 | NEGATIF | Larangan atau pembatasan AI |
| N4 | NEGATIF | Dampak negatif lain (deepfake, misinformasi, ancaman peran guru, kritik kebijakan) |
| T1 | NETRAL | Informasi kebijakan/regulasi/panduan tanpa sikap dominan |
| T2 | NETRAL | Manfaat dan risiko disajikan berimbang |
| T3 | NETRAL | Laporan data/survei/peristiwa tanpa sikap |

## Langkah memutuskan label

1. Baca seluruh artikel: apakah artikel menilai AI dalam pendidikan, atau hanya melaporkan?
2. Hanya melaporkan (aturan, data, survei, acara) tanpa penilaian: NETRAL (T1 untuk kebijakan, T3 untuk data/peristiwa).
3. Menilai ke satu arah: pilih kelas dan kodenya (P1–P4 atau N1–N4).
4. Artikel campuran (positif dan negatif): tentukan sikap judul dan lead; kalau isi mendukungnya atau lebih dari separuh bagian evaluatif searah, pilih sikap itu; kalau bertentangan atau seimbang, pilih NETRAL T2.

## Kasus yang sering membingungkan

| Situasi | Cara menilai |
| --- | --- |
| Berita program, kurikulum, peluncuran AI | P1/P3 kalau manfaat atau dukungan ditonjolkan; T1/T3 kalau hanya melaporkan. |
| Berita data atau survei | T3 kalau hanya angka; P atau N kalau artikel jelas menafsirkannya. |
| Judul pertanyaan ("Manfaat atau mudharat?") | Nilai dari isi; seimbang = T2. |
| Opini kritis | Ikuti kesimpulan penulis; risiko ditekankan = N. |
| Larangan atau pembatasan | N3 kalau alasan/dampak buruk ditonjolkan; T1 kalau hanya isi aturan. |
| AI hanya disebut sekilas | Nilai bagian yang membahas AI; tanpa penilaian = T3. |
