# Skill Demand Analysis

Analisis mingguan permintaan skill di pasar kerja dari data lowongan kerja LinkedIn (4 minggu terakhir). Membandingkan demand industri terhadap skill terverifikasi pemilik, lalu menghasilkan:

- **`skill_gap_report.md`** — 30 skill paling banyak diminta, gap prioritas, dan korelasi antar-skill
- **`project_ideas.md`** — ide proyek konkret untuk menutup gap dan memperdalam kekuatan
- **`learning_plan.md`** — roadmap belajar 12 minggu berbasis proyek

## Hasil Analisis Terbaru

*Generated: 2026-12-21 — 224 lowongan dianalisis (posted dalam 30 hari terakhir)*

| Peringkat | Skill | Demand | % Lowongan | Dimiliki |
|-----------|-------|--------|------------|----------|
| 1 | Git | 108 | 48.2% | ✅ |
| 2 | Automation | 105 | 46.9% | ✅ |
| 3 | Workflow | 102 | 45.5% | ✅ |
| 4 | RAG | 98 | 43.8% | ✅ |
| 5 | Python | 97 | 43.3% | ✅ |
| 6 | REST | 84 | 37.5% | ✅ |
| 7 | React | 69 | 30.8% | ✅ |
| 8 | LLM | 67 | 29.9% | ✅ |
| 9 | CI/CD | 62 | 27.7% | ❌ |
| 10 | Java | 59 | 26.3% | ✅ |

**Gap yang perlu ditutup:** CI/CD (27.7%, satu-satunya gap prioritas tinggi), lalu Rust (17.0%), Azure (17.0%), GCP (13.8%), Kubernetes (11.2%), Node.js (11.2%), Vector (10.7%).

**Pola pasar:** lowongan automation/AI engineer konsisten menggabungkan *Python + RAG + workflow automation*, dengan Git dan CI/CD sebagai syarat dasar engineering. Pasangan skill paling erat: `automation ↔ workflow` (63 lowongan), `git ↔ workflow` (58), `automation ↔ python` (55), `automation ↔ rag` (54).

## Cara Menjalankan

```bash
# Prasyarat: Python 3.11+, data scrape di data/processed/jobs_matched/matched_*.json
python tools/skill_demand_analyzer.py
```

Skrip membaca skill terverifikasi dari `USER_SKILLS.md`, mengambil semua lowongan dari 4 minggu terakhir, menghitung frekuensi + korelasi skill, lalu menghasilkan 3 laporan di `skill_demand_analysis/`.

## Struktur

```
skill-demand-analysis/
├── skill_gap_report.md   # demand vs skill, gap, co-occurrence
├── project_ideas.md      # proyek untuk menutup gap & memperdalam kekuatan
└── learning_plan.md      # roadmap 12 minggu berbasis proyek
```

## Catatan Metodologi

- Data: lowongan LinkedIn, skill diekstrak dari teks JD (`required_skills`, `nice_to_have_skills`). Label `top_matches` **tidak** dihitung sebagai demand karena itu nama skill di portofolio pemilik (hasil embedding match), bukan permintaan pasar.
- Matching skill pemilik: substring/core-keyword match terhadap `USER_SKILLS.md` (39 skill terverifikasi) + baseline CS
- Analisis hanya melihat 4 minggu terakhir agar relevan dengan tren pasar saat ini

## Lisensi

MIT © 2026 Agung Trimahmudi
