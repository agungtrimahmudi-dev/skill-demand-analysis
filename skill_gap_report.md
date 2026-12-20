# Skill Gap Report — Industrial Demand vs Agung's Skills
*Generated: 2026-12-21 03:16 | Jobs analyzed: 224*

## 📊 Top 30 Demanded Skills
| Rank | Skill | Demand (#JD) | % of Jobs | Agung Has | Priority |
|------|-------|-------------|-----------|-----------|----------|
| 1 | **git** | 108 | 48.2% | ✅ | LOW |
| 2 | **automation** | 105 | 46.9% | ✅ | LOW |
| 3 | **workflow** | 102 | 45.5% | ✅ | LOW |
| 4 | **rag** | 98 | 43.8% | ✅ | LOW |
| 5 | **python** | 97 | 43.3% | ✅ | LOW |
| 6 | **rest** | 84 | 37.5% | ✅ | LOW |
| 7 | **react** | 69 | 30.8% | ✅ | LOW |
| 8 | **llm** | 67 | 29.9% | ✅ | LOW |
| 9 | **ci/cd** | 62 | 27.7% | ❌ | HIGH |
| 10 | **java** | 59 | 26.3% | ✅ | LOW |
| 11 | **aws** | 55 | 24.6% | ✅ | LOW |
| 12 | **javascript** | 51 | 22.8% | ✅ | LOW |
| 13 | **typescript** | 43 | 19.2% | ✅ | LOW |
| 14 | **rust** | 38 | 17.0% | ❌ | MED |
| 15 | **azure** | 38 | 17.0% | ❌ | MED |
| 16 | **docker** | 34 | 15.2% | ✅ | LOW |
| 17 | **gcp** | 31 | 13.8% | ❌ | MED |
| 18 | **kubernetes** | 25 | 11.2% | ❌ | MED |
| 19 | **node.js** | 25 | 11.2% | ❌ | MED |
| 20 | **vector** | 24 | 10.7% | ❌ | MED |
| 21 | **vue** | 23 | 10.3% | ❌ | MED |
| 22 | **next.js** | 22 | 9.8% | ✅ | LOW |
| 23 | **embedding** | 20 | 8.9% | ✅ | LOW |
| 24 | **angular** | 20 | 8.9% | ❌ | MED |
| 25 | **postgresql** | 19 | 8.5% | ✅ | LOW |
| 26 | **express** | 19 | 8.5% | ❌ | MED |
| 27 | **github** | 18 | 8.0% | ✅ | LOW |
| 28 | **terraform** | 17 | 7.6% | ❌ | MED |
| 29 | **email** | 16 | 7.1% | ✅ | LOW |
| 30 | **scoring** | 15 | 6.7% | ✅ | LOW |

## 🎯 High-Priority Gaps (demand >20%, Agung missing)
- **ci/cd** — 62 JD (27.7%)

## 🟡 Medium Gaps (demand 10–20%, Agung missing)
- **rust** — 38 JD (17.0%)
- **azure** — 38 JD (17.0%)
- **gcp** — 31 JD (13.8%)
- **kubernetes** — 25 JD (11.2%)
- **node.js** — 25 JD (11.2%)
- **vector** — 24 JD (10.7%)
- **vue** — 23 JD (10.3%)

## 🔗 Top Co-occurrences (skill pairs)
- **git** → workflow(58), automation(52), python(52), rag(50), ci/cd(45)
- **automation** → workflow(63), python(55), rag(54), git(52), rest(36)
- **workflow** → automation(63), git(58), python(53), rag(50), llm(47)
- **rag** → automation(54), python(53), workflow(50), git(50), rest(43)
- **python** → automation(55), workflow(53), rag(53), git(52), llm(41)
- **rest** → git(44), react(44), rag(43), workflow(42), java(38)
- **react** → rest(44), git(39), typescript(38), java(37), javascript(36)
- **llm** → workflow(47), python(41), rag(40), git(35), automation(33)
- **ci/cd** → git(45), rest(38), workflow(37), python(36), react(33)
- **java** → javascript(51), rest(38), react(37), workflow(31), python(30)
- **aws** → rag(33), python(31), ci/cd(28), git(28), gcp(27)
- **javascript** → java(51), react(36), rest(30), workflow(27), git(26)
- **typescript** → react(38), rest(30), git(24), ci/cd(23), workflow(22)
- **rust** → git(27), rag(25), llm(20), workflow(17), automation(17)
- **azure** → aws(25), git(24), python(24), rag(23), ci/cd(22)

---
## 🧪 Metodologi
- **Sumber**: LinkedIn job search publik, filter *posted in the last 30 days* (`f_TPR=r2592000`).
- **Sampel**: JD yang lolos validasi teks (bukan halaman kosong/rate-limited); lihat angka *Jobs analyzed* di atas.
- **Demand**: hanya skill yang diekstrak dari teks JD (`required_skills` + `nice_to_have_skills`).
  Label `top_matches` **tidak** dihitung karena itu nama skill di portofolio Agung sendiri
  (hasil embedding match), bukan permintaan pasar. Menghitungnya membuat laporan mengukur CV dengan CV.
- **Kolom 'Agung Has'**: substring match terhadap `references/cv-master/USER_SKILLS.md` + baseline skill CS.
  Tanda ❌ berarti skill tidak tercatat sebagai terverifikasi di USER_SKILLS.md, bukan berarti belum pernah dipakai.