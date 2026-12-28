<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Quản Lý Chi Tiêu Cá Nhân</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --border: #e5e7eb;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --expense: #dc2626;
      --income: #16a34a;
      --danger-bg: #fee2e2;
      --danger-text: #b91c1c;
      --soft-bg: #f9fafb;
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
      max-width: 820px;
      margin: 24px auto;
      padding: 0 16px 40px;
      background: var(--bg);
      color: var(--text);
      line-height: 1.45;
    }

    .header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 16px;
    }

    h1 {
      font-size: 22px;
      margin: 0;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 16px;
    }

    .card {
      background: var(--card);
      padding: 14px 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
    }

    .card span {
      font-size: 13px;
      color: var(--muted);
      display: block;
    }

    .card strong {
      font-size: 20px;
      margin-top: 6px;
      display: block;
    }

    .panel {
      background: var(--card);
      padding: 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
      margin-bottom: 16px;
    }

    .panel-title {
      font-size: 15px;
      font-weight: 600;
      margin: 0 0 12px;
    }

    form.tx-form {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }

    .filters {
      display: grid;
      grid-template-columns: 180px 150px 1fr;
      gap: 10px;
      margin-bottom: 14px;
    }

    input, select, button {
      padding: 10px 12px;
      border: 1px solid #d1d5db;
      border-radius: 8px;
      font-size: 14px;
      background: #fff;
      color: var(--text);
    }

    input:focus, select:focus {
      outline: none;
      border-color: var(--primary);
    }

    button {
      background: var(--primary);
      color: #fff;
      border: none;
      cursor: pointer;
      font-weight: 600;
      transition: background 0.15s ease;
    }

    button:hover {
      background: var(--primary-hover);
    }

    button.secondary {
      background: #eef2ff;
      color: var(--primary);
      border: 1px solid #c7d2fe;
    }

    button.secondary:hover {
      background: #e0e7ff;
    }

    .full {
      grid-column: 1 / -1;
    }

    .category-summary {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 14px;
    }

    .cat-pill {
      background: var(--soft-bg);
      border: 1px solid var(--border);
      padding: 6px 10px;
      border-radius: 999px;
      font-size: 13px;
    }

    .tx-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 12px 0;
      border-bottom: 1px solid var(--border);
    }

    .tx-item:last-child {
      border-bottom: none;
    }

    .tx-meta {
      font-size: 12px;
      color: var(--muted);
      margin-top: 2px;
    }

    .tx-right {
      display: flex;
      align-items: center;
      gap: 8px;
      white-space: nowrap;
    }

    .expense {
      color: var(--expense);
      font-weight: 700;
    }

    .income {
      color: var(--income);
      font-weight: 700;
    }

    .del-btn {
      background: var(--danger-bg);
      color: var(--danger-text);
      padding: 6px 10px;
      font-size: 12px;
      border-radius: 6px;
    }

    .del-btn:hover {
      background: #fecaca;
    }

    .empty {
      text-align: center;
      color: var(--muted);
      padding: 20px 0;
      margin: 0;
    }

    @media (max-width: 640px) {
      .cards {
        grid-template-columns: 1fr;
      }
      form.tx-form, .filters {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="header">
    <h1>Quản Lý Chi Tiêu Cá Nhân</h1>
    <div class="toolbar">
      <button type="button" class="secondary" id="exportBtn">Xuất JSON</button>
      <button type="button" class="secondary" id="importBtn">Nhập JSON</button>
      <input type="file" id="importFile" accept=".json,application/json" hidden />
    </div>
  </div>

  <div class="cards">
    <div class="card">
      <span>Tổng thu (tháng chọn)</span>
      <strong id="totalIncome" class="income">0 đ</strong>
    </div>
    <div class="card">
      <span>Tổng chi (tháng chọn)</span>
      <strong id="totalExpense" class="expense">0 đ</strong>
    </div>
    <div class="card">
      <span>Số dư (tháng chọn)</span>
      <strong id="balance">0 đ</strong>
    </div>
  </div>

  <div class="panel">
    <p class="panel-title">Thêm giao dịch mới</p>
    <form class="tx-form" id="txForm">
      <select id="type" aria-label="Loại giao dịch">
        <option value="expense">Chi tiêu (-)</option>
        <option value="income">Thu nhập (+)</option>
      </select>
      <input type="number" id="amount" placeholder="Số tiền (VNĐ)" min="1" step="1" required />
      <select id="category" aria-label="Danh mục">
        <option value="Ăn uống">Ăn uống</option>
        <option value="Di chuyển">Di chuyển</option>
        <option value="Hóa đơn">Hóa đơn</option>
        <option value="Mua sắm">Mua sắm</option>
        <option value="Giải trí">Giải trí</option>
        <option value="Lương">Lương</option>
        <option value="Khác">Khác</option>
      </select>
      <input type="date" id="date" required />
      <input type="text" id="note" class="full" placeholder="Ghi chú ngắn (ví dụ: Cơm trưa, đổ xăng, tiền điện...)" />
      <button type="submit" class="full">Lưu giao dịch</button>
    </form>
  </div>

  <div class="panel">
    <p class="panel-title">Lịch sử giao dịch</p>
    <div class="filters">
      <input type="month" id="filterMonth" aria-label="Lọc theo tháng" />
      <select id="filterType" aria-label="Lọc theo loại">
        <option value="all">Tất cả loại</option>
        <option value="expense">Chỉ chi tiêu</option>
        <option value="income">Chỉ thu nhập</option>
      </select>
      <input type="search" id="searchInput" placeholder="Tìm theo danh mục hoặc ghi chú..." />
    </div>

    <div id="categorySummary" class="category-summary"></div>
    <div id="txList"></div>
  </div>

  <script>
    const STORAGE_KEY = "personal_expenses_v2";
    let transactions = loadTransactions();

    const form = document.getElementById("txForm");
    const txList = document.getElementById("txList");
    const categorySummary = document.getElementById("categorySummary");
    const filterMonth = document.getElementById("filterMonth");
    const filterType = document.getElementById("filterType");
    const searchInput = document.getElementById("searchInput");
    const exportBtn = document.getElementById("exportBtn");
    const importBtn = document.getElementById("importBtn");
    const importFile = document.getElementById("importFile");

    function getLocalDateString(date = new Date()) {
      const year = date.getFullYear();
      const month = String(date.getMonth() + 1).padStart(2, "0");
      const day = String(date.getDate()).padStart(2, "0");
      return `${year}-${month}-${day}`;
    }

    function getLocalMonthString(date = new Date()) {
      return getLocalDateString(date).slice(0, 7);
    }

    function loadTransactions() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        const parsed = raw ? JSON.parse(raw) : [];
        return Array.isArray(parsed) ? parsed : [];
      } catch {
        return [];
      }
    }

    function saveTransactions() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(transactions));
    }

    function formatVND(amount) {
      return new Intl.NumberFormat("vi-VN").format(Number(amount) || 0) + " đ";
    }

    function escapeHtml(text) {
      const div = document.createElement("div");
      div.textContent = text;
      return div.innerHTML;
    }

    function deleteTx(id) {
      transactions = transactions.filter((tx) => tx.id !== id);
      saveTransactions();
      render();
    }

    function getFilteredTransactions() {
      const monthVal = filterMonth.value;
      const typeVal = filterType.value;
      const query = searchInput.value.trim().toLowerCase();

      return transactions.filter((tx) => {
        const matchMonth = !monthVal || (tx.date && tx.date.startsWith(monthVal));
        const matchType = typeVal === "all" || tx.type === typeVal;
        const matchQuery =
          !query ||
          (tx.note && tx.note.toLowerCase().includes(query)) ||
          (tx.category && tx.category.toLowerCase().includes(query));

        return matchMonth && matchType && matchQuery;
      });
    }

    function renderSummary(items) {
      let income = 0;
      let expense = 0;
      const expenseByCategory = {};

      items.forEach((tx) => {
        const amt = Number(tx.amount) || 0;
        if (tx.type === "income") {
          income += amt;
        } else {
          expense += amt;
          expenseByCategory[tx.category] = (expenseByCategory[tx.category] || 0) + amt;
        }
      });

      const balance = income - expense;
      document.getElementById("totalIncome").textContent = formatVND(income);
      document.getElementById("totalExpense").textContent = formatVND(expense);

      const balanceEl = document.getElementById("balance");
      balanceEl.textContent = (balance < 0 ? "-" : "") + formatVND(Math.abs(balance));
      balanceEl.className = balance < 0 ? "expense" : "";

      const entries = Object.entries(expenseByCategory).sort((a, b) => b[1] - a[1]);
      if (entries.length === 0) {
        categorySummary.innerHTML = "";
        return;
      }

      categorySummary.innerHTML = entries
        .map(
          ([cat, sum]) =>
            `<span class="cat-pill">Chi <strong>${escapeHtml(cat)}</strong>: ${formatVND(sum)}</span>`
        )
        .join("");
    }

    function renderList(items) {
      if (items.length === 0) {
        txList.innerHTML = '<p class="empty">Không có giao dịch nào khớp với bộ lọc hiện tại.</p>';
        return;
      }

      const sorted = items.slice().sort((a, b) => {
        if (b.date !== a.date) return b.date.localeCompare(a.date);
        return String(b.id).localeCompare(String(a.id));
      });

      txList.innerHTML = sorted
        .map((tx) => {
          const isExpense = tx.type === "expense";
          const sign = isExpense ? "-" : "+";
          const cssClass = isExpense ? "expense" : "income";
          return `
            <div class="tx-item">
              <div>
                <strong>${escapeHtml(tx.category)}</strong>
                <div class="tx-meta">${escapeHtml(tx.date)} · ${escapeHtml(tx.note || "Không có ghi chú")}</div>
              </div>
              <div class="tx-right">
                <span class="${cssClass}">${sign}${formatVND(tx.amount)}</span>
                <button type="button" class="del-btn" onclick="deleteTx('${tx.id}')">Xóa</button>
              </div>
            </div>
          `;
        })
        .join("");
    }

    function render() {
      const filtered = getFilteredTransactions();
      renderSummary(filtered);
      renderList(filtered);
    }

    form.addEventListener("submit", (e) => {
      e.preventDefault();
      const type = document.getElementById("type").value;
      const amount = Number(document.getElementById("amount").value);
      const category = document.getElementById("category").value;
      const date = document.getElementById("date").value;
      const note = document.getElementById("note").value.trim();

      if (!Number.isFinite(amount) || amount <= 0 || !date) return;

      transactions.push({
        id: "tx_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
        type,
        amount,
        category,
        date,
        note
      });

      saveTransactions();
      document.getElementById("amount").value = "";
      document.getElementById("note").value = "";
      document.getElementById("date").value = getLocalDateString();

      if (filterMonth.value && !date.startsWith(filterMonth.value)) {
        filterMonth.value = date.slice(0, 7);
      }

      render();
    });

    exportBtn.addEventListener("click", () => {
      const blob = new Blob([JSON.stringify(transactions, null, 2)], {
        type: "application/json"
      });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `chi-tieu-${getLocalDateString()}.json`;
      a.click();
      URL.revokeObjectURL(url);
    });

    importBtn.addEventListener("click", () => {
      importFile.click();
    });

    importFile.addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (!Array.isArray(parsed)) {
            alert("File JSON không hợp lệ (cần là một mảng giao dịch).");
            return;
          }

          const cleaned = parsed
            .filter(
              (item) =>
                item &&
                (item.type === "expense" || item.type === "income") &&
                Number(item.amount) > 0 &&
                typeof item.date === "string"
            )
            .map((item, idx) => ({
              id: item.id ? String(item.id) : `tx_imp_${Date.now()}_${idx}`,
              type: item.type,
              amount: Number(item.amount),
              category: item.category ? String(item.category) : "Khác",
              date: item.date.slice(0, 10),
              note: item.note ? String(item.note) : ""
            }));

          transactions = cleaned;
          saveTransactions();
          render();
          alert(`Đã nhập ${cleaned.length} giao dịch.`);
        } catch {
          alert("Không thể đọc file JSON.");
        } finally {
          importFile.value = "";
        }
      };
      reader.readAsText(file);
    });

    filterMonth.addEventListener("change", render);
    filterType.addEventListener("change", render);
    searchInput.addEventListener("input", render);

    document.getElementById("date").value = getLocalDateString();
    filterMonth.value = getLocalMonthString();
    render();
  </script>
</body>
</html>
