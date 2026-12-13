<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>รายการการยืม (Borrow)</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --error-bg: #fef2f2;
      --error-border: #fecaca;
      --error-text: #991b1b;
      --ok-bg: #ecfdf5;
      --ok-text: #065f46;
      --warn-bg: #fffbeb;
      --warn-text: #92400e;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 16px;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans Thai", sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    .container {
      max-width: 1024px;
      margin: 0 auto;
    }

    .header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 16px;
    }

    .header h1 {
      margin: 0;
      font-size: 1.35rem;
      font-weight: 700;
    }

    .controls {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .status-meta {
      font-size: 0.875rem;
      color: var(--muted);
    }

    button {
      appearance: none;
      border: 1px solid var(--primary);
      background-color: var(--primary);
      color: #ffffff;
      font-size: 0.875rem;
      font-weight: 600;
      padding: 8px 14px;
      border-radius: 8px;
      cursor: pointer;
      transition: background-color 0.15s ease, opacity 0.15s ease;
    }

    button:hover:not(:disabled) {
      background-color: var(--primary-hover);
    }

    button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    /* [เพิ่มใหม่] สไตล์สำหรับฟอร์มเพิ่มรายการยืม */
    .form-card {
      background-color: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.05);
      padding: 14px 16px;
      margin-bottom: 16px;
    }

    .borrow-form {
      display: grid;
      grid-template-columns: 1fr 1fr auto;
      gap: 12px;
      align-items: start;
    }

    .field-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .field-group label {
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--text);
    }

    .field-group input {
      width: 100%;
      padding: 8px 12px;
      font-size: 0.9rem;
      color: var(--text);
      background-color: #ffffff;
      border: 1px solid var(--border);
      border-radius: 8px;
      outline: none;
      transition: border-color 0.15s ease;
    }

    .field-group input:focus {
      border-color: var(--primary);
    }

    .field-group input.is-invalid {
      border-color: #dc2626;
    }

    .field-error {
      display: none;
      font-size: 0.78rem;
      color: var(--error-text);
      margin-top: 2px;
    }

    .field-error.is-visible {
      display: block;
    }

    .form-submit-wrap {
      padding-top: 24px;
    }

    @media (max-width: 640px) {
      .borrow-form {
        grid-template-columns: 1fr;
      }

      .form-submit-wrap {
        padding-top: 0;
      }

      .form-submit-wrap button {
        width: 100%;
      }
    }

    /* แผงแสดง Error บนหน้าจอ */
    .error-panel {
      display: none;
      background-color: var(--error-bg);
      border: 1px solid var(--error-border);
      color: var(--error-text);
      border-radius: 10px;
      padding: 12px 16px;
      margin-bottom: 16px;
      font-size: 0.9rem;
    }

    .error-panel.is-visible {
      display: block;
    }

    .error-title {
      font-weight: 700;
      margin-bottom: 4px;
    }

    .error-detail {
      white-space: pre-wrap;
      word-break: break-word;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.82rem;
    }

    .card {
      background-color: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.05);
      overflow: hidden;
    }

    /* ป้องกันตารางล้นจอ iPad และหน้าจอขนาดกลาง */
    .table-wrap {
      width: 100%;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
    }

    table {
      width: 100%;
      max-width: 100%;
      border-collapse: collapse;
      table-layout: fixed;
      font-size: 0.875rem;
    }

    th, td {
      padding: 10px 10px;
      border-bottom: 1px solid var(--border);
      text-align: left;
      vertical-align: top;
      overflow-wrap: anywhere;
      word-break: break-word;
    }

    th {
      background-color: #f8fafc;
      color: var(--muted);
      font-weight: 600;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.02em;
    }

    /* สัดส่วนคอลัมน์ให้พอดีกับหน้าจอ iPad (768px - 1024px) โดยไม่ล้น */
    th:nth-child(1), td:nth-child(1) { width: 9%; }
    th:nth-child(2), td:nth-child(2) { width: 25%; }
    th:nth-child(3), td:nth-child(3) { width: 22%; }
    th:nth-child(4), td:nth-child(4) { width: 16%; }
    th:nth-child(5), td:nth-child(5) { width: 28%; }

    tbody tr:last-child td {
      border-bottom: none;
    }

    tbody tr:hover {
      background-color: #f8fafc;
    }

    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      background-color: var(--warn-bg);
      color: var(--warn-text);
    }

    .badge.returned,
    .badge.completed,
    .badge.closed {
      background-color: var(--ok-bg);
      color: var(--ok-text);
    }

    .empty-row {
      text-align: center;
      color: var(--muted);
      padding: 28px 12px;
    }

    @media (max-width: 640px) {
      body {
        padding: 10px;
      }

      th, td {
        padding: 8px 6px;
        font-size: 0.8rem;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>รายการการยืม (borrow)</h1>
      <div class="controls">
        <span id="countLabel" class="status-meta">กำลังโหลด...</span>
        <button id="refreshBtn" type="button">รีเฟรชข้อมูล</button>
      </div>
    </div>

    <!-- [เพิ่มใหม่] ฟอร์มกรอกของที่ยืมและผู้ยืม -->
    <div class="form-card">
      <form id="borrowForm" class="borrow-form" novalidate>
        <div class="field-group">
          <label for="itemInput">ของที่ยืม (item)</label>
          <input id="itemInput" name="item" type="text" placeholder="เช่น โน้ตบุ๊ก, โปรเจกเตอร์" autocomplete="off" />
          <span id="itemError" class="field-error" role="alert"></span>
        </div>

        <div class="field-group">
          <label for="borrowerInput">ผู้ยืม (borrower)</label>
          <input id="borrowerInput" name="borrower" type="text" placeholder="เช่น สมชาย ใจดี" autocomplete="off" />
          <span id="borrowerError" class="field-error" role="alert"></span>
        </div>

        <div class="form-submit-wrap">
          <button id="submitBtn" type="submit">บันทึก</button>
        </div>
      </form>
    </div>

    <div id="errorPanel" class="error-panel" role="alert" aria-live="assertive">
      <div class="error-title">เกิดข้อผิดพลาดในการโหลดข้อมูล</div>
      <div id="errorDetail" class="error-detail"></div>
    </div>

    <div class="card">
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>id</th>
              <th>item</th>
              <th>borrower</th>
              <th>status</th>
              <th>created_at</th>
            </tr>
          </thead>
          <tbody id="borrowTbody">
            <tr>
              <td colspan="5" class="empty-row">กำลังดึงข้อมูลจากฐานข้อมูล...</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>

  <script>
    const SUPABASE_REST_URL = "https://sjaucobgjrkqerxwrdxw.supabase.co/rest/v1/";
    const SUPABASE_API_KEY = "sb_publishable_rb48KF125Tc9yu9RQytv5g_SN2svsmZ";
    const TABLE_NAME = "borrow";

    const tbodyEl = document.getElementById("borrowTbody");
    const errorPanelEl = document.getElementById("errorPanel");
    const errorDetailEl = document.getElementById("errorDetail");
    const countLabelEl = document.getElementById("countLabel");
    const refreshBtnEl = document.getElementById("refreshBtn");

    // [เพิ่มใหม่] อ้างอิง element ของฟอร์มเพิ่มรายการ
    const borrowFormEl = document.getElementById("borrowForm");
    const itemInputEl = document.getElementById("itemInput");
    const borrowerInputEl = document.getElementById("borrowerInput");
    const itemErrorEl = document.getElementById("itemError");
    const borrowerErrorEl = document.getElementById("borrowerError");
    const submitBtnEl = document.getElementById("submitBtn");

    function showError(message) {
      errorDetailEl.textContent = message;
      errorPanelEl.classList.add("is-visible");
    }

    function clearError() {
      errorDetailEl.textContent = "";
      errorPanelEl.classList.remove("is-visible");
    }

    // [เพิ่มใหม่] ฟังก์ชันตรวจสอบความถูกต้องและแสดงข้อความเตือนใต้ช่อง
    function setFieldError(inputEl, errorEl, message) {
      if (message) {
        inputEl.classList.add("is-invalid");
        errorEl.textContent = message;
        errorEl.classList.add("is-visible");
      } else {
        inputEl.classList.remove("is-invalid");
        errorEl.textContent = "";
        errorEl.classList.remove("is-visible");
      }
    }

    function validateBorrowForm() {
      const itemVal = itemInputEl.value.trim();
      const borrowerVal = borrowerInputEl.value.trim();
      let isValid = true;

      if (!itemVal) {
        setFieldError(itemInputEl, itemErrorEl, "กรุณากรอกของที่ยืม");
        isValid = false;
      } else {
        setFieldError(itemInputEl, itemErrorEl, "");
      }

      if (!borrowerVal) {
        setF
