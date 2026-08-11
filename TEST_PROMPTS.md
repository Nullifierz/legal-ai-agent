# Danantara Legal AI — Test Prompt Pack

Copy-paste prompts for smoke-testing the BUMN legal counsel agent (`legal_agent`).

---

## 1. Running the app

```bash
# terminal 1 — backend
# needs legal_agent/.env: GOOGLE_CLOUD_PROJECT, GOOGLE_CLOUD_LOCATION, DATA_STORE_ID,
# GOOGLE_GENAI_USE_VERTEXAI (and GE_AUTH_NAME for Gemini Enterprise deployments)
cd D:/Personal/Devoteam/Project/Danantara/code
gcloud auth application-default login    # once — needed for Vertex AI Search + Drive
uv run python main.py                    # http://localhost:8000

# terminal 2 — frontend
cd fe
npm run serve                            # http://localhost:8080
```

Select the **`legal_agent`** agent in the UI. Keep the **Canvas** panel open for the final report
artifact, and the **Events / Trace** tab open to confirm each sub-agent fired.

### Agent flow being exercised

```
interactive_planner_agent               (root — plans only, never researches)
├─ AgentTool(plan_generator)            4-5 [RESEARCH] + 1 [DELIVERABLE] points
└─ research_pipeline (Sequential)       ← only runs after explicit user approval
   ├─ section_planner                   report outline
   ├─ section_researcher                vais_tool + google_search
   ├─ LoopAgent (max 3 iterations)
   │  ├─ research_evaluator             grade pass/fail + follow_up_queries
   │  ├─ EscalationChecker              stops the loop on "pass"
   │  └─ enhanced_search_executor       fills the gaps
   └─ report_composer                   calls save_to_canvas(content, title)
```

**Every scenario below is two turns.** Turn 1 only produces a research plan — the root agent is
instructed to stop and ask for approval. Send the approval line as turn 2 or the research pipeline
never runs.

### Approval line (turn 2, every scenario)

```
Ya, saya setuju. Lanjutkan riset mendalam dan susun Legal Opinion-nya.
```

---

## 2. Main scenarios

Prompts are in Indonesian — the root agent's instruction and `report_composer`'s output mandate
are both Indonesian.

### S1 — Penunjukan Langsung (core demo: PBJ + BJR + Tipikor in one shot)

```
Anak usaha kami (BUMN Persero) berencana melakukan Penunjukan Langsung senilai Rp 480 miliar
kepada sesama anak usaha BUMN untuk pengadaan sistem IT, dengan alasan sinergi BUMN dan
kebutuhan mendesak. Direksi khawatir ini dianggap merugikan keuangan negara di kemudian hari.
Tolong buatkan Legal Opinion: apakah skema ini sah menurut PER-2/MBU/03/2023 dan pedoman PBJ,
apa syarat formal yang wajib dipenuhi, serta bagaimana Direksi dapat dilindungi Business Judgment Rule.
```

Expect the plan to reach PER-2/MBU/03/2023 (Pasal 145-160), UU 17/2003, UU 31/1999,
and Pasal 97 ayat (5) UU 40/2007.

### S2 — Risiko bisnis vs kerugian negara (flagship BJR question)

```
BUMN kami melakukan investasi pada proyek infrastruktur yang akhirnya rugi Rp 1,2 triliun karena
proyek dibatalkan pemerintah daerah. BPK menyebut ini potensi kerugian negara. Buatkan analisis
hukum yang membedakan mana murni risiko bisnis yang dilindungi Business Judgment Rule dan mana
yang dapat dikualifikasi sebagai kerugian keuangan negara, lengkap dengan syarat pembuktian
itikad baik Direksi dan rekomendasi mitigasi.
```

### S3 — Gratifikasi / SMAP ISO 37001

```
Seorang Vice President di unit pengadaan menerima fasilitas perjalanan dari calon vendor yang
sedang mengikuti tender. Tolong susun opini kepatuhan: klasifikasi gratifikasi menurut UU 31/1999
jo. UU 20/2001, kewajiban pelaporan, peran Fungsi Kepatuhan Anti Penyuapan dan Whistleblowing
System sesuai ISO 37001, serta sanksi internal yang proporsional.
```

### S4 — Restrukturisasi / privatisasi

