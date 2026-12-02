<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Calculadora ROI: In-House vs. IT Staffing</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body class="bg-slate-950 text-slate-100 font-sans antialiased">
  <div class="max-w-6xl mx-auto px-4 py-8">
    <!-- Encabezado -->
    <div class="flex flex-col md:flex-row md:items-center md:justify-between border-b border-slate-800 pb-6 mb-8">
      <div>
        <span class="text-xs font-semibold uppercase tracking-wider text-emerald-400">Simulador Financiero B2B</span>
        <h1 class="text-2xl md:text-3xl font-bold mt-1">Costo Acumulado: Estructura Propia vs. IT Staffing</h1>
        <p class="text-slate-400 text-sm mt-1">Comparativa financiera bajo legislación laboral y fiscal mexicana (IMSS, INFONAVIT, ISN y LFT).</p>
      </div>
      <button onclick="window.print()" class="mt-4 md:mt-0 bg-slate-800 hover:bg-slate-700 text-sm font-medium px-4 py-2 rounded-lg border border-slate-700 transition">
        Exportar / Imprimir PDF
      </button>
    </div>

    <!-- KPIs Superiores -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
      <div class="bg-slate-900 border border-slate-800 rounded-xl p-5">
        <p class="text-xs text-slate-400 uppercase">Costo Total In-House</p>
        <p id="kpiInHouse" class="text-2xl font-bold text-rose-400 mt-1">$0</p>
        <p class="text-xs text-slate-500 mt-1">Incluye CapEx inicial, carga social (34%) y RH</p>
      </div>
      <div class="bg-slate-900 border border-slate-800 rounded-xl p-5">
        <p class="text-xs text-slate-400 uppercase">Costo Total Staffing</p>
        <p id="kpiStaffing" class="text-2xl font-bold text-sky-400 mt-1">$0</p>
        <p class="text-xs text-slate-500 mt-1">Tarifa todo incluido + renta de equipo (antes de IVA)</p>
      </div>
      <div class="bg-emerald-950/40 border border-emerald-800/60 rounded-xl p-5">
        <p class="text-xs text-emerald-300 uppercase font-semibold">Ahorro Neto Estimado</p>
        <p id="kpiAhorro" class="text-2xl font-bold text-emerald-400 mt-1">$0</p>
        <p id="kpiPorcentaje" class="text-xs text-emerald-300/80 mt-1">0% de reducción presupuestal</p>
      </div>
    </div>

    <!-- Panel Principal: Controles + Gráfica -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      <!-- Sliders -->
      <div class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-xl p-6 space-y-5">
        <h2 class="font-semibold text-base border-b border-slate-800 pb-3">Parámetros del Proyecto</h2>

        <div>
          <div class="flex justify-between text-sm mb-1">
            <label for="sueldos">Nómina Bruta TI (Mensual)</label>
            <span id="valSueldos" class="font-semibold text-sky-400">$425,000</span>
          </div>
          <input id="sueldos" type="range" min="150000" max="1000000" step="5000" value="425000" class="w-full accent-sky-400" />
        </div>

        <div>
          <div class="flex justify-between text-sm mb-1">
            <label for="markup">Markup / Fee Staffing (%)</label>
            <span id="valMarkup" class="font-semibold text-sky-400">45%</span>
          </div>
          <input id="markup" type="range" min="14" max="70" step="1" value="45" class="w-full accent-sky-400" />
          <p class="text-[11px] text-slate-500 mt-1">*Un esquema 100% REPSE suele ubicarse entre 42% y 55% sobre sueldo bruto (absorbiendo el 34% de carga IMSS/INFONAVIT/ISN).</p>
        </div>

        <div>
          <div class="flex justify-between text-sm mb-1">
            <label for="renta">Renta Mensual de Cómputo</label>
            <span id="valRenta" class="font-semibold text-sky-400">$12,996</span>
          </div>
          <input id="renta" type="range" min="0" max="40000" step="500" value="12996" class="w-full accent-sky-400" />
        </div>

        <div>
          <div class="flex justify-between text-sm mb-1">
            <label for="meses">Duración del Proyecto</label>
            <span id="valMeses" class="font-semibold text-sky-400">12 meses</span>
          </div>
          <input id="meses" type="range" min="3" max="24" step="1" value="12" class="w-full accent-sky-400" />
        </div>

        <div class="pt-2 border-t border-slate-800">
          <label class="flex items-start gap-2.5 cursor-pointer text-sm">
            <input id="liquidacion" type="checkbox" checked class="mt-1 accent-emerald-400" />
            <span class="text-slate-300">Incluir indemnización LFT (3 meses) al cierre del proyecto en esquema In-House</span>
          </label>
        </div>
      </div>

      <!-- Gráfica -->
      <div class="lg:col-span-8 bg-slate-900 border border-slate-800 rounded-xl p-6 flex flex-col justify-between">
        <div>
          <h2 class="font-semibold text-base mb-4">Proyección de Flujo Acumulado (MXN)</h2>
          <div class="relative h-80 w-full">
            <canvas id="roiChart"></canvas>
          </div>
        </div>
        <p class="text-xs text-slate-500 mt-4">
          *Modelo In-House considera $309,000 MXN de arranque (constitución + compra de equipos), 34% de carga patronal/provisiones y $192,120 MXN/mes de estructura administrativa de RH y operación.
        </p>
      </div>
    </div>
  </div>

  <script>
    const fmt = (n) => new Intl.NumberFormat('es-MX', { style: 'currency', currency: 'MXN', maximumFractionDigits: 0 }).format(n);

    const ctx = document.getElementById('roiChart').getContext('2d');
    const chart = new Chart(ctx, {
      type: 'line',
      data: {
        labels: [],
        datasets: [
          {
            label: 'Estructura Propia (In-House)',
            data: [],
            borderColor: '#fb7185',
            backgroundColor: 'rgba(251, 113, 133, 0.1)',
            borderWidth: 3,
            tension: 0.25,
            fill: false
          },
          {
            label: 'Agencia IT Staffing (REPSE)',
            data: [],
            borderColor: '#38bdf8',
            backgroundColor: 'rgba(56, 189, 248, 0.15)',
            borderWidth: 3,
            tension: 0.25,
            fill: true
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        plugins: {
          legend: { labels: { color: '#cbd5e1' } },
          tooltip: {
            callbacks: {
              label: (context) => `${context.dataset.label}: ${fmt(context.parsed.y)}`
            }
          }
        },
        scales: {
          x: { ticks: { color: '#94a3b8' }, grid: { color: '#1e293b' } },
          y: {
            ticks: {
              color: '#94a3b8',
              callback: (v) => '$' + (v / 1000000).toFixed(1) + 'M'
            },
            grid: { color: '#1e293b' }
          }
        }
      }
    });

    function update() {
      const sueldos = Number(document.getElementById('sueldos').value);
      const markup = Number(document.getElementById('markup').value);
      const renta = Number(document.getElementById('renta').value);
      const meses = Number(document.getElementById('meses').value);
      const conLiquidacion = document.getElementById('liquidacion').checked;

      document.getElementById('valSueldos').textContent = fmt(sueldos);
      document.getElementById('valMarkup').textContent = markup + '%';
      document.getElementById('valRenta').textContent = fmt(renta);
      document.getElementById('valMeses').textContent = meses + ' meses';

      const labels = [];
      const dataInHouse = [];
      const dataStaffing = [];

      const capexInicial = 309000;
      const overheadRH = 192120;
      const costoMensualInHouse = (sueldos * 1.34) + overheadRH;
      const costoMensualStaffing = (sueldos * (1 + markup / 100)) + renta;

      for (let t = 1; t <= meses; t++) {
        labels.push('Mes ' + t);
        let acumInHouse = capexInicial + (costoMensualInHouse * t);
        if (conLiquidacion && t === meses) {
          acumInHouse += sueldos * 3; // 3 meses de indemnización constitucional LFT
        }
        dataInHouse.push(acumInHouse);
        dataStaffing.push(costoMensualStaffing * t);
      }

      chart.data.labels = labels;
      chart.data.datasets[0].data = dataInHouse;
      chart.data.datasets[1].data = dataStaffing;
      chart.update();

      const totalIH = dataInHouse[dataInHouse.length - 1];
      const totalST = dataStaffing[dataStaffing.length - 1];
      const ahorro = totalIH - totalST;
      const pct = ((ahorro / totalIH) * 100).toFixed(1);

      document.getElementById('kpiInHouse').textContent = fmt(totalIH);
      document.getElementById('kpiStaffing').textContent = fmt(totalST);
      document.getElementById('kpiAhorro').textContent = fmt(ahorro);
      document.getElementById('kpiPorcentaje').textContent = `${pct}% de ahorro frente a nómina propia`;
    }

    ['sueldos', 'markup', 'renta', 'meses', 'liquidacion'].forEach(id => {
      document.getElementById(id).addEventListener('input', update);
    });
    update();
  </script>
</body>
</html>
