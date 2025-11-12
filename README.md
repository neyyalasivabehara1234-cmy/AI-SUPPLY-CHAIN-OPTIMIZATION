# Supply Chain Optimization Dashboard

**Repository:** `supply-chain-optimization-dashboard`

This repo contains an end-to-end, runnable example project that demonstrates:
- data generation and validation
- exploratory data analysis (notebook)
- an optimization model (MILP) with LP relaxation + heuristic fallback
- a Streamlit dashboard to run scenarios and view KPIs
- unit tests and Dockerfile

## Quickstart (local)
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python src/data_loader.py --generate-sample
pytest -q
python scripts/solve_example.py --scenario base --out outputs/optimized_routes.csv
streamlit run src/dashboard_app.py
```

## Structure
See repository tree. Notebooks and scripts are lightweight and documented.

## Notes
This is a teaching/demo repository. For production, replace CBC solver with a commercial solver (Gurobi) for large-scale problems, and integrate real data feeds.