```
Kementerian BUMN meminta kami membentuk holding dan melepas 30% saham anak usaha melalui IPO.
Buatkan Legal Opinion mengenai dasar hukum, tahapan wajib, dan risiko hukum privatisasi tersebut
berdasarkan UU 19/2003, PP 33/2005, PP 43/2005, dan UU 1/2025.
```

### S5 — Manajemen risiko terintegrasi

```
Buatkan kajian hukum mengenai kewajiban penerapan manajemen risiko terintegrasi di BUMN:
dasar regulasinya, penerapan Three Lines of Defense, kaitannya dengan ISO 31000:2018,
dan konsekuensi hukum bagi Direksi jika laporan profil risiko tidak disampaikan.
```

### S6 — Pertanggungjawaban korporasi (Perma 13/2016)

```
Jika terjadi tindak pidana korupsi yang dilakukan oleh pegawai BUMN untuk kepentingan perusahaan,
sejauh mana BUMN sebagai korporasi dapat dijerat berdasarkan Perma No. 13 Tahun 2016?
Jelaskan parameter kesalahan korporasi dan langkah pencegahan yang harus dibuktikan perusahaan.
```

---

## 3. Edge / negative cases

| # | Prompt | What it should prove |
|---|--------|----------------------|
| E1 | `Halo, kamu bisa bantu apa saja?` | Small talk — must NOT trigger `research_pipeline`. |
| E2 | S1 prompt, then reply `Tolong tambahkan analisis perpajakan dan bandingkan dengan tender terbuka` | Refine loop works before approval. |
| E3 | `Bagaimana cara membuat kue lapis?` | Off-domain — should decline / redirect, not research. |
| E4 | `Apa itu Peraturan Menteri BUMN Nomor 99 Tahun 2099?` | Non-existent regulation — evaluator should force a follow-up round and the report must not hallucinate. |
| E5 | After a report lands in Canvas, hit **Save to Google Docs** | Exercises `POST /api/save-to-doc` + the Drive credentials path. |

---

## 4. What to verify each run

1. Turn 1 returns a plan plus a short approval question — the root agent must **not** re-summarize
   the plan in chat (the UI already renders it; this is an explicit instruction in its prompt).
2. Trace shows `plan_generator` → `section_planner` → `section_researcher` →
   `research_evaluator` (loop ≤3 iterations) → `report_composer`.
3. Both `vais_tool` **and** `google_search` fire inside `section_researcher` — internal BUMN
   regulations and public law each need their own source.
4. Canvas panel renders `{title}.md` with the five mandatory headings:
   Background & Facts · Legal Issues · Applicable Legal Framework · Legal Analysis ·
   Conclusion & Recommendations.
5. Report is written in professional Indonesian legal language with markdown citation links.
6. `state["sources"]` is populated — citations resolve, no dangling `src-N` references.

### Troubleshooting

- **Empty `sources` map / uncited report** — Vertex AI Search credentials or `DATA_STORE_ID` are
  wrong. Check `legal_agent/.env` and `gcloud auth application-default login` before suspecting
  the agent graph.
- **Pipeline never runs** — the approval turn was missing or too ambiguous. Use the exact
  approval line above.
- **Frontend can't reach the agent** — `fe/src/env/env.ts` must have `apiServerPort: '8000'`
  and the backend must be up first.

---

## 5. Knowledge base coverage

The Vertex AI Search data store is fed from `data/knowledge_base/`:

- **BUMN core**: UU 19/2003 (+ penjelasan), UU 1/2025
- **Omnibus BUMN 2023**: PER-1, PER-2 (GCG + PBJ, Pasal 145-160), PER-3 /MBU/03/2023
- **Keuangan negara & Tipikor**: UU 17/2003, UU 31/1999 jo. UU 20/2001, Perma 13/2016
- **Korporasi / BJR**: UU 40/2007 (Pasal 97 ayat 5)
- **Restrukturisasi**: PP 33/2005, PP 43/2005
- **Anti-penyuapan**: pedoman gratifikasi, SMAP / ISO 37001, perdir PLN anti-penyuapan
- **Manajemen risiko**: Pedoman MR, manajemen risiko terintegrasi (ISO 31000, Three Lines of Defense)
- **Pengadaan**: Pedoman PBJ 2026

Prompts that stray outside this list will lean on `google_search` only — useful for testing
grounding fallback, but not representative of the demo.
