# Skill Demand Analysis

Analisis mingguan permintaan skill di pasar kerja dari data lowongan kerja LinkedIn (4 minggu terakhir). Membandingkan demand industri terhadap skill terverifikasi pemilik, lalu menghasilkan:

- **`skill_gap_report.md`** — 30 skill paling banyak diminta, gap prioritas, dan korelasi antar-skill
- **`project_ideas.md`** — ide proyek konkret untuk menutup gap dan memperdalam kekuatan
- **`learning_plan.md`** — roadmap belajar 12 minggu berbasis proyek

## Hasil Analisis Terbaru

*Generated: 2026-12-14 — 112 lowongan dianalisis (posted dalam 30 hari terakhir)*

| Peringkat | Skill | Demand | % Lowongan | Dimiliki |
|-----------|-------|--------|------------|----------|
| 1 | Git | 57 | 50.9% | ✅ |
| 2 | Python | 52 | 46.4% | ✅ |
| 3 | Workflow | 50 | 44.6% | ✅ |
| 4 | Automation | 50 | 44.6% | ✅ |
| 5 | RAG | 50 | 44.6% | ✅ |
| 6 | REST | 41 | 36.6% | ✅ |
| 7 | LLM | 37 | 33.0% | ✅ |
| 8 | React | 36 | 32.1% | ✅ |
| 9 | CI/CD | 35 | 31.2% | ❌ |
| 10 | AWS | 29 | 25.9% | ✅ |

**Gap yang perlu ditutup:** CI/CD (31.2%, satu-satunya gap prioritas tinggi), lalu Rust (18.8%), Azure (17.0%), GCP (15.2%), Kubernetes (11.6%), Node.js (11.6%).

**Pola pasar:** lowongan automation/AI engineer konsisten menggabungkan *Python + RAG + workflow automation*, dengan Git dan CI/CD sebagai syarat dasar engineering. Pasangan skill paling erat: `git ↔ workflow` (31 lowongan), `python ↔ rag` (29), `automation ↔ workflow` (29), `ci/cd ↔ git` (26).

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
