
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ระบบบริหารคลังอุปกรณ์</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 16px;
  font-family: Arial, sans-serif;
  background: #f1f5f9;
  color: #1e293b;
}

.container {
  max-width: 1000px;
  margin: auto;
}

header {
  background: #1e3a5f;
  color: white;
  padding: 22px;
  border-radius: 12px;
  margin-bottom: 18px;
}

header h1 {
  margin: 0 0 8px;
  font-size: 23px;
}

header p {
  margin: 0;
  font-size: 14px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-bottom: 18px;
}

.card {
  background: white;
  padding: 18px;
  border-radius: 10px;
  box-shadow: 0 2px 6px #0001;
}

.card span {
  display: block;
  color: #64748b;
  font-size: 13px;
}

.card strong {
  display: block;
  font-size: 25px;
  margin-top: 8px;
}

.panel {
  background: white;
  padding: 18px;
  border-radius: 10px;
  margin-bottom: 18px;
  box-shadow: 0 2px 6px #0001;
}

h2 {
  font-size: 18px;
  margin: 0 0 15px;
}

input {
  width: 100%;
  padding: 12px;
  margin-bottom: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 7px;
  font-size: 15px;
}

button {
  border: 0;
  border-radius: 7px;
  padding: 11px 16px;
  background: #2563eb;
  color: white;
  font-size: 14px;
  cursor: pointer;
}

button:disabled {
  opacity: .5;
}

.refresh {
  background: #475569;
}

.error {
  display: none;
  background: #fee2e2;
  color: #991b1b;
  padding: 12px;
  border-radius: 8px;
  margin-bottom: 15px;
  overflow-wrap: anywhere;
}

.success {
  display: none;
  background: #dcfce7;
  color: #166534;
  padding: 12px;
  border-radius: 8px;
  margin-bottom: 15px;
}

.table-wrap {
  width: 100%;
  overflow-x: auto;
}

table {
  width: 100%;
  min-width: 600px;
  border-collapse: collapse;
}

th, td {
  padding: 12px;
  border-bottom: 1px solid #e2e8f0;
  text-align: left;
  font-size: 14px;
}

th {
  background: #f8fafc;
}

.status {
  padding: 5px 9px;
  border-radius: 20px;
  background: #dbeafe;
  color: #1d4ed8;
  font-size: 12px;
}

@media(max-width:600px) {
  .cards {
    grid-template-columns: 1fr;
  }

  body {
    padding: 10px;
  }
}
</style>
</head>

<body>

<div class="container">

<header>
  <h1>ระบบบริหารคลังอุปกรณ์</h1>
  <p>Equipment Inventory Management System</p>
</header>

<div id="error" class="error"></div>
<div id="success" class="success"></div>

<section class="cards">
  <div class="card">
    <span>จำนวนรายการอุปกรณ์</span>
    <strong id="total">0</strong>
  </div>

  <div class="card">
    <span>จำนวนคงเหลือรวม</span>
    <strong id="stock">0</strong>
  </div>

  <div class="card">
    <span>จำนวนรายการทั้งหมด</span>
    <strong id="transactions">0</strong>
  </div>
</section>

<section class="panel">
  <h2>เพิ่มรายการอุปกรณ์</h2>

  <input id="itemName"
    type="text"
    placeholder="ชื่ออุปกรณ์"
    maxlength="150">

  <input id="quantity"
    type="number"
    placeholder="จำนวน"
    min="0"
    step="1">

  <button id="addBtn" onclick="addEquipment()">
    บันทึกอุปกรณ์
  </button>
</section>

<section class="panel">
  <h2>รายการอุปกรณ์ในคลัง</h2>

  <button class="refresh" onclick="loadData()">
    ↻ รีเฟรชข้อมูล
  </button>

  <div class="table-wrap">
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>ชื่ออุปกรณ์</th>
          <th>จำนวนคงเหลือ</th>
          <th>วันที่บันทึก</th>
        </tr>
      </thead>

      <tbody id="equipmentTable">
        <tr>
          <td colspan="4">กำลังโหลดข้อมูล...</td>
        </tr>
      </tbody>
    </table>
  </div>
</section>

<section class="panel">
  <h2>ประวัติรายการเบิก-คืน</h2>

  <div class="table-wrap">
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>ผู้ทำรายการ</th>
          <th>จำนวน</th>
          <th>สถานะ</th>
          <th>วันที่</th>
        </tr>
      </thead>

      <tbody id="historyTable">
        <tr>
          <td colspan="5">กำลังโหลดข้อมูล...</td>
        </tr>
      </tbody>
    </table>
  </div>
</section>

</div>

<script>

// =================================
// SUPABASE CONFIGURATION
// =================================

