# Skill Gap Report — Industrial Demand vs Agung's Skills
*Generated: 2026-12-14 03:35 | Jobs analyzed: 112*

## 📊 Top 30 Demanded Skills
| Rank | Skill | Demand (#JD) | % of Jobs | Agung Has | Priority |
|------|-------|-------------|-----------|-----------|----------|
| 1 | **git** | 57 | 50.9% | ✅ | LOW |
| 2 | **python** | 52 | 46.4% | ✅ | LOW |
| 3 | **automation** | 50 | 44.6% | ✅ | LOW |
| 4 | **workflow** | 50 | 44.6% | ✅ | LOW |
| 5 | **rag** | 50 | 44.6% | ✅ | LOW |
| 6 | **rest** | 41 | 36.6% | ✅ | LOW |
| 7 | **llm** | 37 | 33.0% | ✅ | LOW |
| 8 | **react** | 36 | 32.1% | ✅ | LOW |
| 9 | **ci/cd** | 35 | 31.2% | ❌ | HIGH |
| 10 | **aws** | 29 | 25.9% | ✅ | LOW |
| 11 | **java** | 28 | 25.0% | ✅ | LOW |
| 12 | **javascript** | 24 | 21.4% | ✅ | LOW |
| 13 | **typescript** | 22 | 19.6% | ✅ | LOW |
| 14 | **rust** | 21 | 18.8% | ❌ | MED |
| 15 | **docker** | 21 | 18.8% | ✅ | LOW |
| 16 | **azure** | 19 | 17.0% | ❌ | MED |
| 17 | **gcp** | 17 | 15.2% | ❌ | MED |
| 18 | **vector** | 14 | 12.5% | ❌ | MED |
| 19 | **kubernetes** | 13 | 11.6% | ❌ | MED |
| 20 | **node.js** | 13 | 11.6% | ❌ | MED |
| 21 | **express** | 12 | 10.7% | ❌ | MED |
| 22 | **angular** | 12 | 10.7% | ❌ | MED |
| 23 | **vue** | 12 | 10.7% | ❌ | MED |
| 24 | **next.js** | 12 | 10.7% | ✅ | LOW |
| 25 | **github** | 11 | 9.8% | ✅ | LOW |
| 26 | **terraform** | 10 | 8.9% | ❌ | MED |
| 27 | **postgresql** | 10 | 8.9% | ✅ | LOW |
| 28 | **embedding** | 10 | 8.9% | ✅ | LOW |
| 29 | **github actions** | 9 | 8.0% | ✅ | LOW |
| 30 | **nosql** | 8 | 7.1% | ✅ | LOW |

## 🎯 High-Priority Gaps (demand >20%, Agung missing)
- **ci/cd** — 35 JD (31.2%)

## 🟡 Medium Gaps (demand 10–20%, Agung missing)
- **rust** — 21 JD (18.8%)
- **azure** — 19 JD (17.0%)
- **gcp** — 17 JD (15.2%)
- **vector** — 14 JD (12.5%)
- **kubernetes** — 13 JD (11.6%)
- **node.js** — 13 JD (11.6%)
- **express** — 12 JD (10.7%)
- **angular** — 12 JD (10.7%)
- **vue** — 12 JD (10.7%)

## 🔗 Top Co-occurrences (skill pairs)
- **git** → workflow(31), python(29), rag(27), automation(26), ci/cd(26)
- **python** → rag(29), git(29), workflow(28), automation(27), llm(22)
- **automation** → workflow(29), python(27), git(26), rag(24), llm(16)
- **workflow** → git(31), automation(29), python(28), llm(25), rag(25)
- **rag** → python(29), git(27), workflow(25), automation(24), llm(23)
- **rest** → git(24), react(22), ci/cd(21), python(20), rag(20)
- **llm** → workflow(25), rag(23), python(22), git(20), ci/cd(17)
- **react** → rest(22), git(21), ci/cd(19), typescript(19), java(18)
- **ci/cd** → git(26), rest(21), python(20), workflow(19), react(19)
- **aws** → rag(18), python(17), git(16), gcp(15), ci/cd(15)
- **java** → javascript(24), rest(18), react(18), python(16), git(15)
- **javascript** → java(24), react(18), rest(14), python(13), git(13)
- **typescript** → react(19), rest(15), git(14), ci/cd(13), python(11)
- **rust** → git(16), rag(14), llm(11), automation(9), workflow(9)
- **docker** → ci/cd(14), git(13), react(13), python(12), workflow(12)

---
## 🧪 Metodologi
- **Sumber**: LinkedIn job search publik, filter *posted in the last 30 days* (`f_TPR=r2592000`).
- **Sampel**: JD yang lolos validasi teks (bukan halaman kosong/rate-limited); lihat angka *Jobs analyzed* di atas.
- **Demand**: hanya skill yang diekstrak dari teks JD (`required_skills` + `nice_to_have_skills`).
  Label `top_matches` **tidak** dihitung karena itu nama skill di portofolio Agung sendiri
  (hasil embedding match), bukan permintaan pasar. Menghitungnya membuat laporan mengukur CV dengan CV.
- **Kolom 'Agung Has'**: substring match terhadap `references/cv-master/USER_SKILLS.md` + baseline skill CS.
  Tanda ❌ berarti skill tidak tercatat sebagai terverifikasi di USER_SKILLS.md, bukan berarti belum pernah dipakai.