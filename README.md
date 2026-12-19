<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>GETWAY AUTO CAR SERVICE & TIRE LLC</title>
<style>
  * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
  body { margin: 0; padding: 0; background: #eef2f6; color: #1e293b; }
  header { background: linear-gradient(135deg, #1f4e78 0%, #153654 100%); color: #fff; padding: 20px 15px; text-align: center; box-shadow: 0 3px 10px rgba(0,0,0,0.15); }
  header h1 { margin: 0 0 6px 0; font-size: 1.45rem; letter-spacing: 0.5px; }
  header p { margin: 0 0 12px 0; font-size: 0.9rem; color: #cbd5e1; }
  .lang-bar { display: flex; justify-content: center; gap: 10px; }
  .lang-btn { background: #fff; color: #1f4e78; border: none; padding: 7px 18px; border-radius: 20px; font-weight: bold; cursor: pointer; font-size: 0.88rem; transition: 0.2s; }
  .lang-btn:hover { background: #e2e8f0; }

  .tabs { display: flex; max-width: 860px; margin: 20px auto 0; padding: 0 12px; gap: 6px; }
  .tab-btn { flex: 1; padding: 13px 8px; border: none; border-radius: 10px 10px 0 0; background: #cbd5e1; color: #334155; font-weight: bold; cursor: pointer; font-size: 0.9rem; transition: 0.2s; }
  .tab-btn.active { background: #fff; color: #1f4e78; box-shadow: 0 -2px 6px rgba(0,0,0,0.06); }

  .container { max-width: 860px; margin: 0 auto 35px; padding: 0 12px; }
  .card { background: #fff; padding: 22px; border-radius: 0 0 12px 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); display: none; }
  .card.active { display: block; }
  .card h3 { margin: 0 0 18px 0; color: #1f4e78; border-bottom: 2px solid #e2e8f0; padding-bottom: 10px; font-size: 1.15rem; }

  .row { display: flex; flex-wrap: wrap; gap: 14px; margin-bottom: 14px; }
  .col { flex: 1; min-width: 220px; }
  label { display: block; font-weight: bold; margin-bottom: 5px; font-size: 0.88rem; color: #334155; }
  input, textarea, select { width: 100%; padding: 11px 12px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 0.98rem; background: #f8fafc; transition: 0.2s; }
  input:focus, textarea:focus, select:focus { outline: none; border-color: #1f4e78; background: #fff; box-shadow: 0 0 0 3px rgba(31,78,120,0.1); }

  .calc-box { background: #eff6ff; border: 1px solid #bfdbfe; padding: 12px 15px; border-radius: 8px; margin: 14px 0; font-size: 0.92rem; color: #1e3a8a; line-height: 1.6; }
  .policy { background: #fffbeb; border: 1px solid #fcd34d; padding: 14px 16px; border-radius: 8px; margin: 16px 0; font-size: 0.86rem; line-height: 1.6; color: #451a03; }
  .policy strong.p-title { display: block; margin-bottom: 6px; font-size: 0.92rem; color: #92400e; }
  .policy ul { margin: 0; padding-inline-start: 20px; }
  .policy li { margin-bottom: 4px; }

  .chk { display: flex; align-items: center; gap: 10px; margin-top: 12px; padding-top: 10px; border-top: 1px dashed #fcd34d; font-weight: bold; color: #92400e; cursor: pointer; }
  .chk input { width: 20px; height: 20px; flex-shrink: 0; cursor: pointer; }

  .sig-wrap { border: 2px solid #1f4e78; border-radius: 8px; background: #fff; margin-top: 6px; overflow: hidden; }
  canvas { width: 100%; height: 155px; display: block; touch-action: none; background: #ffffff; cursor: crosshair; }
  .sig-bar { background: #f1f5f9; padding: 7px 12px; display: flex; justify-content: space-between; align-items: center; font-size: 0.82rem; color: #475569; border-top: 1px solid #cbd5e1; }
  .btn-clr { background: #64748b; color: #fff; border: none; padding: 6px 14px; border-radius: 5px; cursor: pointer; font-weight: bold; font-size: 0.82rem; }
  .btn-clr:hover { background: #475569; }

  .btn-main { width: 100%; padding: 15px; background: #1f4e78; color: #fff; border: none; border-radius: 8px; font-size: 1.05rem; font-weight: bold; cursor: pointer; margin-top: 14px; transition: 0.2s; }
  .btn-main:hover { opacity: 0.92; }
  .btn-green { background: #15803d; }
  .btn-orange { background: #d97706; }

  .log-box { background: #fff; padding: 20px; border-radius: 12px; margin-top: 22px; box-shadow: 0 4px 12px rgba(0,0,0,0.06); }
  .log-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; border-bottom: 1px solid #e2e8f0; padding-bottom: 10px; }
  .log-item { background: #f8fafc; border: 1px solid #e2e8f0; border-inline-start: 4px solid #1f4e78; padding: 12px; border-radius: 8px; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; font-size: 0.88rem; }
  .btn-sm { padding: 7px 14px; border: none; border-radius: 6px; color: #fff; font-weight: bold; cursor: pointer; font-size: 0.82rem; }

  #printArea { display: none; }
  @media print {
    body * { visibility: hidden; }
    #printArea, #printArea * { visibility: visible; }
    #printArea { display: block !important; position: absolute; left: 0; top: 0; width: 100%; padding: 15px; background: #fff; }
  }
</style>
</head>
<body dir="ltr">

<header>
  <h1>GETWAY AUTO CAR SERVICE & TIRE LLC</h1>
  <p>1541 Walcutt Rd, Columbus, OH 43228 | (614) 742-7037</p>
  <div class="lang-bar">
    <button type="button" class="lang-btn" onclick="setLang('en')">English</button>
    <button type="button" class="lang-btn" onclick="setLang('ar')">العربية</button>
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
      <div class="col"><label id="l_veh1">Vehicle (Year, Make, Model) *</label><input type="text" id="ci_veh"></div>
      <div class="col"><label id="l_vin1">VIN (17 Characters)</label><input type="text" id="ci_vin" maxlength="17"></div>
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
        <li><strong>Payment Terms:</strong> <strong>Cash = $0 fee</strong>. A <strong>4% fee</strong> applies to ALL non-cash payments (Credit/Debit Cards, Zelle, Venmo, Checks).</li>
        <li><strong>Storage / Parking Fee:</strong> <strong>$60.00/day</strong> starts after <strong>1 business day (24 hrs)</strong> from completion/estimate notice.</li>
        <li><strong>Warranty & Belongings:</strong> <strong>30-day</strong> labor warranty. Shop is not responsible for personal items left inside vehicle.</li>
      </ul>
      <label class="chk"><input type="checkbox" id="ci_chk"> <span id="c_txt1">I agree to all Shop Policies above and authorize diagnostic/test drives.</span></label>
    </div>
    <label id="s_lbl1">Customer Signature (Sign below) *</label>
    <div class="sig-wrap">
      <canvas id="pad1" width="600" height="155"></canvas>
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
      <div class="col"><label id="l_sub2">Subtotal Before Tax ($) *</label><input type="number" step="0.01" id="ap_sub" oninput="calcTab2()"></div>
      <div class="col">
        <label id="l_pay2">Payment Method</label>
        <select id="ap_pay" onchange="calcTab2()">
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
      <canvas id="pad2" width="600" height="155"></canvas>
      <div class="sig-bar">
        <span id="st2">Sign inside box</span>
        <button type="button" class="btn-clr" onclick="clearPad(2)">Clear / مسح</button>
      </div>
    </div>
    <button type="button" class="btn-main btn-green" id="b_sub2" onclick="submitTab2()">Approve Repair & Print Receipt</button>
  </div>

  <!-- TAB 3: PARTS DEPOSIT -->
  <div id="tab3" class="card">
    <h3 id="h3">Parts Order & 50% Deposit (Vehicle Not Left)</h3>
    <div class="row">
      <div class="col"><label id="l_name3">Customer Name *</label><input type="text" id="dp_name"></div>
      <div class="col"><label id="l_phone3">Phone Number *</label><input type="tel" id="dp_phone"></div>
    </div>
    <div class="row">
      <div class="col"><label id="l_veh3">Vehicle *</label><input type="text" id="dp_veh"></div>
      <div class="col"><label id="l_vin3">VIN (17 Characters) *</label><input type="text" id="dp_vin" maxlength="17"></div>
    </div>
    <div class="row">
      <div class="col"><label id="l_parts3">Ordered Parts Description *</label><input type="text" id="dp_parts"></div>
    </div>
    <div class="row">
      <div class="col"><label id="l_sub3">Parts Price Before Tax ($) *</label><input type="number" step="0.01" id="dp_sub" oninput="calcTab3(true)"></div>
      <div class="col"><label id="l_paid3">Deposit Paid (Min 50% w/ Tax) ($) *</label><input type="number" step="0.01" id="dp_paid" oninput="calcTab3(false)"></div>
      <div class="col">
        <label id="l_pay3">Payment Method *</label>
        <select id="dp_pay" onchange="calcTab3(false)">
          <option value="Cash">Cash ($0 Fee)</option>
          <option value="Non-Cash">Card / Zelle / Check (+4% Fee)</option>
        </select>
      </div>
    </div>
    <div class="calc-box" id="calc3_out">Price + 8% Tax: $0.00 | Min 50% Deposit: $0.00 | Charged Today (w/ Fee): $0.00 | Remaining Balance: $0.00</div>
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
      <canvas id="pad3" width="600" height="155"></canvas>
      <div class="sig-bar">
        <span id="st3">Sign inside box</span>
        <button type="button" class="btn-clr" onclick="clearPad(3)">Clear / مسح</button>
      </div>
    </div>
    <button type="button" class="btn-main btn-orange" id="b_sub3" onclick="submitTab3()">Confirm Deposit & Print Receipt</button>
  </div>

  <!-- RECORDS LOG -->
  <div class="log-box">
    <div class="log-header">
      <strong id="logTitle">Saved Shop Records</strong>
      <div>
        <button type="button" class="btn-sm" style="background:#107c41;" onclick="exportCSV()">Export Excel (.CSV)</button>
        <button type="button" class="btn-sm" style="background:#dc2626;" onclick="clearLogs()">Clear</button>
      </div>
    </div>
    <div id="logList"></div>
  </div>
</div>

<div id="printArea"></div>

<script>
var pads = {};
var signed = { 1: false, 2: false, 3: false };
var isAr = false;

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

function setLang(lang) {
  isAr = (lang === 'ar');
  document.body.dir = isAr ? 'rtl' : 'ltr';
  document.getElementById('t1').innerText = isAr ? '1. تسجيل الدخول' : '1. Check-In';
  document.getElementById('t2').innerText = isAr ? '2. الموافقة على التصليح' : '2. Repair Approval';
  document.getElementById('t3').innerText = isAr ? '3. طلب قطعة وديبوزت 50%' : '3. Parts Deposit (50%)';

  document.getElementById('h1').innerText = isAr ? 'تسجيل دخول الكاستمر واستلام السيارة' : 'Customer & Vehicle Check-In';
  document.getElementById('l_name1').innerText = isAr ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('l_phone1').innerText = isAr ? 'رقم الهاتف *' : 'Phone Number *';
  document.getElementById('l_veh1').innerText = isAr ? 'نوع وموديل السيارة *' : 'Vehicle (Year, Make, Model) *';
  document.getElementById('l_vin1').innerText = isAr ? 'رقم الشاصي (VIN)' : 'VIN (17 Characters)';
  document.getElementById('l_ins1').innerText = isAr ? 'شركة التأمين ورقم المطالبة' : 'Insurance & Claim #';
  document.getElementById('l_mile1').innerText = isAr ? 'عداد المسافات / رقم اللوحة' : 'Mileage / License Plate #';
  document.getElementById('l_note1').innerText = isAr ? 'وصف العطل وحالة السيارة عند الاستلام *' : 'Problem Description & Pre-Existing Condition *';
  document.getElementById('p_hdr1').innerText = isAr ? 'قوانين الورشة (ولاية أوهايو):' : 'Shop Policies & Ohio Consumer Notice:';
  document.getElementById('p_ul1').innerHTML = isAr ?
    '<li><strong>أجور الفحص والتفكيك:</strong> $150.00 للساعة + ضريبة 8% (تُخصم من الفاتورة عند الموافقة على التصليح).</li>' +
    '<li><strong>قوانين الدفع:</strong> <strong>الدفع كاش بدون أي رسوم ($0)</strong>. تُطبق <strong>عمولة 4%</strong> على جميع طرق الدفع الأخرى (بطاقة، Zelle، شيك).</li>' +
    '<li><strong>رسوم الباركنك:</strong> <strong>$60.00 لليوم</strong> بعد مرور <strong>يوم عمل واحد (24 ساعة)</strong> من إبلاغ الكاستمر بانتهاء التصليح.</li>' +
    '<li><strong>الضمان والمقتنيات:</strong> ضمان شغل اليد <strong>30 يوماً</strong>. الورشة غير مسؤولة عن الأغراض الشخصية داخل السيارة.</li>' :
    '<li><strong>Diagnostic / Teardown Fee:</strong> $150.00/hr + 8% Ohio Tax (credited toward repair if approved).</li>' +
    '<li><strong>Payment Terms:</strong> <strong>Cash = $0 fee</strong>. A <strong>4% fee</strong> applies to ALL non-cash payments (Credit/Debit Cards, Zelle, Venmo, Checks).</li>' +
    '<li><strong>Storage / Parking Fee:</strong> <strong>$60.00/day</strong> starts after <strong>1 business day (24 hrs)</strong> from completion/estimate notice.</li>' +
    '<li><strong>Warranty & Belongings:</strong> <strong>30-day</strong> labor warranty. Shop is not responsible for personal items left inside vehicle.</li>';
  document.getElementById('c_txt1').innerText = isAr ? 'أوافق على جميع قوانين الورشة أعلاه وأفوّض الفحص وتجربة القيادة.' : 'I agree to all Shop Policies above and authorize diagnostic/test drives.';
  document.getElementById('s_lbl1').innerText = isAr ? 'توقيع الكاستمر (وقّع داخل المربع) *' : 'Customer Signature (Sign below) *';
  document.getElementById('b_sub1').innerText = isAr ? 'حفظ التسجيل وطباعة الإيصال' : 'Submit Check-In & Print Receipt';

  document.getElementById('h2').innerText = isAr ? 'الموافقة على تقدير التصليح (شامل ضريبة 8%)' : 'Repair Estimate Authorization';
  document.getElementById('l_name2').innerText = isAr ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('l_est2').innerText = isAr ? 'رقم التقدير أو الفاتورة *' : 'Estimate / Invoice # *';
  document.getElementById('l_veh2').innerText = isAr ? 'السيارة *' : 'Vehicle *';
  document.getElementById('l_sub2').innerText = isAr ? 'المبلغ قبل الضريبة ($) *' : 'Subtotal Before Tax ($) *';
  document.getElementById('l_pay2').innerText = isAr ? 'طريقة الدفع' : 'Payment Method';
  document.getElementById('c_txt2').innerText = isAr ? 'أوافق على التصليح مع ضريبة 8% وعلى شروط الدفع والباركنك (60$/يوم) وضمان 30 يوماً.' : 'I authorize the repairs and agree to the total and terms above.';
  document.getElementById('s_lbl2').innerText = isAr ? 'توقيع الكاستمر للموافقة *' : 'Customer Signature (Sign below) *';
  document.getElementById('b_sub2').innerText = isAr ? 'تأكيد الموافقة وطباعة الإيصال' : 'Approve Repair & Print Receipt';

  document.getElementById('h3').innerText = isAr ? 'طلب قطعة ودفع ديبوزت 50% (بدون ترك السيارة)' : 'Parts Order & 50% Deposit (Vehicle Not Left)';
  document.getElementById('l_name3').innerText = isAr ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('l_phone3').innerText = isAr ? 'رقم الهاتف *' : 'Phone Number *';
  document.getElementById('l_veh3').innerText = isAr ? 'السيارة *' : 'Vehicle *';
  document.getElementById('l_vin3').innerText = isAr ? 'رقم الشاصي (VIN) *' : 'VIN (17 Characters) *';
  document.getElementById('l_parts3').innerText = isAr ? 'القطع المطلوبة *' : 'Ordered Parts Description *';
  document.getElementById('l_sub3').innerText = isAr ? 'سعر القطع قبل الضريبة ($) *' : 'Parts Price Before Tax ($) *';
  document.getElementById('l_paid3').innerText = isAr ? 'الديبوزت المدفوع (50% شامل الضريبة) *' : 'Deposit Paid (Min 50% w/ Tax) ($) *';
  document.getElementById('l_pay3').innerText = isAr ? 'طريقة الدفع *' : 'Payment Method *';
  document.getElementById('c_txt3').innerText = isAr ? 'أوافق على دفع ديبوزت 50% كحد أدنى وإحضار السيارة خلال 3 أيام عمل وعمولة 4% لغير الكاش.' : 'I agree to the 50% Deposit & 3-Business-Day drop-off terms.';
  document.getElementById('s_lbl3').innerText = isAr ? 'توقيع الكاستمر *' : 'Customer Signature (Sign below) *';
  document.getElementById('b_sub3').innerText = isAr ? 'تأكيد الديبوزت وطباعة الإيصال' : 'Confirm Deposit & Print Receipt';
  document.getElementById('logTitle').innerText = isAr ? 'سجل المحل والتواقيع المحفوظة' : 'Saved Shop Records';
}

function calcTab2() {
  var sub = parseFloat(document.getElementById('ap_sub').value) || 0;
  var tax = sub * 0.08;
  var withTax = sub + tax;
  var isCash = document.getElementById('ap_pay').value === 'Cash';
  var fee = isCash ? 0 : (withTax * 0.04);
  var grand = withTax + fee;
  document.getElementById('calc2_out').innerHTML =
    'Subtotal: <strong>$' + sub.toFixed(2) + '</strong> | Ohio Tax (8%): <strong>$' + tax.toFixed(2) +
    '</strong> | Total w/ Tax: <strong>$' + withTax.toFixed(2) + '</strong> | Fee (4%): <strong>$' + fee.toFixed(2) +
    '</strong> | Final Total: <strong>$' + grand.toFixed(2) + '</strong>';
}

function calcTab3(autoFill) {
  var sub = parseFloat(document.getElementById('dp_sub').value) || 0;
  var tax = sub * 0.08;
  var withTax = sub + tax;
  var minDep = withTax * 0.50;
  var paidInput = document.getElementById('dp_paid');
  if (autoFill && sub > 0) paidInput.value = minDep.toFixed(2);
  var paid = parseFloat(paidInput.value) || 0;
  var isCash = document.getElementById('dp_pay').value === 'Cash';
  var fee = isCash ? 0 : (paid * 0.04);
  var charged = paid + fee;
  var bal = Math.max(0, withTax - paid);
  document.getElementById('calc3_out').innerHTML =
    'Price + 8% Tax: <strong>$' + withTax.toFixed(2) + '</strong> | Min 50% Deposit: <strong>$' + minDep.toFixed(2) +
    '</strong> | Charged Today (w/ Fee): <strong>$' + charged.toFixed(2) + '</strong> | Balance: <strong>$' + bal.toFixed(2) + '</strong>';
}

function getRecords() {
  try { return JSON.parse(localStorage.getItem('getway_records_final') || '[]'); }
  catch (e) { return []; }
}

function saveRecord(rec) {
  var arr = getRecords();
  arr.unshift(rec);
  try { localStorage.setItem('getway_records_final', JSON.stringify(arr)); } catch (e) {}
  renderRecords();
}

function renderRecords() {
  var arr = getRecords();
  var list = document.getElementById('logList');
  if (!arr.length) {
    list.innerHTML = '<p style="color:#64748b;font-size:0.86rem;">No records saved yet.</p>';
    return;
  }
  var html = '';
  for (var i = 0; i < arr.length; i++) {
    var r = arr[i];
    html += '<div class="log-item"><div><strong>[' + r.type + '] ' + r.name + '</strong> — ' + r.veh + ' (' + r.time + ')<br><small style="color:#475569;">' + r.info + '</small></div>' +
            '<button type="button" class="btn-sm" style="background:#334155;" onclick="printRecord(' + i + ')">Print / PDF</button></div>';
  }
  list.innerHTML = html;
}

function printRecord(idx) {
  var r = getRecords()[idx];
  if (!r) return;
  document.getElementById('printArea').innerHTML =
    '<div style="border:2px solid #1f4e78;padding:20px;max-width:700px;margin:0 auto;font-family:Arial,sans-serif;">' +
    '<h2 style="margin:0;color:#1f4e78;text-align:center;">GETWAY AUTO CAR SERVICE & TIRE LLC</h2>' +
    '<p style="text-align:center;margin:4px 0 12px 0;font-size:10pt;">1541 Walcutt Rd, Columbus, OH 43228 | (614) 742-7037</p>' +
    '<h3 style="background:#1f4e78;color:#fff;padding:6px;text-align:center;margin:0 0 12px 0;">' + r.type + ' RECEIPT</h3>' +
    '<p style="font-size:10pt;"><strong>Date:</strong> ' + r.time + ' &nbsp;|&nbsp; <strong>Customer:</strong> ' + r.name + '</p>' +
    '<p style="font-size:10pt;"><strong>Vehicle:</strong> ' + r.veh + '</p>' +
    '<p style="font-size:10pt;"><strong>Details:</strong> ' + r.info + '</p>' +
    '<hr style="border:0;border-top:1px solid #cbd5e1;margin:12px 0;">' +
    '<p style="font-size:8.5pt;color:#334155;line-height:1.4;"><strong>Agreed Shop Policies:</strong> Diagnostic/Teardown $150/hr + 8% Tax. Cash = $0 fee; 4% fee on ALL non-cash payments. Parts Order: 50% min deposit & 3 business days drop-off (20% restocking fee). Storage: $60/day after 1 business day. Labor Warranty: 30 days.</p>' +
    '<p style="font-size:10pt;margin-top:12px;"><strong>Customer Signature:</strong></p>' +
    '<img src="' + r.sig + '" style="border:1px solid #94a3b8;max-height:90px;" />' +
    '</div>';
  window.print();
}

function sendEmail(subj, msg) {
  fetch('https://formsubmit.co/ajax/getway.service@gmail.com', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ _subject: subj, message: msg })
  }).catch(function(){});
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
  var name = document.getElementById('ap_name').value.trim();
  var est = document.getElementById('ap_est').value.trim();
  var veh = document.getElementById('ap_veh').value.trim();
  var sub = parseFloat(document.getElementById('ap_sub').value) || 0;
  if (!name || !est || !veh || sub <= 0) { alert('Please fill all required (*) fields.'); return; }
  if (!document.getElementById('ap_chk').checked) { alert('Please check the authorization box.'); return; }
  if (!signed[2]) { alert('Please sign inside the signature box.'); return; }

  var tax = sub * 0.08;
  var withTax = sub + tax;
  var isCash = document.getElementById('ap_pay').value === 'Cash';
  var fee = isCash ? 0 : (withTax * 0.04);
  var grand = withTax + fee;

  var info = 'Est #: ' + est + ' | Sub: $' + sub.toFixed(2) + ' | Tax (8%): $' + tax.toFixed(2) +
             ' | Total w/ Tax: $' + withTax.toFixed(2) + ' | Fee: $' + fee.toFixed(2) + ' | Final: $' + grand.toFixed(2);
  var sig = pads[2].canvas.toDataURL();
  saveRecord({ type: 'APPROVAL', name: name, veh: veh, time: new Date().toLocaleString(), info: info, sig: sig });
  sendEmail('REPAIR APPROVED: ' + name + ' - Est #' + est, info);
  clearPad(2);
  printRecord(0);
}

function submitTab3() {
  var name = document.getElementById('dp_name').value.trim();
  var phone = document.getElementById('dp_phone').value.trim();
  var veh = document.getElementById('dp_veh').value.trim();
  var vin = document.getElementById('dp_vin').value.trim();
  var parts = document.getElementById('dp_parts').value.trim();
  var sub = parseFloat(document.getElementById('dp_sub').value) || 0;
  var paid = parseFloat(document.getElementById('dp_paid').value) || 0;

  var tax = sub * 0.08;
  var withTax = sub + tax;
  var minDep = withTax * 0.50;

  if (!name || !phone || !veh || !vin || !parts || sub <= 0) { alert('Please fill all required (*) fields.'); return; }
  if (paid < minDep - 0.01) { alert('Minimum 50% deposit (including 8% tax) is $' + minDep.toFixed(2)); return; }
  if (!document.getElementById('dp_chk').checked) { alert('Please check the agreement box.'); return; }
  if (!signed[3]) { alert('Please sign inside the signature box.'); return; }

  var isCash = document.getElementById('dp_pay').value === 'Cash';
  var fee = isCash ? 0 : (paid * 0.04);
  var charged = paid + fee;
  var bal = Math.max(0, withTax - paid);

  var info = 'Phone: ' + phone + ' | VIN: ' + vin + ' | Parts: ' + parts + ' | Price+8%Tax: $' + withTax.toFixed(2) +
             ' | Paid: $' + paid.toFixed(2) + ' (+$' + fee.toFixed(2) + ' fee = $' + charged.toFixed(2) + ') | Bal: $' + bal.toFixed(2);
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
  var blob = new Blob(['\uFEFF' + lines.join('\n')], { type: 'text/csv;charset=utf-8;' });
  var a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'GETWAY_Shop_Records.csv';
  a.click();
}

function clearLogs() {
  if (confirm('Clear all saved records?')) {
    localStorage.removeItem('getway_records_final');
    renderRecords();
  }
}

renderRecords();
</script>
</body>
</html>
