# height_convertor
# it convertes the height  from cm to feet, viceversa


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Height Converter — Precision Measurement Tool</title>
  <style>
    :root {
      --bg-page: #f4f6f9;
      --bg-card: #ffffff;
      --bg-subtle: #f8fafc;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --primary-light: #eff6ff;
      --accent-success: #059669;
      --accent-success-bg: #ecfdf5;
      --accent-success-border: #a7f3d0;
      --accent-error: #dc2626;
      --accent-error-bg: #fef2f2;
      --accent-error-border: #fecaca;
      --text-main: #0f172a;
      --text-secondary: #475569;
      --text-muted: #94a3b8;
      --border: #e2e8f0;
      --shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.08), 0 4px 10px -2px rgba(15, 23, 42, 0.04);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      background-color: var(--bg-page);
      background-image: radial-gradient(#cbd5e1 1px, transparent 1px);
      background-size: 24px 24px;
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .app-container {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 16px;
      width: 100%;
      max-width: 460px;
      box-shadow: var(--shadow);
      overflow: hidden;
    }

    /* Top Accent Bar */
    .top-bar {
      height: 5px;
      background: linear-gradient(90deg, #2563eb, #0ea5e9, #10b981);
    }

    /* Header Section */
    .card-header {
      padding: 24px 28px 18px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-icon {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: var(--primary-light);
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 1.1rem;
    }

    .brand-text h1 {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--text-main);
      line-height: 1.2;
    }

    .brand-text p {
      font-size: 0.8rem;
      color: var(--text-secondary);
      margin-top: 2px;
    }

    .version-pill {
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--primary);
      background: var(--primary-light);
      padding: 4px 10px;
      border-radius: 999px;
    }

    /* Main Form Body */
    .card-body {
      padding: 24px 28px;
    }

    /* Segmented Mode Switcher */
    .mode-label {
      display: block;
      font-size: 0.82rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: var(--text-secondary);
      margin-bottom: 8px;
    }

    .segmented-control {
      display: grid;
      grid-template-columns: 1fr 1fr;
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 4px;
      margin-bottom: 22px;
    }

    .mode-btn {
      padding: 10px 12px;
      border: none;
      background: transparent;
      border-radius: 7px;
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-secondary);
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .mode-btn.active {
      background: var(--bg-card);
      color: var(--primary);
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.08);
    }

    /* Input Group */
    .input-group {
      margin-bottom: 20px;
    }

    .input-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
    }

    .input-header label {
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--text-main);
    }

    .unit-hint {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .input-wrapper {
      position: relative;
      display: flex;
      align-items: center;
    }

    input[type="number"] {
      width: 100%;
      padding: 13px 54px 13px 16px;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      font-size: 1.05rem;
      font-weight: 500;
      color: var(--text-main);
      background: var(--bg-card);
      transition: border-color 0.2s, box-shadow 0.2s;
      outline: none;
    }

    input[type="number"]:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.12);
    }

    .unit-tag {
      position: absolute;
      right: 14px;
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--text-secondary);
      background: var(--bg-subtle);
      padding: 4px 8px;
      border-radius: 6px;
      border: 1px solid var(--border);
      pointer-events: none;
    }

    /* Action Buttons */
    .actions {
      display: flex;
      gap: 10px;
    }

    .btn-primary {
      flex: 1;
      padding: 13px 18px;
      background: var(--primary);
      color: #ffffff;
      border: none;
      border-radius: 10px;
      font-size: 0.98rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s, transform 0.1s;
    }

    .btn-primary:hover {
      background: var(--primary-hover);
    }

    .btn-primary:active {
      transform: scale(0.99);
    }

    .btn-secondary {
      padding: 13px 16px;
      background: var(--bg-subtle);
      color: var(--text-secondary);
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 0.92rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
    }

    .btn-secondary:hover {
      background: #e2e8f0;
      color: var(--text-main);
    }

    /* Result Display Card */
    .result-panel {
      margin-top: 22px;
      padding: 18px;
      border-radius: 12px;
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      transition: all 0.25s ease;
    }

    .result-panel.success {
      background: var(--accent-success-bg);
      border-color: var(--accent-success-border);
    }

    .result-panel.error {
      background: var(--accent-error-bg);
      border-color: var(--accent-error-border);
    }

    .result-caption {
      font-size: 0.78rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.4px;
      color: var(--text-secondary);
      margin-bottom: 4px;
    }

    .result-panel.success .result-caption {
      color: var(--accent-success);
    }

    .result-panel.error .result-caption {
      color: var(--accent-error);
    }

    .result-value {
      font-size: 1.45rem;
      font-weight: 700;
      color: var(--text-main);
    }

    .result-panel.idle .result-value {
      font-size: 0.95rem;
      font-weight: 500;
      color: var(--text-muted);
    }

    .result-panel.error .result-value {
      font-size: 0.98rem;
      color: var(--accent-error);
    }

    /* Footer */
    .card-footer {
      padding: 14px 28px;
      background: var(--bg-subtle);
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.78rem;
      color: var(--text-secondary);
    }

    .formula-badge {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      background: #ffffff;
      padding: 3px 8px;
      border-radius: 5px;
      border: 1px solid var(--border);
      color: var(--text-main);
    }
  </style>
