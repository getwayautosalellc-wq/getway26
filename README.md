<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>GETWAY AUTO CAR SERVICE & TIRE LLC</title>
<style>
  :root { --primary: #1f4e78; }
  * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
  body { margin: 0; padding: 0; background: #eef2f6; color: #1e293b; }
  header { background: var(--primary); color: #fff; padding: 18px 14px; text-align: center; box-shadow: 0 3px 10px rgba(0,0,0,0.15); }
  #shopLogo { max-height: 75px; max-width: 220px; display: none; margin: 0 auto 8px; border-radius: 6px; background: #fff; padding: 4px; }
  header h1 { margin: 0 0 5px 0; font-size: 1.38rem; letter-spacing: 0.4px; }
  header p { margin: 0 0 12px 0; font-size: 0.88rem; color: #e2e8f0; }
  .top-bar { display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 8px; }
  .t-btn { background: #fff; color: var(--primary); border: none; padding: 7px 14px; border-radius: 20px; font-weight: bold; cursor: pointer; font-size: 0.84rem; text-decoration: none; display: inline-flex; align-items: center; gap: 5px; }
  .t-btn:hover { opacity: 0.9; }
  .color-wrap { background: #fff; color: var(--primary); padding: 4px 10px; border-radius: 20px; font-weight: bold; font-size: 0.84rem; display: inline-flex; align-items: center; gap: 5px; cursor: pointer; }
  .color-wrap input { border: none; width: 22px; height: 22px; padding: 0; background: none; cursor: pointer; }

  .tabs { display: flex; max-width: 860px; margin: 18px auto 0; padding: 0 10px; gap: 5px; }
  .tab-btn { flex: 1; padding: 12px 6px; border: none; border-radius: 10px 10px 0 0; background: #cbd5e1; color: #334155; font-weight: bold; cursor: pointer; font-size: 0.88rem; }
  .tab-btn.active { background: #fff; color: var(--primary); box-shadow: 0 -2px 6px rgba(0,0,0,0.06); }

  .container { max-width: 860px; margin: 0 auto 30px; padding: 0 10px; }
  .card { background: #fff; padding: 20px; border-radius: 0 0 12px 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); display: none; }
  .card.active { display: block; }
  .card h3 { margin: 0 0 16px 0; color: var(--primary); border-bottom: 2px solid #e2e8f0; padding-bottom: 8px; font-size: 1.12rem; }

  .row { display: flex; flex-wrap: wrap; gap: 12px; margin-bottom: 12px; }
  .col { flex: 1; min-width: 215px; }
  label { display: block; font-weight: 600; margin-bottom: 4px; font-size: 0.86rem; color: #334155; }
  input, textarea, select { width: 100%; padding: 10px 11px; border: 1px solid #cbd5e1; border-radius: 7px; font-size: 0.96rem; background: #f8fafc; }
  input:focus, textarea:focus, select:focus { outline: none; border-color: var(--primary); background: #fff; }
  .vin-group { display: flex; gap: 6px; }
  .vin-group input { flex: 1; text-transform: uppercase; }
  .btn-scan { background: var(--primary); color: #fff; border: none; border-radius: 7px; padding: 0 12px; font-weight: bold; cursor: pointer; white-space: nowrap; font-size: 0.84rem; }

  .calc-box { background: #eff6ff; border: 1px solid #bfdbfe; padding: 12px 14px; border-radius: 8px; margin: 12px 0; font-size: 0.92rem; color: #1e3a8a; line-height: 1.65; }
  .policy { background: #fffbeb; border: 1px solid #fcd34d; padding: 13px 15px; border-radius: 8px; margin: 14px 0; font-size: 0.84rem; line-height: 1.55; color: #451a03; }
  .policy strong.p-title { display: block; margin-bottom: 5px; font-size: 0.9rem; color: #92400e; }
  .policy ul { margin: 0; padding-inline-start: 20px; }
  .policy li { margin-bottom: 4px; }

  .chk { display: flex; align-items: center; gap: 9px; margin-top: 10px; padding-top: 9px; border-top: 1px dashed #fcd34d; font-weight: bold; color: #92400e; cursor: pointer; }
  .chk input { width: 20px; height: 20px; flex-shrink: 0; }

  .sig-wrap { border: 2px solid var(--primary); border-radius: 8px; background: #fff; margin-top: 5px; overflow: hidden; }
  canvas { width: 100%; height: 150px; display: block; touch-action: none; background: #ffffff; cursor: crosshair; }
  .sig-bar { background: #f1f5f9; padding: 6px 12px; display: flex; justify-content: space-between; align-items: center; font-size: 0.82rem; color: #475569; border-top: 1px solid #cbd5e1; }
  .btn-clr { background: #64748b; color: #fff; border: none; padding: 5px 12px; border-radius: 5px; cursor: pointer; font-weight: bold; font-size: 0.8rem; }

  .btn-main { width: 100%; padding: 14px; background: var(--primary); color: #fff; border: none; border-radius: 8px; font-size: 1.02rem; font-weight: bold; cursor: pointer; margin-top: 12px; }
  .btn-green { background: #15803d; }
  .btn-orange { background: #d97706; }

  .log-box { background: #fff; padding: 18px; border-radius: 12px; margin-top: 20px; box-shadow: 0 4px 12px rgba(0,0,0,0.06); }
  .log-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; border-bottom: 1px solid #e2e8f0; padding-bottom: 8px; }
  .log-item { background: #f8fafc; border: 1px solid #e2e8f0; border-inline-start: 4px solid var(--primary); padding: 11px; border-radius: 8px; margin-bottom: 9px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; font-size: 0.86rem; }
  .btn-sm { padding: 6px 12px; border: none; border-radius: 5px; color: #fff; font-weight: bold; cursor: pointer; font-size: 0.8rem; }

  .modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.75); z-index: 9999; align-items: center; justify-content: center; padding: 15px; }
  .modal-box { background: #fff; border-radius: 12px; max-width: 480px; width: 100%; padding: 18px; text-align: center; }
  #vinVideo { width: 100%; max-height: 260px; background: #000; border-radius: 8px; object-fit: cover; }

  #printArea { display: none; }
  @media print {
    header, .tabs, .container, .modal { display: none !important; }
    body { background: #fff !important; }
    #printArea { display: block !important; width: 100%; padding: 10px; background: #fff; color: #000; }
  }
</style>
</head>
<body dir="ltr">

<header>
  <img id="shopLogo" alt="Shop Logo">
  <h1>GETWAY AUTO CAR SERVICE & TIRE LLC</h1>
  <p>1541 Walcutt Rd, Columbus, OH 43228 | (614) 742-7037</p>
  <div class="top-bar">
    <button type="button" class="t-btn" onclick="setLang('en')">English</button>
    <button type="button" class="t-btn" onclick="setLang('ar')">العربية</button>
    <a class="t-btn" href="https://maps.google.com/maps?cid=10032406251229229167" target="_blank" rel="noopener">⭐ Rate Us on Google</a>
    <label class="t-btn" style="margin:0;">📷 Logo <input type="file" accept="image/*" style="display:none;" onchange="uploadLogo(event)"></label>
    <button type="button" class="t-btn" id="rmLogoBtn" style="display:none;" onclick="removeLogo()">✖ Logo</button>
    <label class="color-wrap" style="margin:0;">🎨 Color <input type="color" id="colorPick" value="#1f4e78" onchange="changeColor(this.value)"></label>
    <button type="button" class="t-btn" onclick="changeEmail()">⚙️ Email</button>
  </div>
</header>

<div class="tabs">
  <button type="button" class="tab-btn active" id="t1" onclick="openTab(1)">1. Check-In</button>
  <button type="button" class="tab-btn" id="t2" onclick="openTab(2)">2. Repair Approval</button>
  <button type="button" class="tab-btn" id="t3" onclick="openTab(3)">3. Parts Deposit (50%)</button>
</div>

<div class="container">
  <!-- TAB 1: CHECK-IN -->
  <div id="tab1" class="card active">
    <h3 id="h1">Customer & Vehicle Check-In</h3>
    <div class="row">
      <div class="col"><label id="l_name1">Customer Name *</label><input type="text" id="ci_name"></div>
      <div class="col"><label id="l_phone1">Phone Number *</label><input type="tel" id="ci_phone"></div>
    </div>
    <div class="row">
      <div class="col">
        <label id="l_vin1">VIN (17 Characters)</label>
        <div class="vin-group">
          <input type="text" id="ci_vin" maxlength="17" oninput="decodeVIN(this.value, 'ci_veh')">
          <button type="button" class="btn-scan" onclick="startScanner('ci_vin', 'ci_veh')">📷 Scan VIN</button>
        </div>
      </div>
      <div class="col"><label id="l_veh1">Vehicle (Year, Make, Model) *</label><input type="text" id="ci_veh"></div>
    </div>
    <div class="row">
      <div class="col"><label id="l_ins1">Insurance & Claim #</label><input type="text" id="ci_ins"></div>
      <div class="col"><label id="l_mile1">Mileage / License Plate #</label><input type="text" id="ci_mile"></div>
    </div>
    <div class="row">
      <div class="col"><label id="l_note1">Problem Description & Pre-Existing Condition *</label><textarea id="ci_note" rows="2"></textarea></div>
    </div>
    <div class="policy">
      <strong class="p-title" id="p_hdr1">Shop Policies & Ohio Consumer Notice:</strong>
      <ul id="p_ul1">
        <li><strong>Diagnostic / Teardown Fee:</strong> $150.00/hr + 8% Ohio Tax (credited toward repair if approved).</li>
        <li><strong>Payment Terms:</strong> <strong>Cash = $0 fee</strong>. A <strong>4% fee</strong> applies to ALL non-cash payments (Cards, Zelle, Venmo, Checks).</li>
        <li><strong>Storage / Parking Fee:</strong> <strong>$60.00/day</strong> starts after <strong>1 business day (24 hrs)</strong> from completion notice.</li>
        <li><strong>Warranty & Belongings:</strong> <strong>30-day</strong> labor warranty. Shop is not responsible for personal items left inside vehicle.</li>
      </ul>
      <label class="chk"><input type="checkbox" id="ci_chk"> <span id="c_txt1">I agree to all Shop Policies above and authorize diagnostic/test drives.</span></label>
    </div>
    <label id="s_lbl1">Customer Signature (Sign below) *</label>
    <div class="sig-wrap">
      <canvas id="pad1" width="600" height="150"></canvas>
      <div class="sig-bar">
        <span id="st1">Sign inside box</span>
        <button type="button" class="btn-clr" onclick="clearPad(1)">Clear / مسح</button>
      </div>
    </div>
    <button type="button" class="btn-main" id="b_sub1" onclick="submitTab1()">Submit Check-In & Print Receipt</button>
  </div>

  <!-- TAB 2: REPAIR APPROVAL -->
  <div id="tab2" class="card">
    <h3 id="h2">Repair Estimate Authorization</h3>
    <div class="row">
      <div class="col"><label id="l_name2">Customer Name *</label><input type="text" id="ap_name"></div>
      <div class="col"><label id="l_est2">Estimate / Invoice # *</label><input type="text" id="ap_est"></div>
    </div>
    <div class="row">
      <div class="col"><label id="l_veh2">Vehicle *</label><input type="text" id="ap_veh"></div>
      <div class="col"><label id="l_sub2">Subtotal Before Tax ($) *</label><input type="text" inputmode="decimal" id="ap_sub" oninput="calcAll(false)" onkeyup="calcAll(false)" onchange="calcAll(false)"></div>
      <div class="col">
        <label id="l_pay2">Payment Method</label>
        <select id="ap_pay" onchange="calcAll(false)">
          <option value="Cash">Cash ($0 Fee)</option>
          <option value="Non-Cash">Card / Zelle / Check (+4% Fee)</option>
        </select>
      </div>
    </div>
    <div class="calc-box" id="calc2_out">Subtotal: $0.00 | Ohio Tax (8%): $0.00 | Total w/ Tax: $0.00 | Non-Cash Fee (4%): $0.00 | Final Total: $0.00</div>
    <div class="policy">
      <strong class="p-title" id="p_hdr2">Repair Authorization Terms:</strong>
      <ul id="p_ul2">
        <li>I authorize GETWAY AUTO CAR SERVICE to complete the repairs above (Ohio 10% variance rule applies).</li>
        <li>20% restocking fee on canceled special-order parts. <strong>Cash = $0 fee; 4% fee</strong> on all non-cash payments.</li>
        <li>Storage Fee: <strong>$60.00/day</strong> after <strong>1 business day</strong>. Labor Warranty: <strong>30 days</strong>.</li>
      </ul>
      <label class="chk"><input type="checkbox" id="ap_chk"> <span id="c_txt2">I authorize the repairs and agree to the total and terms above.</span></label>
    </div>
    <label id="s_lbl2">Customer Signature (Sign below) *</label>
    <div class="sig-wrap">
      <canvas id="pad2" width="600" height="150"></canvas>
      <div class="sig-bar">
        <span id="st2">Sign inside box</span>
        <button type="button" class="btn-clr" onclick="clearPad(2)">Clear / مسح</button>
      </div>
    </div>
    <button type="button" class="btn-main btn-green" id="b_sub2" onclick="submitTab2()">Approve Repair & Print Receipt</button>
  </div>

  <!-- TAB 3: PARTS DEPOSIT (REORDERED: BALANCE BEFORE CHARGE FEES) -->
  <div id="tab3" class="card">
    <h3 id="h3">Parts Order & 50% Deposit (Vehicle Not Left)</h3>
    <div class="row">
      <div class="col"><label id="l_name3">Customer Name *</label><input type="text" id="dp_name"></div>
      <div class="col"><label id="l_phone3">Phone Number *</label><input type="tel" id="dp_phone"></div>
    </div>
    <div class="row">
      <div class="col">
        <label id="l_vin3">VIN (17 Characters) *</label>
        <div class="vin-group">
          <input type="text" id="dp_vin" maxlength="17" oninput="decodeVIN(this.value, 'dp_veh')">
          <button type="button" class="btn-scan" onclick="startScanner('dp_vin', 'dp_veh')">📷 Scan VIN</button>
        </div>
      </div>
      <div class="col"><label id="l_veh3">Vehicle *</label><input type="text" id="dp_veh"></div>
    </div>
    <div class="row">
      <div class="col"><label id="l_parts3">Ordered Parts Description *</label><input type="text" id="dp_parts"></div>
    </div>
    <div class="row">
      <div class="col"><label id="l_sub3">Parts Price Before Tax ($) *</label><input type="text" inputmode="decimal" id="dp_sub" oninput="calcAll(true)" onkeyup="calcAll(true)" onchange="calcAll(true)"></div>
      <div class="col"><label id="l_paid3">Deposit Paid (Min 50% w/ Tax) ($) *</label><input type="text" inputmode="decimal" id="dp_paid" oninput="calcAll(false)" onkeyup="calcAll(false)" onchange="calcAll(false)"></div>
      <div class="col">
        <label id="l_pay3">Payment Method *</label>
        <select id="dp_pay" onchange="calcAll(false)">
          <option value="Cash">Cash ($0 Fee)</option>
          <option value="Non-Cash">Card / Zelle / Check (+4% Fee)</option>
        </select>
      </div>
    </div>
    <div class="calc-box" id="calc3_out">Price + 8% Tax: $0.00 | Min 50% Deposit: $0.00 | Remaining Balance: $0.00 | Non-Cash Fee (4%): $0.00 | Charged Today: $0.00</div>
    <div class="policy">
      <strong class="p-title" id="p_hdr3">Special Parts Order & Deposit Terms:</strong>
      <ul id="p_ul3">
        <li>A minimum <strong>50% deposit</strong> (including 8% Ohio tax) is required before ordering parts when vehicle is not left at shop.</li>
        <li>Customer must bring vehicle within <strong>3 business days</strong> of parts arrival, or a <strong>20% restocking/cancellation fee</strong> applies.</li>
        <li><strong>Cash = $0 fee; 4% fee</strong> on all non-cash payments. <strong>30-day</strong> labor warranty.</li>
      </ul>
      <label class="chk"><input type="checkbox" id="dp_chk"> <span id="c_txt3">I agree to the 50% Deposit & 3-Business-Day drop-off terms.</span></label>
    </div>
    <label id="s_lbl3">Customer Signature (Sign below) *</label>
    <div class="sig-wrap">
      <canvas id="pad3" width="600" height="150"></canvas>
      <div class="sig-bar">
        <span id="st3">Sign inside box</span>
        <button type="button" class="btn-clr" onclick="clearPad(3)">Clear / مسح</button>
      </div>
    </div>
    <button type="button" class="btn-main btn-orange" id="b_sub3" onclick="submitTab3()">Confirm Deposit & Print Receipt</button>
  </div>

  <!-- SAVED RECORDS -->
  <div class="log-box">
    <div class="log-header">
      <strong id="logTitle" style="color:var(--primary); font-size:1.02rem;">Saved Shop Records</strong>
      <div style="display:flex; gap:6px;">
        <button type="button" class="btn-sm" style="background:#15803d;" onclick="exportCSV()">Export Excel (.CSV)</button>
        <button type="button" class="btn-sm" style="background:#dc2626;" onclick="clearLogs()">Clear</button>
      </div>
    </div>
    <div id="logList"></div>
  </div>
</div>

<!-- VIN SCANNER MODAL -->
<div id="vinModal" class="modal">
  <div class="modal-box">
    <h3 style="margin-top:0; color:var(--primary);">Scan Vehicle VIN Barcode</h3>
    <video id="vinVideo" autoplay playsinline></video>
    <p id="scanStatus" style="font-size:0.86rem; color:#475569; margin:8px 0;">Point camera at door-jamb or windshield VIN barcode...</p>
    <div style="display:flex; gap:8px; justify-content:center; margin-top:10px;">
      <button type="button" class="btn-sm" style="background:#dc2626; padding:10px 18px;" onclick="stopScanner()">Close / إغلاق</button>
    </div>
  </div>
</div>

<div id="printArea"></div>

<script>
var DEFAULT_EMAIL = "getwayautosale2026@gmail.com";
var GOOGLE_REVIEW_URL = "https://maps.google.com/maps?cid=10032406251229229167";
var pads = {};
var signed = { 1: false, 2: false, 3: false };
var isAr = false;
var videoStream = null;
var scanTimer = null;

function parseNum(val) {
  if (!val) return 0;
  var s = String(val)
    .replace(/[٠-٩]/g, function(d) { return d.charCodeAt(0) - 0x0660; })
    .replace(/[۰-۹]/g, function(d) { return d.charCodeAt(0) - 0x06F0; })
    .replace(/[^0-9.]/g, '');
  return parseFloat(s) || 0;
}

function getShopEmail() {
  return localStorage.getItem('gw_shop_email') || DEFAULT_EMAIL;
}

function changeEmail() {
  var cur = getShopEmail();
  var next = prompt("Enter Shop Notification Email / أدخل إيميل استلام الإشعارات:", cur);
  if (next && next.indexOf('@') > 0) {
    localStorage.setItem('gw_shop_email', next.trim());
    alert("Email updated to: " + next.trim() + "
Remember to click 'Activate Form' in the first email sent to this address.");
  }
}

function changeColor(hex) {
  document.documentElement.style.setProperty('--primary', hex);
  localStorage.setItem('gw_theme_color', hex);
}

function uploadLogo(e) {
  var file = e.target.files[0];
  if (!file) return;
  var reader = new FileReader();
  reader.onload = function(ev) {
    localStorage.setItem('gw_shop_logo', ev.target.result);
    applyLogo();
  };
  reader.readAsDataURL(file);
}

function removeLogo() {
  localStorage.removeItem('gw_shop_logo');
  applyLogo();
}

function applyLogo() {
  var data = localStorage.getItem('gw_shop_logo');
  var img = document.getElementById('shopLogo');
  var btn = document.getElementById('rmLogoBtn');
  if (data) {
    img.src = data;
    img.style.display = 'block';
    btn.style.display = 'inline-flex';
  } else {
    img.style.display = 'none';
    btn.style.display = 'none';
  }
}

(function initTheme() {
  var savedColor = localStorage.getItem('gw_theme_color');
  if (savedColor) {
    document.documentElement.style.setProperty('--primary', savedColor);
    document.getElementById('colorPick').value = savedColor;
  }
  applyLogo();
})();

function setupPad(num) {
  var canvas = document.getElementById('pad' + num);
  var ctx = canvas.getContext('2d');
  var drawing = false;
  ctx.lineWidth = 3;
  ctx.lineCap = 'round';
  ctx.strokeStyle = '#000000';
  pads[num] = { canvas: canvas, ctx: ctx };

  function getXY(e) {
    var rect = canvas.getBoundingClientRect();
    var cx = e.clientX;
    var cy = e.clientY;
    if (e.touches && e.touches.length > 0) {
      cx = e.touches[0].clientX;
      cy = e.touches[0].clientY;
    }
    return {
      x: (cx - rect.left) * (canvas.width / rect.width),
      y: (cy - rect.top) * (canvas.height / rect.height)
    };
  }

  function start(e) {
    if (e.cancelable) e.preventDefault();
    drawing = true;
    signed[num] = true;
    document.getElementById('st' + num).innerText = isAr ? 'تم التوقيع ✓' : 'Signed ✓';
    var p = getXY(e);
    ctx.beginPath();
    ctx.moveTo(p.x, p.y);
    ctx.lineTo(p.x + 0.1, p.y + 0.1);
    ctx.stroke();
  }

  function move(e) {
    if (!drawing) return;
    if (e.cancelable) e.preventDefault();
    var p = getXY(e);
    ctx.lineTo(p.x, p.y);
    ctx.stroke();
  }

  function end() { drawing = false; }

  canvas.addEventListener('mousedown', start);
  canvas.addEventListener('mousemove', move);
  window.addEventListener('mouseup', end);

  canvas.addEventListener('touchstart', start, { passive: false });
  canvas.addEventListener('touchmove', move, { passive: false });
  window.addEventListener('touchend', end);
}

setupPad(1);
setupPad(2);
setupPad(3);

function clearPad(num) {
  var p = pads[num];
  p.ctx.clearRect(0, 0, p.canvas.width, p.canvas.height);
  signed[num] = false;
  document.getElementById('st' + num).innerText = isAr ? 'وقّع داخل المربع' : 'Sign inside box';
}

function openTab(num) {
  for (var i = 1; i <= 3; i++) {
    document.getElementById('tab' + i).classList.remove('active');
    document.getElementById('t' + i).classList.remove('active');
  }
  document.getElementById('tab' + num).classList.add('active');
  document.getElementById('t' + num).classList.add('active');
}

function calcAll(autoFillDeposit) {
  // Tab 2: Repair Approval
  var sub2 = parseNum(document.getElementById('ap_sub').value);
  var tax2 = +(sub2 * 0.08).toFixed(2);
  var withTax2 = +(sub2 + tax2).toFixed(2);
  var isCash2 = document.getElementById('ap_pay').value === 'Cash';
  var fee2 = isCash2 ? 0 : +(withTax2 * 0.04).toFixed(2);
  var grand2 = +(withTax2 + fee2).toFixed(2);

  document.getElementById('calc2_out').innerHTML =
    'Subtotal: <strong>$' + sub2.toFixed(2) + '</strong> | Ohio Tax (8%): <strong>$' + tax2.toFixed(2) +
    '</strong> | Total w/ Tax: <strong>$' + withTax2.toFixed(2) + '</strong> | Non-Cash Fee (4%): <strong>$' + fee2.toFixed(2) +
    '</strong> | Final Total: <strong>$' + grand2.toFixed(2) + '</strong>';

  // Tab 3: Parts Deposit (Remaining Balance BEFORE Non-Cash Fee & Charged Today)
  var sub3 = parseNum(document.getElementById('dp_sub').value);
  var withTax3 = +(sub3 * 1.08).toFixed(2);
  var minDep3 = +(withTax3 * 0.50).toFixed(2);
  var paidInput = document.getElementById('dp_paid');
  if (autoFillDeposit && sub3 > 0) {
    paidInput.value = minDep3.toFixed(2);
  }
  var paid3 = parseNum(paidInput.value);
  var bal3 = Math.max(0, +(withTax3 - paid3).toFixed(2));
  var isCash3 = document.getElementById('dp_pay').value === 'Cash';
  var fee3 = isCash3 ? 0 : +(paid3 * 0.04).toFixed(2);
  var charged3 = +(paid3 + fee3).toFixed(2);

  document.getElementById('calc3_out').innerHTML =
    'Price + 8% Tax: <strong>$' + withTax3.toFixed(2) + '</strong> | Min 50% Deposit: <strong>$' + minDep3.toFixed(2) +
    '</strong> | Remaining Balance: <strong>$' + bal3.toFixed(2) + '</strong> | Non-Cash Fee (4%): <strong>$' + fee3.toFixed(2) +
    '</strong> | Charged Today: <strong>$' + charged3.toFixed(2) + '</strong>';
}

function decodeVIN(vin, targetVehId) {
  var clean = vin.trim().toUpperCase().replace(/[^A-Z0-9]/g, '');
  if (clean.length !== 17) return;
  fetch('https://vpic.nhtsa.dot.gov/api/vehicles/decodevinvalues/' + clean + '?format=json')
    .then(function(r) { return r.json(); })
    .then(function(data) {
      if (data && data.Results && data.Results[0]) {
        var res = data.Results[0];
        var yr = res.ModelYear || '';
        var mk = res.Make || '';
        var md = res.Model || '';
        var full = (yr + ' ' + mk + ' ' + md).trim();
        if (full && document.getElementById(targetVehId)) {
          document.getElementById(targetVehId).value = full;
        }
      }
    }).catch(function() {});
}

function startScanner(vinInputId, vehInputId) {
  var modal = document.getElementById('vinModal');
  var video = document.getElementById('vinVideo');
  var status = document.getElementById('scanStatus');
  modal.style.display = 'flex';
  status.innerText = isAr ? 'وجّه الكاميرا نحو باركود رقم الشاصي...' : 'Point camera at VIN barcode...';

  if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
    status.innerText = 'Camera not supported on this browser.';
    return;
  }

  navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } })
    .then(function(stream) {
      videoStream = stream;
      video.srcObject = stream;
      if ('BarcodeDetector' in window) {
        var detector = new BarcodeDetector({ formats: ['code_39', 'code_128', 'qr_code', 'data_matrix'] });
        scanTimer = setInterval(function() {
          detector.detect(video).then(function(codes) {
            if (codes && codes.length > 0) {
              var raw = codes[0].rawValue.trim().toUpperCase().replace(/[^A-Z0-9]/g, '');
              if (raw.length >= 17) {
                var vin17 = raw.slice(-17);
                document.getElementById(vinInputId).value = vin17;
                decodeVIN(vin17, vehInputId);
                stopScanner();
              }
            }
          }).catch(function() {});
        }, 400);
      } else {
        status.innerText = 'Live barcode auto-detect not supported on this browser; please type or paste the 17-digit VIN.';
      }
    })
    .catch(function() {
      status.innerText = 'Camera access denied. Please allow camera permission.';
    });
}

function stopScanner() {
  if (scanTimer) { clearInterval(scanTimer); scanTimer = null; }
  if (videoStream) {
    videoStream.getTracks().forEach(function(t) { t.stop(); });
    videoStream = null;
  }
  document.getElementById('vinModal').style.display = 'none';
}

function setLang(lang) {
  isAr = (lang === 'ar');
  document.body.dir = isAr ? 'rtl' : 'ltr';
  document.getElementById('t1').innerText = isAr ? '1. تسجيل الدخول' : '1. Check-In';
  document.getElementById('t2').innerText = isAr ? '2. الموافقة على التصليح' : '2. Repair Approval';
  document.getElementById('t3').innerText = isAr ? '3. طلب قطعة ديبوزت 50%' : '3. Parts Deposit (50%)';

  document.getElementById('h1').innerText = isAr ? 'تسجيل دخول الكاستمر واستلام السيارة' : 'Customer & Vehicle Check-In';
  document.getElementById('l_name1').innerText = isAr ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('l_phone1').innerText = isAr ? 'رقم الهاتف *' : 'Phone Number *';
  document.getElementById('l_vin1').innerText = isAr ? 'رقم الشاصي (VIN)' : 'VIN (17 Characters)';
  document.getElementById('l_veh1').innerText = isAr ? 'نوع وموديل السيارة *' : 'Vehicle (Year, Make, Model) *';
  document.getElementById('l_ins1').innerText = isAr ? 'شركة التأمين ورقم المطالبة' : 'Insurance & Claim #';
  document.getElementById('l_mile1').innerText = isAr ? 'عداد المسافات / رقم اللوحة' : 'Mileage / License Plate #';
  document.getElementById('l_note1').innerText = isAr ? 'وصف العطل وحالة السيارة *' : 'Problem Description & Pre-Existing Condition *';
  document.getElementById('c_txt1').innerText = isAr ? 'أوافق على جميع قوانين الورشة (فحص 150$/ساعة + ضريبة 8%، عمولة 4% لغير الكاش، باركنك 60$/يوم بعد يوم واحد، ضمان 30 يوم).' : 'I agree to all Shop Policies above and authorize diagnostic/test drives.';
  document.getElementById('s_lbl1').innerText = isAr ? 'توقيع الكاستمر *' : 'Customer Signature (Sign below) *';
  document.getElementById('b_sub1').innerText = isAr ? 'حفظ التسجيل وطباعة الإيصال' : 'Submit Check-In & Print Receipt';

  document.getElementById('h2').innerText = isAr ? 'الموافقة على تقدير التصليح (شامل ضريبة 8%)' : 'Repair Estimate Authorization';
  document.getElementById('l_name2').innerText = isAr ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('l_est2').innerText = isAr ? 'رقم التقدير أو الفاتورة *' : 'Estimate / Invoice # *';
  document.getElementById('l_veh2').innerText = isAr ? 'السيارة *' : 'Vehicle *';
  document.getElementById('l_sub2').innerText = isAr ? 'المبلغ قبل الضريبة ($) *' : 'Subtotal Before Tax ($) *';
  document.getElementById('l_pay2').innerText = isAr ? 'طريقة الدفع' : 'Payment Method';
  document.getElementById('c_txt2').innerText = isAr ? 'أوافق على التصليح مع ضريبة 8% وعلى شروط الدفع والباركنك وضمان 30 يوماً.' : 'I authorize the repairs and agree to the total and terms above.';
  document.getElementById('s_lbl2').innerText = isAr ? 'توقيع الكاستمر للموافقة *' : 'Customer Signature (Sign below) *';
  document.getElementById('b_sub2').innerText = isAr ? 'تأكيد الموافقة وطباعة الإيصال' : 'Approve Repair & Print Receipt';

  document.getElementById('h3').innerText = isAr ? 'طلب قطعة ودفع ديبوزت 50% (بدون ترك السيارة)' : 'Parts Order & 50% Deposit (Vehicle Not Left)';
  document.getElementById('l_name3').innerText = isAr ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('l_phone3').innerText = isAr ? 'رقم الهاتف *' : 'Phone Number *';
  document.getElementById('l_vin3').innerText = isAr ? 'رقم الشاصي (VIN) *' : 'VIN (17 Characters) *';
  document.getElementById('l_veh3').innerText = isAr ? 'السيارة *' : 'Vehicle *';
  document.getElementById('l_parts3').innerText = isAr ? 'القطع المطلوبة *' : 'Ordered Parts Description *';
  document.getElementById('l_sub3').innerText = isAr ? 'سعر القطع قبل الضريبة ($) *' : 'Parts Price Before Tax ($) *';
  document.getElementById('l_paid3').innerText = isAr ? 'الديبوزت المدفوع (50% شامل الضريبة) *' : 'Deposit Paid (Min 50% w/ Tax) ($) *';
  document.getElementById('l_pay3').innerText = isAr ? 'طريقة الدفع *' : 'Payment Method *';
  document.getElementById('c_txt3').innerText = isAr ? 'أوافق على ديبوزت 50% وإحضار السيارة خلال 3 أيام عمل وعمولة 4% لغير الكاش.' : 'I agree to the 50% Deposit & 3-Business-Day drop-off terms.';
  document.getElementById('s_lbl3').innerText = isAr ? 'توقيع الكاستمر *' : 'Customer Signature (Sign below) *';
  document.getElementById('b_sub3').innerText = isAr ? 'تأكيد الديبوزت وطباعة الإيصال' : 'Confirm Deposit & Print Receipt';
  document.getElementById('logTitle').innerText = isAr ? 'سجل المحل والتواقيع المحفوظة' : 'Saved Shop Records';
}

function getRecords() {
  try { return JSON.parse(localStorage.getItem('getway_records_v13') || '[]'); }
  catch (e) { return []; }
}

function saveRecord(rec) {
  var arr = getRecords();
  arr.unshift(rec);
  try { localStorage.setItem('getway_records_v13', JSON.stringify(arr)); } catch (e) {}
  renderRecords();
}

function renderRecords() {
  var arr = getRecords();
  var list = document.getElementById('logList');
  if (!arr.length) {
    list.innerHTML = '<p style="color:#64748b; font-size:0.86rem; margin:0;">No records saved yet.</p>';
    return;
  }
  var html = '';
  for (var i = 0; i < arr.length; i++) {
    var r = arr[i];
    html += '<div class="log-item"><div><strong>[' + r.type + '] ' + r.name + '</strong> — ' + r.veh + ' <span style="color:#64748b;">(' + r.time + ')</span><br><small style="color:#334155;">' + r.info + '</small></div>' +
            '<button type="button" class="btn-sm" style="background:var(--primary);" onclick="printRecord(' + i + ')">Print / PDF</button></div>';
  }
  list.innerHTML = html;
}

function printRecord(idx) {
  var r = getRecords()[idx];
  if (!r) return;
  var logoData = localStorage.getItem('gw_shop_logo');
  var logoHtml = logoData ? '<img src="' + logoData + '" style="max-height:65px; display:block; margin:0 auto 8px;">' : '';
  var qrUrl = 'https://api.qrserver.com/v1/create-qr-code/?size=105x105&data=' + encodeURIComponent(GOOGLE_REVIEW_URL);

  document.getElementById('printArea').innerHTML =
    '<div style="border:2px solid #1f4e78; padding:18px; max-width:720px; margin:0 auto; font-family:Arial,sans-serif;">' +
    logoHtml +
    '<h2 style="margin:0; color:#1f4e78; text-align:center;">GETWAY AUTO CAR SERVICE & TIRE LLC</h2>' +
    '<p style="text-align:center; margin:4px 0 12px 0; font-size:13px;">1541 Walcutt Rd, Columbus, OH 43228 | (614) 742-7037</p>' +
    '<h3 style="background:#1f4e78; color:#fff; padding:7px; text-align:center; margin:0 0 12px 0;">' + r.type + ' RECEIPT</h3>' +
    '<p style="margin:6px 0;"><strong>Date:</strong> ' + r.time + ' &nbsp;|&nbsp; <strong>Customer:</strong> ' + r.name + '</p>' +
    '<p style="margin:6px 0;"><strong>Vehicle:</strong> ' + r.veh + '</p>' +
    '<p style="margin:6px 0; line-height:1.5;"><strong>Details:</strong> ' + r.info + '</p>' +
    '<div style="background:#f8fafc; border:1px solid #cbd5e1; padding:9px; font-size:11px; margin:12px 0; line-height:1.45;">' +
    '<strong>Agreed Shop Policies:</strong> Diagnostic/Teardown $150/hr + 8% Tax. Cash = $0 fee; 4% fee on ALL non-cash payments. Parts Order: 50% min deposit & 3 business days drop-off (20% restocking fee). Storage: $60/day after 1 business day. Labor Warranty: 30 days.' +
    '</div>' +
    '<div style="display:flex; justify-content:space-between; align-items:flex-end; margin-top:12px;">' +
      '<div><p style="margin:0 0 5px 0;"><strong>Customer Signature:</strong></p><img src="' + r.sig + '" style="border:1px solid #94a3b8; max-height:85px;" /></div>' +
      '<div style="text-align:center;"><img src="' + qrUrl + '" style="width:95px; height:95px;" /><div style="font-size:10px; font-weight:bold;">Scan for 5-Star Google Review</div></div>' +
    '</div></div>';

  setTimeout(function() { window.print(); }, 250);
}

function sendEmail(subj, msg) {
  var email = getShopEmail();
  fetch('https://formsubmit.co/ajax/' + email, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
    body: JSON.stringify({ _subject: subj, message: msg, _captcha: 'false' })
  }).catch(function() {});
}

function submitTab1() {
  var name = document.getElementById('ci_name').value.trim();
  var phone = document.getElementById('ci_phone').value.trim();
  var veh = document.getElementById('ci_veh').value.trim();
  var note = document.getElementById('ci_note').value.trim();
  if (!name || !phone || !veh || !note) { alert('Please fill all required (*) fields.'); return; }
  if (!document.getElementById('ci_chk').checked) { alert('Please check the agreement box.'); return; }
  if (!signed[1]) { alert('Please sign inside the signature box.'); return; }

  var info = 'Phone: ' + phone + ' | VIN: ' + document.getElementById('ci_vin').value.trim() +
             ' | Ins: ' + document.getElementById('ci_ins').value.trim() +
             ' | Miles/Plate: ' + document.getElementById('ci_mile').value.trim() + ' | Note: ' + note;
  var sig = pads[1].canvas.toDataURL();
  saveRecord({ type: 'CHECK-IN', name: name, veh: veh, time: new Date().toLocaleString(), info: info, sig: sig });
  sendEmail('Check-In: ' + name + ' (' + veh + ')', info);
  clearPad(1);
  printRecord(0);
}

function submitTab2() {
  calcAll(false);
  var name = document.getElementById('ap_name').value.trim();
  var est = document.getElementById('ap_est').value.trim();
  var veh = document.getElementById('ap_veh').value.trim();
  var sub = parseNum(document.getElementById('ap_sub').value);
  if (!name || !est || !veh || sub <= 0) { alert('Please fill all required (*) fields.'); return; }
  if (!document.getElementById('ap_chk').checked) { alert('Please check the authorization box.'); return; }
  if (!signed[2]) { alert('Please sign inside the signature box.'); return; }

  var calcSummary = document.getElementById('calc2_out').innerText;
  var info = 'Est #: ' + est + ' | ' + calcSummary;
  var sig = pads[2].canvas.toDataURL();
  saveRecord({ type: 'APPROVAL', name: name, veh: veh, time: new Date().toLocaleString(), info: info, sig: sig });
  sendEmail('REPAIR APPROVED: ' + name + ' - Est #' + est, info);
  clearPad(2);
  printRecord(0);
}

function submitTab3() {
  calcAll(false);
  var name = document.getElementById('dp_name').value.trim();
  var phone = document.getElementById('dp_phone').value.trim();
  var veh = document.getElementById('dp_veh').value.trim();
  var vin = document.getElementById('dp_vin').value.trim();
  var parts = document.getElementById('dp_parts').value.trim();
  var sub = parseNum(document.getElementById('dp_sub').value);
  var paid = parseNum(document.getElementById('dp_paid').value);

  var withTax = +(sub * 1.08).toFixed(2);
  var minDep = +(withTax * 0.50).toFixed(2);

  if (!name || !phone || !veh || !vin || !parts || sub <= 0) { alert('Please fill all required (*) fields.'); return; }
  if (paid < minDep - 0.01) { alert('Minimum 50% deposit (including 8% tax) is $' + minDep.toFixed(2)); return; }
  if (!document.getElementById('dp_chk').checked) { alert('Please check the agreement box.'); return; }
  if (!signed[3]) { alert('Please sign inside the signature box.'); return; }

  var calcSummary = document.getElementById('calc3_out').innerText;
  var info = 'Phone: ' + phone + ' | VIN: ' + vin + ' | Parts: ' + parts + ' | ' + calcSummary;
  var sig = pads[3].canvas.toDataURL();
  saveRecord({ type: 'PARTS DEPOSIT', name: name, veh: veh, time: new Date().toLocaleString(), info: info, sig: sig });
  sendEmail('PARTS DEPOSIT: ' + name + ' (' + veh + ')', info);
  clearPad(3);
  printRecord(0);
}

function exportCSV() {
  var arr = getRecords();
  if (!arr.length) { alert('No records to export.'); return; }
  var lines = ['Type,Date,Name,Vehicle,Details'];
  for (var i = 0; i < arr.length; i++) {
    lines.push(arr[i].type + ',"' + arr[i].time + '","' + arr[i].name + '","' + arr[i].veh + '","' + arr[i].info.replace(/"/g, '""') + '"');
  }
  var blob = new Blob(['﻿' + lines.join('
')], { type: 'text/csv;charset=utf-8;' });
  var a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'GETWAY_Shop_Records.csv';
  a.click();
}

function clearLogs() {
  if (confirm('Clear all saved records?')) {
    localStorage.removeItem('getway_records_v13');
    renderRecords();
  }
}

renderRecords();
</script>
</body>
</html>
