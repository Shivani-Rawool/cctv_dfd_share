# cctv_dfd — teammate quickstart

You received `cctv_dfd_share.zip`. This guide gets the trained
**DINOv2 + MLP deepfake detector** running on your laptop in ~15 minutes
end-to-end, with a polished React web UI for live demos.

The trained checkpoint (`results/checkpoints/local.pt`) is already bundled,
so no GPU and no training needed — just install + run.

---

## Prerequisites

- **Python 3.9+** (`python3 --version`)
- **Node 18+** and **npm** (`node --version`)
- **~6 GB free disk** (for `torch` + other ML deps in a virtualenv)
- **No GPU required** — CPU inference is ~1-1.5 s per image, fine for demos

On Debian/Ubuntu, install missing pieces:
```bash
sudo apt install python3 python3-venv python3-pip nodejs npm unzip
```

---

## 1. Extract

```bash
# Linux / macOS
unzip cctv_dfd_share.zip -d ~/
cd ~/cctv_dfd

# Windows: right-click the zip → Extract All → pick a folder, then `cd` into it
```

Confirm the trained model came through:

```bash
ls -lh results/checkpoints/local.pt
# expect: ~400 KB, dated when Aditya sent the archive
```

---

## 2. Backend setup (~5 min)

```bash
cd ~/cctv_dfd
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[api]"
```

First install downloads ~2 GB of wheels (`torch`, `transformers`, `opencv-python`,
`albumentations`, `fastapi`). Slow but only needs to happen once.

Sanity-check the import works:

```bash
python -c "from cctv_dfd.features import Backbone; print('ok')"
```

---

## 3. Frontend setup (~2 min)

In a **second terminal**:

```bash
cd ~/cctv_dfd/frontend
npm install
echo 'VITE_API_URL=http://localhost:8000' > .env
```

The `.env` line is essential — without it the React app defaults to a wrong
port and you'll see "Failed to fetch" errors.

---

## 4. Run it

**Terminal 1 — FastAPI backend on :8000**

```bash
cd ~/cctv_dfd
source .venv/bin/activate
uvicorn api.server:app --host 0.0.0.0 --port 8000
```

First start: ~30 s to load checkpoint + download DINOv2 weights (~85 MB,
cached after). Final line should be:
```
INFO: Uvicorn running on http://0.0.0.0:8000
```

**Terminal 2 — Vite frontend on :3000**

```bash
cd ~/cctv_dfd/frontend
npm run dev
```

Final line should be:
```
Local: http://localhost:3000/
```

---

## 5. Use it

Open **http://localhost:3000/** in your browser. Drag-drop any face image
(JPG/PNG, ideally a tight face crop). You should get:

- A **REAL** or **FAKE** verdict badge
- A confidence bar
- The processed image
- Backbone info + chain-of-custody hashes

Want test samples? Grab any image from:
- `~/cctv_dfd/reports/real_*.jpg` and `reports/fake_*.jpg` (4 included examples
  Aditya already pre-classified)

If Aditya also sent you `ffpp_test_samples.zip`, unzip it and use those —
they're held-out test images the model has never seen.

---

## Verifying it works (CLI without the UI)

If the browser is being weird, test the backend directly:

```bash
curl http://localhost:8000/health
# {"status":"ok","backbone":"dinov2-small",...}

# Upload one of the bundled test reports
curl -X POST http://localhost:8000/predict \
  -F "image=@reports/fake_0_explain.png"
# {"label":"FAKE","confidence":0.58...}
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `ModuleNotFoundError: No module named 'cctv_dfd'` | You forgot `source .venv/bin/activate` |
| `Address already in use :8000` | Another process is on 8000 — `lsof -i :8000`, kill it, or change port via `CCTV_DFD_PORT=8001 uvicorn ...` |
| `Failed to fetch` in the browser | The `.env` step in §3 was skipped. Check `cat frontend/.env`. Then **restart vite** (Ctrl+C, `npm run dev`) — env changes need a restart. |
| `vite: Permission denied` | `chmod -R +x frontend/node_modules/.bin/`, or `rm -rf frontend/node_modules && npm install` to reinstall fresh |
| First inference takes 30 s | Normal — backbone weights are downloading from HuggingFace. Cached after, subsequent requests are 1-1.5 s |
| `RuntimeError: Checkpoint not found` | The `.pt` file didn't extract correctly. Re-check `ls -lh results/checkpoints/local.pt` |

---

## What's in this folder

| Path | What |
|---|---|
| `src/cctv_dfd/` | the Python pipeline (data loader, DINOv2 wrapper, MLP head, training loop, eval) |
| `api/` | FastAPI inference server + minimal static UI |
| `frontend/` | Vite + React + Tailwind UI (the polished one) |
| `configs/` | YAML configs for backbone + training |
| `notebooks/` | the Colab notebooks used to train (informational only — you don't need to rerun) |
| `results/checkpoints/local.pt` | **the trained model**, ~400 KB |
| `results/metrics/local*.json` | training history + 5×2 stratified eval table |
| `reports/` | 4 sample input + attention overlay PNGs |

---

## What's NOT included

- `.venv/` — you build this locally with `pip install`
- `node_modules/` — you build this locally with `npm install`
- training data (10K face crops) — not needed for inference, only for retraining
- raw FF++ videos — too big, only on Colab

Questions, talk to Aditya. Full source + commits are also at
https://github.com/Aditya1404Sal/Deepfake-cctv if you'd rather `git clone`.
