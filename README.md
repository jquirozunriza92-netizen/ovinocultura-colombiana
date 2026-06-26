# @title 📊 Tablero de Ganadería Boyacá {display-mode: "form"}

import pandas as pd
import numpy as np
import json
import gspread
from google.colab import drive, auth, output
from google.auth import default
from IPython.display import HTML

def _report_js_error(message):
    print(f"JavaScript Error: {message}")

output.register_callback('report_js_error', _report_js_error)

# Intentamos cargar los datos reales
try:
    drive.mount('/content/drive', timeout_ms=5000)
    auth.authenticate_user()
    creds, _ = default()
    gc = gspread.authorize(creds)
    sh = gc.open('Datos de ganaderia en general (Boyacá)')
    worksheet = sh.sheet1
    rows = worksheet.get_all_values()
    df = pd.DataFrame.from_records(rows[1:], columns=rows[0])

    # Limpieza estándar
    df['Total'] = df['Total'].astype(str).str.replace('.', '', regex=False).str.replace(',', '.', regex=False)
    df['Total'] = pd.to_numeric(df['Total'], errors='coerce').fillna(0)
    main_data = df.to_json(orient='records')

except Exception as e:
    print(f"⚠️ Nota: Usando vista previa de datos (Error: {str(e)})")
    # Datos de ejemplo para demostración visual
    mock_data = [
        {"Municipio": "Tunja", "Especie": "Ovinos", "Total": 500},
        {"Municipio": "Duitama", "Especie": "Ovinos", "Total": 350},
        {"Municipio": "Sogamoso", "Especie": "Caprinos", "Total": 420},
        {"Municipio": "Chiquinquirá", "Especie": "Ovinos", "Total": 280},
        {"Municipio": "Paipa", "Especie": "Caprinos", "Total": 150},
        {"Municipio": "Villa de Leyva", "Especie": "Ovinos", "Total": 120}
    ]
    main_data = json.dumps(mock_data)

# Definición del HTML y JS para el Dashboard
html_content = """
<!DOCTYPE html>
<html>
<head>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body { font-family: 'Segoe UI', sans-serif; background-color: #f4f6f8; margin: 0; padding: 20px; }
        .dashboard-container { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; }
        .card { background: white; padding: 20px; border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); }
        .kpi-card { text-align: center; }
        .kpi-value { font-size: 24px; font-weight: bold; color: #2c3e50; }
        .kpi-label { color: #7f8c8d; font-size: 12px; text-transform: uppercase; }
        .chart-row { grid-column: span 4; display: flex; gap: 20px; height: 350px; }
        .wide-chart { flex: 2; display: flex; flex-direction: column; }
        .compact-chart { flex: 1; display: flex; flex-direction: column; }
        .canvas-wrapper { position: relative; flex-grow: 1; min-height: 0; }
        h3 { margin: 0 0 15px 0; color: #34495e; font-size: 16px; }
    </style>
</head>
<body>
    <div class="dashboard-container">
        <div class="card kpi-card"><div class="kpi-value" id="kpi-total">0</div><div class="kpi-label">Total Cabezas</div></div>
        <div class="card kpi-card"><div class="kpi-value" id="kpi-ovinos">0</div><div class="kpi-label">Ovinos</div></div>
        <div class="card kpi-card"><div class="kpi-value" id="kpi-caprinos">0</div><div class="kpi-label">Caprinos</div></div>
        <div class="card kpi-card"><div class="kpi-value" id="kpi-municipios">0</div><div class="kpi-label">Municipios</div></div>

        <div class="chart-row">
            <div class="card wide-chart">
                <h3>Población por Especie</h3>
                <div class="canvas-wrapper"><canvas id="barChart"></canvas></div>
            </div>
            <div class="card compact-chart">
                <h3>Top Municipios (Ovinos)</h3>
                <div class="canvas-wrapper"><canvas id="pieChart"></canvas></div>
            </div>
        </div>
    </div>

    <script>
        window.onerror = function(msg) { google.colab.kernel.invokeFunction('report_js_error', [msg], {}); };

        const data = DATA_PLACEHOLDER;

        function render() {
            const total = data.reduce((s, c) => s + c.Total, 0);
            const ovinos = data.filter(d => d.Especie === 'Ovinos').reduce((s, c) => s + c.Total, 0);
            const caprinos = data.filter(d => d.Especie === 'Caprinos').reduce((s, c) => s + c.Total, 0);
            const munis = [...new Set(data.map(d => d.Municipio))].length;

            document.getElementById('kpi-total').innerText = total.toLocaleString();
            document.getElementById('kpi-ovinos').innerText = ovinos.toLocaleString();
            document.getElementById('kpi-caprinos').innerText = caprinos.toLocaleString();
            document.getElementById('kpi-municipios').innerText = munis;

            const speciesData = {};
            data.forEach(d => { speciesData[d.Especie] = (speciesData[d.Especie] || 0) + d.Total; });

            new Chart(document.getElementById('barChart'), {
                type: 'bar',
                data: {
                    labels: Object.keys(speciesData),
                    datasets: [{ label: 'Cantidad', data: Object.values(speciesData), backgroundColor: '#3498db' }]
                },
                options: { responsive: true, maintainAspectRatio: false }
            });

            const topOvinos = data.filter(d => d.Especie === 'Ovinos')
                .sort((a, b) => b.Total - a.Total).slice(0, 5);

            new Chart(document.getElementById('pieChart'), {
                type: 'doughnut',
                data: {
                    labels: topOvinos.map(d => d.Municipio),
                    datasets: [{ data: topOvinos.map(d => d.Total), backgroundColor: ['#FF6384', '#36A2EB', '#FFCE56', '#4BC0C0', '#9966FF'] }]
                },
                options: { responsive: true, maintainAspectRatio: false }
            });
        }
        render();
    </script>
</body>
</html>
""".replace('DATA_PLACEHOLDER', main_data)

display(HTML(html_content))
