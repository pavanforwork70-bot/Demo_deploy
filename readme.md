# Deploy Demo — Local Sandbox (SWYNEX Cloud Computing Internship — Task 02)

## 1. Project Overview
This project completes **Task 02 (Deploy demo)** by taking the validated baseline from Task 01 (`working-output.json` / `practice-data.csv`) and running a **local sandbox web server** at `http://127.0.0.1:8000` with **zero public secrets**.

---

## 2. How Task 2 Builds on Task 1
1. **Task 1 Baseline:** Loads `working-output.json` (24 records: `preview` = 13 records / 60,594 requests / 102 GB; `local` = 11 records / 51,163 requests / 62 GB). If Task 1's output file is absent, `demo_server.py` reconstructs the baseline directly from `practice-data.csv`.
2. **Sandbox Deployment:** Uses Python's built-in `http.server` on `127.0.0.1:8000` (localhost only, never exposed to public internet) to serve both:
   - `/` — Live HTML status dashboard
   - `/api/status` — JSON deployment & validation summary
3. **No Public Secrets Policy:** No passwords, API keys, tokens, or personal information are stored in any file. Any input containing secret keys (`password`, `api_key`, `secret`, `token`, `private_key`) is automatically rejected.

---

## 3. Input Schema & Assumptions
Per `data-dictionary.csv`, all 24 records use 5 fictional practice fields:
- `component`: `network`, `compute`, or `storage`
- `environment`: `local` or `preview`
- `requests`: integer `>= 0`
- `storage_gb`: integer `> 0`
- `unit_cost`: integer `> 0`

### Assumptions & Constraints
- Missing or blank fields are **never** silently replaced with `0`.
- Hardcoded secret keys are strictly forbidden.
- Sandbox runs locally (`127.0.0.1:8000`) with zero external cloud credentials.

---

## 4. Original-to-Output Workflow (How to Reproduce)
Put `demo_server.py` and `practice-data.csv` in the same folder, then run:
```bash
python demo_server.py
```
Then open **`http://127.0.0.1:8000`** in your browser (or **`http://127.0.0.1:8000/api/status`** for JSON). Press `Ctrl + C` in the terminal to stop the server.

To run validation only without starting the web server:
```bash
python demo_server.py --validate-only
```

---

## 5. Validation Evidence (`validation-template.csv`)

| Test ID | Test Case | Expected Result | Observed Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **T01** | Normal input | Baseline loads cleanly with zero public secrets; sandbox demo serves HTTP 200. | Loaded 24-record baseline with no public secrets (`preview`: 13, `local`: 11). | **PASS** |
| **T02** | Missing or empty input *(synthetic)* | Blank `requests`/`unit_cost` rejected without defaulting to `0`. | Rejected synthetic missing-input payload (`requests=''`, `unit_cost=''`). | **PASS** |
| **T03** | Constraint violation *(synthetic)* | Hardcoded secret (`api_key`) or disallowed `environment='prod'` blocked. | Blocked synthetic secret/constraint payload (`api_key` detected). | **PASS** |

---

## 6. Limitations
- **Local-only sandbox:** Bound to `127.0.0.1:8000` on the local machine; not deployed to a public cloud URL.
- **Simulated data:** Uses fictional practice metrics from `practice-data.csv` with no real cloud billing or database persistence.