</head>
<body>

  <main class="app-container">
    <div class="top-bar"></div>

    <header class="card-header">
      <div class="brand">
        <div class="brand-icon" aria-hidden="true">↕</div>
        <div class="brand-text">
          <h1>Height Converter</h1>
          <p>Imperial &amp; Metric Unit Calculator</p>
        </div>
      </div>
      <span class="version-pill">C-Logic</span>
    </header>

    <section class="card-body">
      <span class="mode-label">Conversion Direction</span>
      <div class="segmented-control" role="tablist">
        <button type="button" class="mode-btn active" id="mode1Btn" data-choice="1">
          Feet → Centimeters
        </button>
        <button type="button" class="mode-btn" id="mode2Btn" data-choice="2">
          Centimeters → Feet
        </button>
      </div>

      <div class="input-group">
        <div class="input-header">
          <label id="inputLabel" for="heightInput">Height in Feet</label>
          <span class="unit-hint" id="exampleHint">Example: 6.0</span>
        </div>
        <div class="input-wrapper">
          <input type="number" id="heightInput" placeholder="0.00" step="any" autofocus>
          <span class="unit-tag" id="unitTag">ft</span>
        </div>
      </div>

      <div class="actions">
        <button type="button" class="btn-primary" id="convertBtn">Convert Height</button>
        <button type="button" class="btn-secondary" id="resetBtn">Reset</button>
      </div>

      <div class="result-panel idle" id="resultPanel" aria-live="polite">
        <div class="result-caption" id="resultCaption">Converted Output</div>
        <div class="result-value" id="resultValue">Enter a measurement above to calculate</div>
      </div>
    </section>

    <footer class="card-footer">
      <span>Standard Factor</span>
      <span class="formula-badge" id="formulaDisplay">1 ft = 30.48 cm</span>
    </footer>
  </main>

  <script>
    let currentChoice = 1;

    const mode1Btn = document.getElementById("mode1Btn");
    const mode2Btn = document.getElementById("mode2Btn");
    const inputLabel = document.getElementById("inputLabel");
    const exampleHint = document.getElementById("exampleHint");
    const heightInput = document.getElementById("heightInput");
    const unitTag = document.getElementById("unitTag");
    const formulaDisplay = document.getElementById("formulaDisplay");
    const convertBtn = document.getElementById("convertBtn");
    const resetBtn = document.getElementById("resetBtn");
    const resultPanel = document.getElementById("resultPanel");
    const resultCaption = document.getElementById("resultCaption");
    const resultValue = document.getElementById("resultValue");

    function setMode(choice) {
      currentChoice = choice;

      if (choice === 1) {
        mode1Btn.classList.add("active");
        mode2Btn.classList.remove("active");
        inputLabel.textContent = "Height in Feet";
        exampleHint.textContent = "Example: 6.0";
        unitTag.textContent = "ft";
        formulaDisplay.textContent = "1 ft = 30.48 cm";
      } else {
        mode2Btn.classList.add("active");
        mode1Btn.classList.remove("active");
        inputLabel.textContent = "Height in Centimeters";
        exampleHint.textContent = "Example: 182.88";
        unitTag.textContent = "cm";
        formulaDisplay.textContent = "1 cm = 1 / 30.48 ft";
      }

      heightInput.focus();
      if (heightInput.value.trim() !== "") {
        calculateHeight();
      }
    }

    function calculateHeight() {
      const raw = heightInput.value.trim();
      const val = parseFloat(raw);

      resultPanel.classList.remove("idle", "success", "error");

      if (raw === "" || isNaN(val) || val < 0) {
        resultPanel.classList.add("error");
        resultCaption.textContent = "Invalid Input";
        resultValue.textContent = "Please enter a valid positive number.";
        return;
      }

      resultPanel.classList.add("success");

      if (currentChoice === 1) {
        const cm = val * 30.48;
        resultCaption.textContent = `${val} ft equals`;
        resultValue.textContent = `${cm.toFixed(2)} cm`;
      } else {
        const feet = val / 30.48;
        resultCaption.textContent = `${val} cm equals`;
        resultValue.textContent = `${feet.toFixed(2)} ft`;
      }
    }

    mode1Btn.addEventListener("click", () => setMode(1));
    mode2Btn.addEventListener("click", () => setMode(2));
    convertBtn.addEventListener("click", calculateHeight);

    heightInput.addEventListener("keydown", (e) => {
      if (e.key === "Enter") {
        calculateHeight();
      }
    });

    resetBtn.addEventListener("click", () => {
      heightInput.value = "";
      resultPanel.className = "result-panel idle";
      resultCaption.textContent = "Converted Output";
      resultValue.textContent = "Enter a measurement above to calculate";
      heightInput.focus();
    });
  </script>

</body>
</html>
