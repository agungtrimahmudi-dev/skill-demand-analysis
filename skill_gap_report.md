# Skill Gap Report — Industrial Demand vs Agung's Skills
*Generated: 2026-12-28 03:11 | Jobs analyzed: 312*

## 📊 Top 30 Demanded Skills
| Rank | Skill | Demand (#JD) | % of Jobs | Agung Has | Priority |
|------|-------|-------------|-----------|-----------|----------|
| 1 | **git** | 148 | 47.4% | ✅ | LOW |
| 2 | **automation** | 144 | 46.2% | ✅ | LOW |
| 3 | **workflow** | 142 | 45.5% | ✅ | LOW |
| 4 | **python** | 139 | 44.6% | ✅ | LOW |
| 5 | **rag** | 135 | 43.3% | ✅ | LOW |
| 6 | **rest** | 116 | 37.2% | ✅ | LOW |
| 7 | **react** | 98 | 31.4% | ✅ | LOW |
| 8 | **llm** | 95 | 30.4% | ✅ | LOW |
| 9 | **java** | 83 | 26.6% | ✅ | LOW |
| 10 | **ci/cd** | 83 | 26.6% | ❌ | HIGH |
| 11 | **aws** | 73 | 23.4% | ✅ | LOW |
| 12 | **javascript** | 71 | 22.8% | ✅ | LOW |
| 13 | **typescript** | 63 | 20.2% | ✅ | LOW |
| 14 | **rust** | 51 | 16.3% | ❌ | MED |
| 15 | **azure** | 51 | 16.3% | ❌ | MED |
| 16 | **docker** | 44 | 14.1% | ✅ | LOW |
| 17 | **gcp** | 42 | 13.5% | ❌ | MED |
| 18 | **node.js** | 38 | 12.2% | ❌ | MED |
| 19 | **next.js** | 36 | 11.5% | ✅ | LOW |
| 20 | **kubernetes** | 34 | 10.9% | ❌ | MED |
| 21 | **vue** | 33 | 10.6% | ❌ | MED |
| 22 | **vector** | 32 | 10.3% | ❌ | MED |
| 23 | **postgresql** | 28 | 9.0% | ✅ | LOW |
| 24 | **embedding** | 28 | 9.0% | ✅ | LOW |
| 25 | **angular** | 26 | 8.3% | ❌ | MED |
| 26 | **github** | 24 | 7.7% | ✅ | LOW |
| 27 | **email** | 24 | 7.7% | ✅ | LOW |
| 28 | **express** | 23 | 7.4% | ❌ | MED |
| 29 | **terraform** | 22 | 7.1% | ❌ | MED |
| 30 | **scoring** | 21 | 6.7% | ✅ | LOW |

## 🎯 High-Priority Gaps (demand >20%, Agung missing)
- **ci/cd** — 83 JD (26.6%)

## 🟡 Medium Gaps (demand 10–20%, Agung missing)
- **rust** — 51 JD (16.3%)
- **azure** — 51 JD (16.3%)
- **gcp** — 42 JD (13.5%)
- **node.js** — 38 JD (12.2%)
- **kubernetes** — 34 JD (10.9%)
- **vue** — 33 JD (10.6%)
- **vector** — 32 JD (10.3%)

## 🔗 Top Co-occurrences (skill pairs)
- **git** → workflow(80), python(73), automation(69), rag(66), rest(61)
- **automation** → workflow(86), python(77), rag(77), git(69), rest(48)
- **workflow** → automation(86), git(80), python(76), rag(70), llm(67)
- **python** → automation(77), workflow(76), rag(74), git(73), llm(61)
- **rag** → automation(77), python(74), workflow(70), git(66), rest(57)
- **rest** → react(63), git(61), workflow(58), rag(57), python(52)
- **react** → rest(63), typescript(57), git(55), java(53), javascript(50)
- **llm** → workflow(67), python(61), rag(57), automation(48), git(47)
- **java** → javascript(71), react(53), rest(52), python(42), workflow(42)
- **ci/cd** → git(56), workflow(51), rest(50), python(49), react(43)
- **aws** → python(44), rag(43), ci/cd(39), gcp(37), git(37)
- **javascript** → java(71), react(50), rest(42), workflow(37), git(37)
- **typescript** → react(57), rest(44), git(36), workflow(32), java(32)
- **rust** → git(35), rag(33), llm(27), python(26), workflow(23)
- **azure** → aws(33), python(33), git(32), rag(31), ci/cd(30)

---
## 🧪 Metodologi
- **Sumber**: LinkedIn job search publik, filter *posted in the last 30 days* (`f_TPR=r2592000`).
- **Sampel**: JD yang lolos validasi teks (bukan halaman kosong/rate-limited); lihat angka *Jobs analyzed* di atas.
- **Demand**: hanya skill yang diekstrak dari teks JD (`required_skills` + `nice_to_have_skills`).
  Label `top_matches` **tidak** dihitung karena itu nama skill di portofolio Agung sendiri
  (hasil embedding match), bukan permintaan pasar. Menghitungnya membuat laporan mengukur CV dengan CV.
- **Kolom 'Agung Has'**: substring match terhadap `references/cv-master/USER_SKILLS.md` + baseline skill CS.
  Tanda ❌ berarti skill tidak tercatat sebagai terverifikasi di USER_SKILLS.md, bukan berarti belum pernah dipakai.