const SUPABASE_URL =
  "https://YOUR_PROJECT.supabase.co";

const SUPABASE_KEY =
  "YOUR_PUBLISHABLE_KEY";

// =================================
// SUPABASE REQUEST
// =================================

async function request(path, options = {}) {

  const response = await fetch(
    `${SUPABASE_URL}/rest/v1/${path}`,
    {
      ...options,
      headers: {
        "apikey": SUPABASE_KEY,
        "Authorization": `Bearer ${SUPABASE_KEY}`,
        "Content-Type": "application/json",
        "Accept": "application/json",
        ...options.headers
      }
    }
  );

  const text = await response.text();

  let data = null;

  try {
    data = text ? JSON.parse(text) : null;
  } catch {
    throw new Error("ไม่สามารถอ่านข้อมูลจาก Supabase ได้");
  }

  if (!response.ok) {
    throw new Error(
      data?.message || `HTTP ${response.status}`
    );
  }

  return data;
}

// =================================
// MESSAGE
// =================================

function showError(message) {
  const el = document.getElementById("error");
  el.textContent = message;
  el.style.display = "block";
  document.getElementById("success").style.display = "none";
}

function showSuccess(message) {
  const el = document.getElementById("success");
  el.textContent = message;
  el.style.display = "block";
  document.getElementById("error").style.display = "none";
}

// =================================
// HTML ESCAPE
// =================================

function escapeHTML(value) {
  return String(value ?? "-").replace(
    /[&<>"']/g,
    c => ({
      "&": "&amp;",
      "<": "&lt;",
      ">": "&gt;",
      '"': "&quot;",
      "'": "&#39;"
    })[c]
  );
}

// =================================
// LOAD EQUIPMENT
// =================================

async function loadData() {

  try {

    const [equipment, history] = await Promise.all([

      request(
        "equipment?select=id,item_name,quantity,created_at&order=id.desc"
      ),

      request(
        "equipment_transactions?select=id,borrower,quantity,status,created_at&order=id.desc"
      )

    ]);

    document.getElementById("total").textContent =
      equipment.length;

    document.getElementById("stock").textContent =
      equipment.reduce(
        (sum, item) => sum + Number(item.quantity || 0), 0
      );

    document.getElementById("transactions").textContent =
      history.length;

    document.getElementById("equipmentTable").innerHTML =
      equipment.length
        ? equipment.map(item => `
          <tr>
            <td>${escapeHTML(item.id)}</td>
            <td>${escapeHTML(item.item_name)}</td>
            <td>${escapeHTML(item.quantity)}</td>
            <td>${formatDate(item.created_at)}</td>
          </tr>
        `).join("")
        : `<tr><td colspan="4">ไม่มีข้อมูล</td></tr>`;

    document.getElementById("historyTable").innerHTML =
      history.length
        ? history.map(item => `
          <tr>
            <td>${escapeHTML(item.id)}</td>
            <td>${escapeHTML(item.borrower)}</td>
            <td>${escapeHTML(item.quantity)}</td>
            <td>${escapeHTML(item.status)}</td>
            <td>${formatDate(item.created_at)}</td>
          </tr>
        `).join("")
        : `<tr><td colspan="5">ไม่มีข้อมูล</td></tr>`;

  } catch (error) {

    showError(error.message);
    console.error(error);

  }
}

// =================================
// ADD EQUIPMENT
// =================================

async function addEquipment() {

  const name =
    document.getElementById("itemName").value.trim();

  const quantity =
    document.getElementById("quantity").value;

  const btn = document.getElementById("addBtn");

  if (!name || quantity === "" ||
      !Number.isSafeInteger(Number(quantity)) ||
      Number(quantity) < 0) {

    showError("กรุณากรอกชื่ออุปกรณ์และจำนวนให้ถูกต้อง");
    return;
  }

  btn.disabled = true;

  try {

    await request("equipment", {
      method: "POST",
      headers: {
        "Prefer": "return=minimal"
      },
      body: JSON.stringify({
        item_name: name,
        quantity: Number(quantity)
      })
    });

    document.getElementById("itemName").value = "";
    document.getElementById("quantity").value = "";

    showSuccess("บันทึกอุปกรณ์เรียบร้อยแล้ว");

    await loadData();

  } catch (error) {

    showError(error.message);

  } finally {

    btn.disabled = false;

  }
}

// =================================
// DATE FORMAT
// =================================

function formatDate(value) {

  if (!value) return "-";

  const date = new Date(value);

  if (isNaN(date.getTime())) return "-";

  return date.toLocaleString("th-TH");
}

// =================================
// INITIAL LOAD
// =================================

document.addEventListener("DOMContentLoaded", loadData);

</script>

</body>
</html>
