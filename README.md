# Test Solution Analyst - PT. XYZ

Jawaban test Solution Analyst untuk aplikasi pinjaman online PT. XYZ.

## Isi Repository

| File | Keterangan |
|---|---|
| `Jawaban Technical Assessment - Solution Analyst.pdf` | Jawaban soal 1 - 4 |

## Ringkasan Jawaban

| No | Soal | Isi Jawaban |
|---|---|---|
| 1 | High level design architecture | Arsitektur berlapis dengan pola event-driven (message broker), komponen dan alur pengajuan pinjaman |
| 2 | Screen flow dan ERD | 2 screen flow (onboarding dan aplikasi utama), ERD 11 tabel beserta relasinya |
| 3 | Detail design API | Sequence diagram, flowchart validasi, state diagram status pinjaman, spesifikasi endpoint |
| 4 | Screen behavior | Perilaku 16 screen berdasarkan screen flow |

## Asumsi Utama

- Satu user hanya boleh memiliki satu pinjaman aktif atau dalam proses.
- Plafon maksimal Rp 12.000.000, tenor maksimal 12 bulan.
- Hasil pengajuan (diterima atau ditolak) dikirim lewat email, SMS, dan push notification.
- Pencairan dana dan pembayaran cicilan memakai payment gateway (virtual account).

## Tools

draw.io dan diagram berbasis teks (sequence diagram, flowchart, state diagram, ERD).
