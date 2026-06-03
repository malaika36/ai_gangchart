```mermaid
gantt
    title 🚀 AI Career Platform — 12 Week Build Plan
    dateFormat  YYYY-MM-DD
    todayMarker on

    section 🧠 Phase 1 · Core Brain (Wk 1–4)
    Scout Agent — Scraper & JSON output      :crit, p1a, 2024-01-01, 2w
    Audit Agent — Embeddings & RAG scoring   :crit, p1b, 2024-01-08, 2w
    Curriculum Agent — Syllabus JSON gen     :crit, p1c, 2024-01-15, 2w
    ✅ Milestone · CLI Sprint Working         :milestone, m1, 2024-01-21, 0d

    section 🗄️ Phase 2 · Database & State (Wk 4–7)
    PostgreSQL Schema — Users & sprints      :active, p2a, 2024-01-22, 1w
    Vector DB Setup — Pinecone or Qdrant     :active, p2b, 2024-01-29, 1w
    Dynamic Sprint Logic — Overwrite wk 3-12 :active, p2c, 2024-02-05, 1w
    ✅ Milestone · DB Schema Locked           :milestone, m2, 2024-02-11, 0d

    section 🌐 Phase 3 · Web App (Wk 7–10)
    Turborepo + Next.js Scaffold             :p3a, 2024-02-12, 1w
    Auth + CV Upload + Supabase              :p3b, 2024-02-19, 1w
    Sprint Dashboard UI — Minimalist         :p3c, 2024-02-26, 1w
    ✅ Milestone · MVP Live on Vercel         :milestone, m3, 2024-03-03, 0d

    section 🔁 Phase 4 · Autonomous Loop (Wk 10–12)
    Completed / Struggling UI Buttons        :p4a, 2024-03-04, 1w
    Recalibration Cron — Live re-sprint      :p4b, 2024-03-11, 1w
    ✅ Milestone · Full Autonomous Loop Live  :milestone, m4, 2024-03-17, 0d
```
