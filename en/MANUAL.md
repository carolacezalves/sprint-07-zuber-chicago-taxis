# Execution guide — Zuber

1. From the repository root, install the dependencies with `python -m pip install -r requirements.txt`.
2. Obtain the three exercise exports from an authorised source. Place them in `data/` as `zuber_viagens_por_empresa.csv` (companies), `zuber_viagens_por_destino.csv` (destinations) and `zuber_viagens_por_clima.csv` (trips and weather).
3. Open the [notebook](notebooks/sprint_07_zuber.ipynb) in VS Code or Jupyter and run all cells.

The analysis runs against the exports. The reference SQL queries require access to the exercise’s PostgreSQL database. To run the optional weather audit, save the original hourly table as `data/weather_chicago_2017.html`.
