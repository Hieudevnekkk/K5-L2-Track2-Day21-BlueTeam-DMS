# Day 21 — DMS Annotation & Quality Lab Submission (`g01` / BlueTeam)

## Environment & Versions
- **Group:** `g01` (`BlueTeam`, `driver_id=drv-g01`)
- **CVAT:** `2.83.1`
- **Tooling:** `dms_lab 1.1.0`
- **Guideline:** `dms-lab-v1.1`
- **Manifest SHA-256 (`clips.csv`):** `68483fe04394`

## Commands Run
```bash
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input exports/overlap --out work/overlap_after
python -m dms_lab check --input work/overlap_after --out reports/overlap_after
python -m dms_lab compare --ref work/after --pred work/overlap_after --intersect --out qc/agreement.json
python -m dms_lab qc --form-template qc/qc_form.csv --manifest data/manifests
python -m dms_lab qc --input qc/qc_after.yaml --before qc/qc_before.yaml --out qc/qc_summary.json
```

## Team Contributions
| Member | Role | Assigned Clips / Tasks |
| :--- | :--- | :--- |
| Member 1 (`annotator-c1`) | Primary Annotator | `g01-c1` state track (480f) + `g01-c1` / `g01-c1r` landmarks (4 images) |
| Member 2 (`annotator-c2`) | Primary Annotator | `g01-c2` state track (480f, `simulated_gray`) + `g01-c2` / `g01-c2r` landmarks (4 images) |
| Member 3 (`annotator-c3`) | Primary Annotator | `g01-c3` state track (480f, `occlusion`) + `g01-c3` / `g01-c3r` landmarks (4 images) |
| `leejihoon-quant` (Member 4) | Overlap Annotator & QC Lead | `g01-c1-r2` overlap (state + landmark), `normalize`/`check`/`compare`/`qc`, XML & rule fixes, `review_log.csv`, `qc_form.csv`, `report.md` |

## Privacy & Media Compliance
- All `<owner>` and `<assignee>` PII tags were stripped from every `annotations.xml` inside `exports/{before,after,overlap}/`.
- No raw videos, PNG frames, or LaPa images are included in `submission/`.
