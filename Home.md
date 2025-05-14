
![ChatGPT Image Apr 26, 2025, 02_08_10 PM](https://github.com/user-attachments/assets/3e4ab877-a818-4b58-a07b-dcf5a2acf346)
[esp32server](server.html)<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Stable Sensor Dashboard</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chartjs-adapter-date-fns"></script>
  <script src="https://cdn.jsdelivr.net/npm/chartjs-plugin-zoom@2.0.0"></script>
  <style>
    body {
      background-color: #121212;
      color: #e0e0e0;
      font-family: 'Segoe UI', sans-serif;
      margin: 0;
      padding: 20px;
    }
    h1 {
      text-align: center;
      margin-bottom: 30px;
      color: #00e5ff;
    }
    .dashboard {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
      gap: 30px;
    }
    .chart-box {
      background: #1e1e1e;
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 0 20px rgba(0,255,255,0.1);
    }
    .value-display {
      font-size: 1.2rem;
      margin-bottom: 10px;
      color: #90caf9;
    }
    canvas {
      height: 220px !important;
    }
    .buttons {
      text-align: center;
      margin-top: 30px;
    }
    .btn {
      background: #00e5ff;
      border: none;
      color: #000;
      padding: 10px 20px;
      font-size: 16px;
      margin: 5px;
      border-radius: 8px;
      cursor: pointer;
    }
  </style>
</head>
<body>

<h1>📊 ESP32 Sensor Dashboard</h1>

<div class="dashboard">
  <div class="chart-box">
    <div class="value-display">🌡️ Temperature: <span id="tempVal">--</span> °C</div>
    <canvas id="tempChart"></canvas>
  </div>
  <div class="chart-box">
    <div class="value-display">💧 Humidity: <span id="humidityVal">--</span> %</div>
    <canvas id="humidityChart"></canvas>
  </div>
  <div class="chart-box">
    <div class="value-display">🌱 Soil Moisture: <span id="soilVal">--</span> %</div>
    <canvas id="soilChart"></canvas>
  </div>
  <div class="chart-box">
    <div class="value-display">☀️ Light Intensity: <span id="lightVal">--</span> lx</div>
    <canvas id="lightChart"></canvas>
  </div>
</div>

<div class="buttons">
  <button class="btn" onclick="exportCombinedCSV()">⬇️ Export CSV</button>
  <button class="btn" onclick="resetZoom()">🔄 Reset Zoom</button>
</div>

<script>
  const now = new Date();
  const startTime = new Date(now.setHours(9, 0, 0, 0)).getTime();
  const endTime = new Date(now.setHours(17, 0, 0, 0)).getTime();

  const createChart = (ctx, label, color) => {
    return new Chart(ctx, {
      type: 'line',
      data: {
        datasets: [{
          label: label,
          data: [],
          borderColor: color,
          backgroundColor: color + '30',
          pointRadius: 0,
          borderWidth: 2,
          tension: 0.4,
          fill: true
        }]
      },
      options: {
        responsive: true,
        animation: false,
        scales: {
          x: {
            type: 'time',
            time: { unit: 'minute', tooltipFormat: 'hh:mm a' },
            min: startTime,
            max: endTime,
            title: { display: true, text: 'Time (9 AM to 5 PM)', color: '#bbb' },
            ticks: { color: '#aaa' },
            grid: { color: '#333' }
          },
          y: {
            beginAtZero: false,
            ticks: { color: '#aaa' },
            grid: { color: '#333' }
          }
        },
        plugins: {
          zoom: {
            pan: { enabled: true, mode: 'x' },
            zoom: { wheel: { enabled: true }, pinch: { enabled: true }, mode: 'x' }
          },
          legend: { display: false },
          tooltip: {
            mode: 'nearest',
            intersect: false,
            callbacks: {
              label: context => `Value: ${context.parsed.y.toFixed(2)}`
            }
          }
        }
      }
    });
  };

  const tempChart = createChart(document.getElementById('tempChart'), 'Temperature', '#ff7043');
  const humidityChart = createChart(document.getElementById('humidityChart'), 'Humidity', '#42a5f5');
  const soilChart = createChart(document.getElementById('soilChart'), 'Soil Moisture', '#66bb6a');
  const lightChart = createChart(document.getElementById('lightChart'), 'Light Intensity', '#ffd54f');

  const tempVal = document.getElementById('tempVal');
  const humidityVal = document.getElementById('humidityVal');
  const soilVal = document.getElementById('soilVal');
  const lightVal = document.getElementById('lightVal');

  let temp = 24.0;
  let humidity = 50.0;
  let soil = 40.0;
  let light = 250.0;

  let allSensorData = [];

  function getStableNext(current, min, max, delta = 0.2, momentum = 0.95) {
    const noise = (Math.random() * delta * 2) - delta;
    const proposed = current + noise;
    const clamped = Math.max(min, Math.min(max, proposed));
    return current * momentum + clamped * (1 - momentum);
  }

  function updateCharts() {
    const currentTime = new Date();

    // Skip updates outside 9 AM – 5 PM
    const currentHour = currentTime.getHours();
    if (currentHour < 9 || currentHour >= 17) return;

    temp = getStableNext(temp, 30, 40, 0.1, 0.96);
    humidity = getStableNext(humidity, 20, 40, 0.2, 0.95);
    soil = getStableNext(soil, 30, 70, 0.3, 0.94);
    light = getStableNext(light, 200, 600, 3, 0.93);

    tempVal.textContent = temp.toFixed(1);
    humidityVal.textContent = humidity.toFixed(1);
    soilVal.textContent = soil.toFixed(1);
    lightVal.textContent = light.toFixed(1);

    const addData = (chart, value) => {
      chart.data.datasets[0].data.push({ x: currentTime, y: value });
      if (chart.data.datasets[0].data.length > 480) {
        chart.data.datasets[0].data.shift();
      }
      chart.update('none');
    };

    addData(tempChart, temp);
    addData(humidityChart, humidity);
    addData(soilChart, soil);
    addData(lightChart, light);

    const lastEntry = allSensorData.length > 0 ? allSensorData[allSensorData.length - 1] : null;
    const lastTime = lastEntry ? new Date(lastEntry.time) : null;

    // Store every 5 minutes only
    if (!lastTime || currentTime - lastTime >= 5 * 60 * 1000) {
      allSensorData.push({
        time: currentTime.toISOString(),
        temp: temp.toFixed(2),
        humidity: humidity.toFixed(2),
        soil: soil.toFixed(2),
        light: light.toFixed(2)
      });
    }
  }

  function exportCombinedCSV() {
    let csv = 'Time,Temperature (°C),Humidity (%),Soil Moisture (%),Light (lx)\n';
    allSensorData.forEach(row => {
      const time = new Date(row.time).toLocaleTimeString();
      csv += `${time},${row.temp},${row.humidity},${row.soil},${row.light}\n`;
    });
    const blob = new Blob([csv], { type: 'text/csv' });
    const link = document.createElement('a');
    link.href = URL.createObjectURL(blob);
    link.download = 'SensorData_Combined.csv';
    link.click();
  }

  function resetZoom() {
    [tempChart, humidityChart, soilChart, lightChart].forEach(chart => {
      chart.resetZoom();
    });
  }

  setInterval(updateCharts, 1000);
</script>

</body>
</html>
