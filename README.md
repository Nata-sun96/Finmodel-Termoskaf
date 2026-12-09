<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Финансовая модель производства термошкафов</title>

  <style>
    :root {
      --green-dark: #435548;
      --green: #708b67;
      --blue: #7896a5;
      --teal: #6f9c98;
      --orange: #c4874c;
      --terracotta: #b96852;
      --brown: #3b3028;
      --muted: #7d746b;
      --line: #e2d8c9;
      --background: #f7f1e8;
      --white: #fffdf8;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      background: var(--background);
      color: var(--brown);
      font-family: Inter, Segoe UI, Arial, sans-serif;
      line-height: 1.45;
    }

    .page {
      max-width: 1180px;
      margin: 0 auto;
      padding: 28px 20px 48px;
    }

    .hero {
      color: var(--white);
      background: linear-gradient(135deg, var(--green-dark), #6f8067);
      border-radius: 22px;
      padding: 30px 32px;
    }

    .eyebrow {
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: .12em;
      opacity: .78;
    }

    .hero h1 {
      margin: 8px 0 6px;
      font-size: clamp(27px, 4vw, 44px);
      line-height: 1.05;
    }

    .hero p {
      max-width: 760px;
      margin: 0;
      color: #f2eadc;
    }

    .section {
      margin-top: 22px;
    }

    .section h2 {
      margin: 0 0 12px;
      color: var(--green-dark);
      font-size: 20px;
    }

    .controls,
    .kpis,
    .grid-2,
    .grid-3 {
      display: grid;
      gap: 14px;
    }

    .controls {
      grid-template-columns: 1.1fr 1.1fr 1.1fr .9fr;
    }

    .kpis {
      grid-template-columns: repeat(4, 1fr);
    }

    .grid-2 {
      grid-template-columns: 1.35fr .85fr;
    }

    .grid-3 {
      grid-template-columns: repeat(3, 1fr);
    }

    .panel,
    .kpi {
      background: var(--white);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 17px;
      box-shadow: 0 5px 18px rgba(91, 64, 50, .05);
    }

    .panel h3 {
      margin: 0 0 12px;
      color: var(--green-dark);
      font-size: 14px;
    }

    .control label {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 9px;
      font-weight: 650;
      font-size: 13px;
    }

    .control output {
      color: var(--blue);
      font-variant-numeric: tabular-nums;
    }

    .control input[type="range"] {
      width: 100%;
      accent-color: var(--blue);
    }

    .control select {
      width: 100%;
      padding: 10px;
      border: 1px solid var(--line);
      border-radius: 9px;
      background: var(--white);
      color: var(--brown);
      font: inherit;
    }

    .hint {
      margin-top: 6px;
      color: var(--muted);
      font-size: 11px;
    }

    .kpi .label {
      margin-bottom: 6px;
      color: var(--muted);
      font-size: 12px;
    }

    .kpi .value {
      color: var(--green-dark);
      font-size: 24px;
      font-weight: 750;
      font-variant-numeric: tabular-nums;
    }

    .kpi .sub {
      margin-top: 5px;
      color: var(--muted);
      font-size: 11px;
    }

    .good {
      color: var(--green) !important;
    }

    .bad {
      color: var(--terracotta) !important;
    }

    .chart-wrap {
      min-height: 270px;
    }

    .chart-wrap svg {
      display: block;
      width: 100%;
      height: 280px;
      overflow: visible;
    }

    .axis {
      stroke: #cbbca9;
      stroke-width: 1;
    }

    .gridline {
      stroke: #eee6db;
      stroke-width: 1;
    }

    .line-revenue {
      fill: none;
      stroke: var(--blue);
      stroke-width: 3;
    }

    .line-profit {
      fill: none;
      stroke: var(--green);
      stroke-width: 3;
    }

    .line-cash {
      fill: none;
      stroke: var(--teal);
      stroke-width: 3;
    }

    .legend {
      display: flex;
      flex-wrap: wrap;
      gap: 17px;
      margin-top: 5px;
      color: var(--muted);
      font-size: 12px;
    }

    .legend span {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .swatch {
      display: inline-block;
      width: 20px;
      height: 3px;
      border-radius: 10px;
    }

    .table-wrap {
      overflow-x: auto;
    }

    .table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    .table th,
    .table td {
      padding: 9px 8px;
      border-bottom: 1px solid var(--line);
      text-align: right;
      white-space: nowrap;
    }

    .table th:first-child,
    .table td:first-child {
      text-align: left;
    }

    .table th {
      color: var(--muted);
      font-size: 11px;
    }

    .table tr:last-child td {
      border-bottom: 0;
    }

    .table .total td {
      color: var(--green-dark);
      font-weight: 750;
    }

    .note {
      margin-top: 14px;
      padding: 12px 14px;
      border-left: 4px solid var(--teal);
      border-radius: 9px;
      background: #f1f5ef;
      color: #4e5b4a;
      font-size: 12px;
    }

    .foot {
      margin-top: 22px;
      color: var(--muted);
      font-size: 11px;
    }

    @media (max-width: 900px) {
      .controls {
        grid-template-columns: repeat(2, 1fr);
      }

      .kpis {
        grid-template-columns: repeat(2, 1fr);
      }

      .grid-2 {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 560px) {
      .page {
        padding: 15px 12px 32px;
      }

      .hero {
        padding: 23px 20px;
        border-radius: 17px;
      }

      .controls,
      .kpis,
      .grid-3 {
        grid-template-columns: 1fr;
      }

      .kpi .value {
        font-size: 21px;
      }
    }
  </style>
</head>

<body>
  <main class="page">
    <header class="hero">
      <div class="eyebrow">Портфолио · финансовое моделирование</div>
      <h1>Производство термошкафов</h1>
      <p>
        Интерактивная модель показывает, как объём производства,
        цена и структура затрат влияют на прибыльность,
        точку безубыточности, денежный поток и окупаемость проекта.
      </p>
    </header>

    <section class="section">
      <h2>Параметры сценария</h2>

      <div class="controls">
        <div class="panel control">
          <label for="volume">
            Производство, шт. в месяц
            <output id="volumeOut">30</output>
          </label>

          <input
            id="volume"
            type="range"
            min="0"
            max="54"
            step="1"
            value="30"
          >

          <div class="hint">
            До 6 линий по 3 шкафа в месяц.
          </div>
        </div>

        <div class="panel control">
          <label for="price">
            Цена, ₽ с НДС
            <output id="priceOut">100 000</output>
          </label>

          <input
            id="price"
            type="range"
            min="70000"
            max="160000"
            step="5000"
            value="100000"
          >

          <div class="hint">
            Базовое значение из финансовой модели.
          </div>
        </div>

        <div class="panel control">
          <label for="costPct">
            Себестоимость от выручки
            <output id="costOut">50%</output>
          </label>

          <input
            id="costPct"
            type="range"
            min="30"
            max="70"
            step="1"
            value="50"
          >

          <div class="hint">
            Закуп, доставка и ФОТ сборщиков.
          </div>
        </div>

        <div class="panel control">
          <label for="scenario">Сценарий</label>

          <select id="scenario">
            <option value="rent">Аренда цеха</option>
            <option value="buy">Покупка цеха</option>
          </select>

          <div class="hint" id="scenarioHint">
            Инвестиции: 634 тыс. ₽
          </div>
        </div>
      </div>
    </section>

    <section class="section">
      <h2>Ключевые показатели</h2>

      <div class="kpis" aria-live="polite">
        <div class="kpi">
          <div class="label">Выручка без НДС в месяц</div>
          <div class="value" id="revenueKpi">—</div>
          <div class="sub">при выбранном объёме</div>
        </div>

        <div class="kpi">
          <div class="label">Чистая прибыль в месяц</div>
          <div class="value" id="profitKpi">—</div>
          <div class="sub">после налога на прибыль</div>
        </div>

        <div class="kpi">
          <div class="label">Точка безубыточности</div>
          <div class="value" id="breakEvenKpi">—</div>
          <div class="sub">шкафов в месяц</div>
        </div>

        <div class="kpi">
          <div class="label">NPV за 3 года</div>
          <div class="value" id="npvKpi">—</div>
          <div class="sub" id="paybackSub">
            срок окупаемости: —
          </div>
        </div>
      </div>
    </section>

    <section class="section grid-2">
      <div class="panel">
        <h3>Динамика выручки и чистой прибыли</h3>

        <div class="chart-wrap">
          <svg
            id="profitChart"
            viewBox="0 0 760 280"
            role="img"
            aria-label="График выручки и чистой прибыли за 36 месяцев">
          </svg>
        </div>

        <div class="legend">
          <span>
            <i class="swatch" style="background:var(--blue)"></i>
            Выручка без НДС
          </span>

          <span>
            <i class="swatch" style="background:var(--green)"></i>
            Чистая прибыль
          </span>
        </div>
      </div>

      <div class="panel">
        <h3>Месячная экономика</h3>

        <div class="table-wrap">
          <table class="table">
            <tbody id="unitTable"></tbody>
          </table>
        </div>
      </div>
    </section>

    <section class="section grid-2">
      <div class="panel">
        <h3>Накопленный денежный поток</h3>

        <div class="chart-wrap">
          <svg
            id="cashChart"
            viewBox="0 0 760 280"
            role="img"
            aria-label="График накопленного денежного потока за 36 месяцев">
          </svg>
        </div>

        <div class="legend">
          <span>
            <i class="swatch" style="background:var(--teal)"></i>
            Накопленный денежный поток
          </span>

          <span>
            <i class="swatch" style="background:var(--orange)"></i>
            Нулевая отметка
          </span>
        </div>
      </div>

      <div class="panel">
        <h3>Сценарий и инвестиции</h3>

        <div class="table-wrap">
          <table class="table">
            <tbody id="scenarioTable"></tbody>
          </table>
        </div>

        <div class="note" id="decisionNote">—</div>
      </div>
    </section>

    <section class="section">
      <h2>Как читать модель</h2>

      <div class="grid-3">
        <div class="panel">
          <h3>1. Производство</h3>
          <p>
            Объём производства задаётся бегунком.
            Выручка считается по выбранному объёму и цене,
            затем из неё исключается НДС.
          </p>
        </div>

        <div class="panel">
          <h3>2. Прибыль</h3>
          <p>
            Переменная себестоимость зависит от выручки.
            Постоянные расходы зависят от сценария аренды
            или покупки цеха.
          </p>
        </div>

        <div class="panel">
          <h3>3. Инвестиции</h3>
          <p>
            Денежный поток учитывает стартовые инвестиции,
            налог на прибыль и дисконтирование со ставкой 20,2%.
          </p>
        </div>
      </div>
    </section>

    <div class="foot">
      Демонстрационная версия для портфолио.
      Логика страницы собрана по финансовой модели «Финмодель Термошкафы».
    </div>
  </main>

  <script>
    const VAT = 0.22;
    const TAX = 0.25;
    const DISCOUNT = 0.202;
    const STARTUP_MONTHS = 6;

    const scenarios = {
      rent: {
        name: "Аренда цеха",
        fixed: 551149.43,
        investment: 634000,
        propertyTax: 0
      },

      buy: {
        name: "Покупка цеха",
        fixed: 421149.43,
        investment: 14157000,
        propertyTax: 23595
      }
    };

    const $ = id => document.getElementById(id);

    const money = value =>
      new Intl.NumberFormat("ru-RU", {
        maximumFractionDigits: 0
      }).format(Math.round(value)) + " ₽";

    const shortMoney = value => {
      const absolute = Math.abs(value);
      const sign = value < 0 ? "−" : "";

      if (absolute >= 1000000) {
        return sign + (absolute / 1000000)
          .toFixed(1)
          .replace(".", ",") + " млн ₽";
      }

      if (absolute >= 1000) {
        return sign + Math.round(absolute / 1000) + " тыс. ₽";
      }

      return sign + Math.round(absolute) + " ₽";
    };

    const number = value =>
      new Intl.NumberFormat("ru-RU", {
        maximumFractionDigits: 0
      }).format(Math.round(value));

    function calculate() {
      const volume = Number($("volume").value);
      const price = Number($("price").value);
      const costPct = Number($("costPct").value) / 100;
      const scenario = scenarios[$("scenario").value];

      const priceWithoutVat = price / (1 + VAT);
      const revenue = volume * priceWithoutVat;
      const variableCosts = revenue * costPct;
      const grossProfit = revenue - variableCosts;

      const ebitda =
        grossProfit -
        scenario.fixed -
        scenario.propertyTax;

      const profitTax = Math.max(0, ebitda * TAX);
      const netProfit = ebitda - profitTax;

      const contributionPerUnit =
        priceWithoutVat * (1 - costPct);

      const breakEven = Math.ceil(
        (scenario.fixed + scenario.propertyTax) /
        Math.max(contributionPerUnit, 1)
      );

      const months = [];
      const cumulativeCash = [];

      let cash = -scenario.investment;
      let payback = null;

      for (let month = 1; month <= 36; month++) {
        const active = month > STARTUP_MONTHS;

        const monthlyRevenue = active ? revenue : 0;
        const monthlyVariableCosts = active ? variableCosts : 0;

        const monthlyEbitda =
          monthlyRevenue -
          monthlyVariableCosts -
          scenario.fixed -
          scenario.propertyTax;

        const monthlyTax = Math.max(0, monthlyEbitda * TAX);
        const monthlyProfit = monthlyEbitda - monthlyTax;

        const netCashFlow =
          monthlyProfit -
          (month === 1 ? scenario.investment : 0);

        cash += netCashFlow;

        if (payback === null && cash >= 0) {
          payback = month;
        }

        months.push({
          revenue: monthlyRevenue,
          profit: monthlyProfit,
          cash
        });

        cumulativeCash.push(cash);
      }

      const npv = months.reduce(
        (sum, month, index) =>
          sum +
          month.profit /
          Math.pow(1 + DISCOUNT, (index + 1) / 12),
        -scenario.investment
      );

      $("volumeOut").textContent = number(volume);
      $("priceOut").textContent = number(price);
      $("costOut").textContent = Math.round(costPct * 100) + "%";

      $("scenarioHint").textContent =
        "Инвестиции: " + shortMoney(scenario.investment);

      $("revenueKpi").textContent = money(revenue);

      $("profitKpi").textContent = money(netProfit);
      $("profitKpi").className =
        "value " + (netProfit >= 0 ? "good" : "bad");

      $("breakEvenKpi").textContent = number(breakEven);

      $("npvKpi").textContent = shortMoney(npv);
      $("npvKpi").className =
        "value " + (npv >= 0 ? "good" : "bad");

      $("paybackSub").textContent = payback
        ? "срок окупаемости: " + payback + " мес."
        : "за 36 мес. не окупается";

      $("unitTable").innerHTML = [
        ["Цена без НДС", money(priceWithoutVat)],
        ["Выручка без НДС", money(revenue)],
        ["Переменная себестоимость", money(variableCosts)],
        ["Валовая прибыль", money(grossProfit)],
        ["Постоянные расходы", money(scenario.fixed)],
        ["Налог на прибыль", money(profitTax)],
        ["Чистая прибыль", money(netProfit)]
      ]
        .map((row, index) =>
          `<tr class="${index === 6 ? "total" : ""}">
            <td>${row[0]}</td>
            <td>${row[1]}</td>
          </tr>`
        )
        .join("");

      $("scenarioTable").innerHTML = [
        ["Сценарий", scenario.name],
        ["Инвестиции", money(scenario.investment)],
        ["Постоянные расходы / мес.", money(scenario.fixed)],
        ["Маржинальный доход / шт.", money(contributionPerUnit)],
        ["NPV за 3 года", money(npv)],
        [
          "Срок окупаемости",
          payback ? payback + " мес." : "не достигнут"
        ]
      ]
        .map((row, index) =>
          `<tr class="${index === 4 ? "total" : ""}">
            <td>${row[0]}</td>
            <td>${row[1]}</td>
          </tr>`
        )
        .join("");

      $("decisionNote").textContent =
        netProfit >= 0
          ? "При выбранных параметрах модель даёт положительную чистую прибыль. Плановый объём " +
            number(volume) +
            " шт. " +
            (volume >= breakEven ? "выше" : "ниже") +
            " точки безубыточности " +
            number(breakEven) +
            " шт. в месяц."
          : "При выбранных параметрах чистая прибыль отрицательная. Для выхода в ноль нужно увеличить объём, повысить цену или снизить переменную себестоимость.";

      drawLineChart(
        $("profitChart"),
        months.map(item => item.revenue),
        months.map(item => item.profit)
      );

      drawCashChart($("cashChart"), cumulativeCash);
    }

    function pathFor(values, width, height, padding, min, max) {
      return values
        .map((value, index) => {
          const x =
            padding +
            (index / (values.length - 1)) *
            (width - 2 * padding);

          const y =
            height -
            padding -
            ((value - min) / (max - min || 1)) *
            (height - 2 * padding);

          return (index ? "L" : "M") +
            x.toFixed(1) +
            " " +
            y.toFixed(1);
        })
        .join(" ");
    }

    function baseChart(values) {
      const width = 760;
      const height = 280;
      const padding = 34;

      const min = Math.min(0, ...values);
      const max = Math.max(1, ...values);

      const lines = [0, .5, 1]
        .map(value => {
          const y =
            height -
            padding -
            value * (height - 2 * padding);

          return `
            <line
              class="gridline"
              x1="${padding}"
              y1="${y}"
              x2="${width - padding}"
              y2="${y}"
            />
          `;
        })
        .join("");

      return {
        width,
        height,
        padding,
        min,
        max,
        lines
      };
    }

    function chartLabels(chart) {
      return [0, 5, 10, 15, 20, 25, 30, 35]
        .map(month => `
          <text
            x="${chart.padding +
              month / 35 *
              (chart.width - 2 * chart.padding)}"
            y="${chart.height - 8}"
            text-anchor="middle"
            fill="#7d746b"
            font-size="11"
          >
            М${month + 1}
          </text>
        `)
        .join("");
    }

    function drawLineChart(svg, revenue, profit) {
      const chart = baseChart([...revenue, ...profit]);

      svg.innerHTML =
        chart.lines +
        `
          <line
            class="axis"
            x1="${chart.padding}"
            y1="${chart.height - chart.padding}"
            x2="${chart.width - chart.padding}"
            y2="${chart.height - chart.padding}"
          />

          ${chartLabels(chart)}

          <path
            class="line-revenue"
            d="${pathFor(
              revenue,
              chart.width,
              chart.height,
              chart.padding,
              chart.min,
              chart.max
            )}"
          />

          <path
            class="line-profit"
            d="${pathFor(
              profit,
              chart.width,
              chart.height,
              chart.padding,
              chart.min,
              chart.max
            )}"
          />
        `;
    }

    function drawCashChart(svg, values) {
      const chart = baseChart(values);

      const zero =
        chart.height -
        chart.padding -
        ((0 - chart.min) /
          (chart.max - chart.min || 1)) *
        (chart.height - 2 * chart.padding);

      svg.innerHTML =
        chart.lines +
        `
          <line
            x1="${chart.padding}"
            y1="${zero}"
            x2="${chart.width - chart.padding}"
            y2="${zero}"
            stroke="#c4874c"
            stroke-dasharray="5 4"
          />

          ${chartLabels(chart)}

          <path
            class="line-cash"
            d="${pathFor(
              values,
              chart.width,
              chart.height,
              chart.padding,
              chart.min,
              chart.max
            )}"
          />
        `;
    }

    ["volume", "price", "costPct"].forEach(id => {
      $(id).addEventListener("input", calculate);
    });

    $("scenario").addEventListener("change", calculate);

    calculate();
  </script>
</body>
</html>
