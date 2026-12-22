<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>GETWAY AUTO CAR SERVICE & TIRE LLC</title>
<style>
  :root {
    --theme-color: #1f4e78;
  }
  * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
  body { margin: 0; padding: 0; background: #eef2f6; color: #1e293b; }
  header { background: var(--theme-color); color: #fff; padding: 18px 15px; text-align: center; box-shadow: 0 3px 10px rgba(0,0,0,0.15); }
  #logoImg { max-height: 75px; max-width: 240px; display: none; margin: 0 auto 10px; border-radius: 8px; background: #fff; padding: 4px; object-fit: contain; }
  header h1 { margin: 0 0 5px 0; font-size: 1.4rem; letter-spacing: 0.4px; }
  header p { margin: 0 0 12px 0; font-size: 0.88rem; color: #e2e8f0; }

  .top-controls { display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 8px; margin-top: 8px; }
  .ctrl-btn { background: #fff; color: var(--theme-color); border: none; padding: 7px 14px; border-radius: 20px; font-weight: bold; cursor: pointer; font-size: 0.84rem; text-decoration: none; display: inline-flex; align-items: center; gap: 5px; }
  .ctrl-btn:hover { opacity: 0.9; }
  .review-btn { background: #facc15; color: #1e293b; }
  .color-wrap { background: rgba(255,255,255,0.15); padding: 4px 10px; border-radius: 20px; display: inline-flex; align-items: center; gap: 6px; font-size: 0.82rem; }
  .color-wrap input[type="color"] { border: none; width: 24px; height: 24px; cursor: pointer; background: none; padding: 0; }

  .tabs { display: flex; max-width: 860px; margin: 18px auto 0; padding: 0 12px; gap: 6px; }
  .tab-btn { flex: 1; padding: 13px 6px; border: none; border-radius: 10px 10px 0 0; background: #cbd5e1; color: #334155; font-weight: bold; cursor: pointer; font-size: 0.88rem; }
  .tab-btn.active { background: #fff; color: var(--theme-color); box-shadow: 0 -2px 6px rgba(0,0,0,0.06); }

  .container { max-width: 860px; margin: 0 auto 35px; padding: 0 12px; }
  .card { background: #fff; padding: 20px; border-radius: 0 0 12px 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); display: none; }
  .card.active { display: block; }
  .card h3 { margin: 0 0 16px 0; color: var(--theme-color); border-bottom: 2px solid #e2e8f0; padding-bottom: 9px; font-size: 1.12rem; }

  .row { display: flex; flex-wrap: wrap; gap: 12px; margin-bottom: 12px; }
  .col { flex: 1; min-width: 215px; }
  label { display: block; font-weight: 600; margin-bottom: 4px; font-size: 0.87rem; color: #334155; }
  input, textarea, select { width: 100%; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 7px; font-size: 0.96rem; background: #f8fafc; }
  input:focus, textarea:focus, select:focus { outline: none; border-color: var(--theme-color); background: #fff; }

  .vin-group { display: flex; gap: 6px; align-items: stretch; }
  .vin-group input { flex: 1; text-transform: uppercase; font-family: monospace; letter-spacing: 0.5px; }
  .btn-scan { background: var(--theme-color); color: #fff; border: none; border-radius: 7px; padding: 0 12px; font-weight: bold; cursor: pointer; font-size: 0.84rem; display: inline-flex; align-items: center; gap: 4px; white-space: nowrap; }
  .btn-scan:hover { opacity: 0.9; }
  .vin-status { display: block; font-size: 0.78rem; margin-top: 3px; min-height: 16px; color: #0369a1; font-weight: 600; }

  .calc-box { background: #eff6ff; border: 2px solid #93c5fd; padding: 12px 14px; border-radius: 8px; margin: 12px 0; font-size: 0.96rem; color: #1e3a8a; line-height: 1.65; }
  .policy { background: #fffbeb; border: 1px solid #fcd34d; padding: 12px 15px; border-radius: 8px; margin: 14px 0; font-size: 0.85rem; line-height: 1.55; color: #451a03; }
  .policy strong.p-title { display: block; margin-bottom: 5px; font-size: 0.9rem; color: #92400e; }
  .policy ul { margin: 0; padding-inline-start: 20px; }
  .policy li { margin-bottom: 4px; }

  .chk { display: flex; align-items: center; gap: 9px; margin-top: 10px; padding-top: 9px; border-top: 1px dashed #fcd34d; font-weight: bold; color: #92400e; cursor: pointer; }
  .chk input { width: 20px; height: 20px; flex-shrink: 0; cursor: pointer; }

  .sig-wrap { border: 2px solid var(--theme-color); border-radius: 8px; background: #fff; margin-top: 5px; overflow: hidden; }
  canvas { width: 100%; height: 150px; display: block; touch-action: none; background: #ffffff; cursor: crosshair; }
  .sig-bar { background: #f1f5f9; padding: 6px 12px; display: flex; justify-content: space-between; align-items: center; font-size: 0.8rem; color: #475569; border-top: 1px solid #cbd5e1; }
  .btn-clr { background: #64748b; color: #fff; border: none; padding: 5px 13px; border-radius: 5px; cursor: pointer; font-weight: bold; font-size: 0.8rem; }

  .btn-main { width: 100%; padding: 14px; background: var(--theme-color); color: #fff; border: none; border-radius: 8px; font-size: 1.02rem; font-weight: bold; cursor: pointer; margin-top: 12px; }
  .btn-green { background: #15803d; }
  .btn-orange { background: #d97706; }

  .log-box { background: #fff; padding: 18px; border-radius: 12px; margin-top: 20px; box-shadow: 0 4px 12px rgba(0,0,0,0.06); }
  .log-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; border-bottom: 1px solid #e2e8f0; padding-bottom: 9px; flex-wrap: wrap; gap: 8px; }
  .litem { background: #f8fafc; border: 1px solid #e2e8f0; border-inline-start: 4px solid var(--theme-color); padding: 11px; border-radius: 8px; margin-bottom: 9px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; font-size: 0.86rem; }
  .bsm { padding: 6px 13px; border: none; border-radius: 5px; color: #fff; font-weight: bold; cursor: pointer; font-size: 0.8rem; }
  .btn-sm { padding: 6px 13px; border: none; border-radius: 5px; color: #fff; font-weight: bold; cursor: pointer; font-size: 0.8rem; }

  /* VIN Scanner Modal */
  #scanModal { display: none; position: fixed; inset: 0; background: rgba(15,23,42,0.85); z-index: 9999; align-items: center; justify-content: center; padding: 15px; }
  #scanModal.open { display: flex; }
  .scan-box { background: #fff; border-radius: 12px; max-width: 480px; width: 100%; padding: 16px; text-align: center; box-shadow: 0 10px 25px rgba(0,0,0,0.3); }
  .scan-box h4 { margin: 0 0 10px; color: var(--theme-color); font-size: 1.05rem; }
  .video-wrap { position: relative; width: 100%; background: #000; border-radius: 8px; overflow: hidden; aspect-ratio: 4/3; }
  #scanVideo { width: 100%; height: 100%; object-fit: cover; display: block; }
  .scan-guide { position: absolute; left: 8%; right: 8%; top: 38%; height: 24%; border: 2px solid #22c55e; border-radius: 6px; box-shadow: 0 0 0 9999px rgba(0,0,0,0.45); pointer-events: none; }
  #scanMsg { font-size: 0.84rem; color: #334155; margin: 10px 0; min-height: 20px; }
  .scan-actions { display: flex; gap: 8px; justify-content: center; flex-wrap: wrap; }
  .btn-close-scan { background: #dc2626; color: #fff; border: none; padding: 9px 18px; border-radius: 7px; font-weight: bold; cursor: pointer; }

  #pArea { display: none; }
  @media print {
    body { background: #fff !important; }
    header, .tabs, .container, #scanModal { display: none !important; }
    #pArea { display: block !important; width: 100%; padding: 10px; background: #fff !important; color: #000 !important; }
    * { -webkit-print-color-adjust: exact !important; print-color-adjust: exact !important; }
  }
</style>
</head>
<body dir="ltr">

<header>
  <img id="logoImg" alt="Shop Logo">
  <h1>GETWAY AUTO CAR SERVICE & TIRE LLC</h1>
  <p>1541 Walcutt Rd, Columbus, OH 43228 | (614) 742-7037</p>
  <div class="top-controls">
    <button type="button" class="ctrl-btn" onclick="setLang('en')">English</button>
    <button type="button" class="ctrl-btn" onclick="setLang('ar')">العربية</button>
    <a class="ctrl-btn review-btn" id="googleReviewLink" href="https://www.google.com/maps/search/?api=1&query=Get+way+auto+car+service+and+tire+LLC+1541+Walcutt+Rd+Columbus+OH+43228" target="_blank">⭐ Rate Us on Google</a>
    <label class="ctrl-btn" style="cursor:pointer;">
      📷 Logo <input type="file" accept="image/*" style="display:none;" onchange="uploadLogo(event)">
    </label>
    <div class="color-wrap">
      <span>🎨 Color:</span>
      <input type="color" id="colorPicker" value="#1f4e78" onchange="changeColor(this.value)">
    </div>
  </div>
</header>

<div class="tabs">
  <button type="button" class="tab-btn active" id="tb1" onclick="showTab(1)">1. Check-In</button>
  <button type="button" class="tab-btn" id="tb2" onclick="showTab(2)">2. Repair Approval</button>
  <button type="button" class="tab-btn" id="tb3" onclick="showTab(3)">3. Parts Deposit (50%)</button>
</div>

<div class="container">
  <!-- TAB 1 -->
  <div id="tab1" class="card active">
    <h3 id="h1">Customer & Vehicle Check-In</h3>
    <div class="row">
      <div class="col"><label id="ln1">Customer Name *</label><input type="text" id="ci_n"></div>
      <div class="col"><label id="lp1">Phone Number *</label><input type="tel" id="ci_p"></div>
    </div>
    <div class="row">
      <div class="col"><label id="lv1">Vehicle (Year, Make, Model) *</label><input type="text" id="ci_v"></div>
      <div class="col">
        <label id="lvin1">VIN (17 Characters)</label>
        <div class="vin-group">
          <input type="text" id="ci_vin" maxlength="17" placeholder="Enter or Scan 17-char VIN">
          <button type="button" class="btn-scan" id="scb1" onclick="startVinScan('ci')">📷 Scan</button>
        </div>
        <small class="vin-status" id="ci_vin_st"></small>
      </div>
    </div>
    <div class="row">
      <div class="col"><label id="li1">Insurance & Claim #</label><input type="text" id="ci_ins"></div>
      <div class="col"><label id="lm1">Mileage / License Plate #</label><input type="text" id="ci_m"></div>
    </div>
    <div class="row">
      <div class="col"><label id="lno1">Problem Description & Condition *</label><textarea id="ci_no" rows="2"></textarea></div>
    </div>
    <div class="policy">
      <strong class="p-title" id="ph1">Shop Policies & Ohio Consumer Notice:</strong>
      <ul id="pu1">
        <li><strong>Diagnostic / Teardown Fee:</strong> $150.00/hr + 8% Ohio Tax (credited toward repair if approved).</li>
        <li><strong>Payment Terms:</strong> <strong>Cash = $0 fee</strong>. A <strong>4% fee</strong> applies to ALL non-cash payments (Cards, Zelle, Venmo, Checks).</li>
        <li><strong>Storage / Parking Fee:</strong> <strong>$60.00/day</strong> starts after <strong>1 business day (24 hrs)</strong> from completion notice.</li>
        <li><strong>Warranty & Belongings:</strong> <strong>30-day</strong> labor warranty. Shop is not responsible for personal items left in vehicle.</li>
      </ul>
      <label class="chk"><input type="checkbox" id="ci_c"> <span id="ct1">I agree to all Shop Policies above and authorize diagnostic/test drives.</span></label>
    </div>
    <label id="sl1">Customer Signature *</label>
    <div class="sig-wrap">
      <canvas id="pad1" width="600" height="150"></canvas>
      <div class="sig-bar"><span id="st1">Sign inside box</span><button type="button" class="btn-clr" onclick="clr(1)">Clear / مسح</button></div>
    </div>
    <button type="button" class="btn-main" id="bs1" onclick="sub1()">Submit Check-In & Print Receipt</button>
  </div>

  <!-- TAB 2 -->
  <div id="tab2" class="card">
    <h3 id="h2">Repair Estimate Authorization</h3>
    <div class="row">
      <div class="col"><label id="ln2">Customer Name *</label><input type="text" id="ap_n"></div>
      <div class="col"><label id="le2">Estimate / Invoice # *</label><input type="text" id="ap_e"></div>
    </div>
    <div class="row">
      <div class="col"><label id="lv2">Vehicle *</label><input type="text" id="ap_v"></div>
      <div class="col"><label id="ls2">Subtotal Before Tax ($) *</label><input type="text" inputmode="decimal" id="ap_s" placeholder="0.00"></div>
      <div class="col">
        <label id="lpay2">Payment Method</label>
        <select id="ap_pm">
          <option value="Cash">Cash ($0 Fee)</option>
          <option value="Card">Card / Zelle / Check (+4% Fee)</option>
        </select>
      </div>
    </div>
    <div class="calc-box" id="out2">Subtotal: <b>$0.00</b> | Tax (8%): <b>$0.00</b> | Total w/ Tax: <b>$0.00</b> | Fee (4%): <b>$0.00</b> | Final Total: <b>$0.00</b></div>
    <div class="policy">
      <strong class="p-title" id="ph2">Authorization Terms:</strong>
      <ul id="pu2">
        <li>I authorize GETWAY AUTO CAR SERVICE to perform repairs above (Ohio 10% variance rule).</li>
        <li>20% restocking fee on canceled special orders. <strong>Cash = $0 fee; 4% fee</strong> on all non-cash payments.</li>
        <li>Storage Fee: <strong>$60.00/day</strong> after <strong>1 business day</strong>. Labor Warranty: <strong>30 days</strong>.</li>
      </ul>
      <label class="chk"><input type="checkbox" id="ap_c"> <span id="ct2">I authorize repairs and agree to terms above.</span></label>
    </div>
    <label id="sl2">Customer Signature *</label>
    <div class="sig-wrap">
      <canvas id="pad2" width="600" height="150"></canvas>
      <div class="sig-bar"><span id="st2">Sign inside box</span><button type="button" class="btn-clr" onclick="clr(2)">Clear / مسح</button></div>
    </div>
    <button type="button" class="btn-main btn-green" id="bs2" onclick="sub2()">Approve Repair & Print Receipt</button>
  </div>

  <!-- TAB 3 -->
  <div id="tab3" class="card">
    <h3 id="h3">Parts Order & 50% Deposit (Vehicle Not Left)</h3>
    <div class="row">
      <div class="col"><label id="ln3">Customer Name *</label><input type="text" id="dp_n"></div>
      <div class="col"><label id="lp3">Phone Number *</label><input type="tel" id="dp_p"></div>
    </div>
    <div class="row">
      <div class="col"><label id="lv3">Vehicle *</label><input type="text" id="dp_v"></div>
      <div class="col">
        <label id="lvin3">VIN (17 Characters) *</label>
        <div class="vin-group">
          <input type="text" id="dp_vin" maxlength="17" placeholder="Enter or Scan 17-char VIN">
          <button type="button" class="btn-scan" id="scb3" onclick="startVinScan('dp')">📷 Scan</button>
        </div>
        <small class="vin-status" id="dp_vin_st"></small>
      </div>
    </div>
    <div class="row">
      <div class="col"><label id="lpt3">Ordered Parts *</label><input type="text" id="dp_pt"></div>
    </div>
    <div class="row">
      <div class="col"><label id="ls3">Parts Price Before Tax ($) *</label><input type="text" inputmode="decimal" id="dp_s" placeholder="0.00"></div>
      <div class="col"><label id="lpd3">Deposit Paid (Min 50% w/ Tax) ($) *</label><input type="text" inputmode="decimal" id="dp_pd" placeholder="0.00"></div>
      <div class="col">
        <label id="lpay3">Payment Method *</label>
        <select id="dp_pm">
          <option value="Cash">Cash ($0 Fee)</option>
          <option value="Card">Card / Zelle / Check (+4% Fee)</option>
        </select>
      </div>
    </div>
    <div class="calc-box" id="out3">Price + 8% Tax: <b>$0.00</b> | Min 50% Deposit: <b>$0.00</b> | Balance: <b>$0.00</b> | Charged Today: <b>$0.00</b></div>
    <div class="policy">
      <strong class="p-title" id="ph3">Special Order & Deposit Terms:</strong>
      <ul id="pu3">
        <li>Minimum <strong>50% deposit</strong> (w/ 8% Ohio tax) required before ordering parts without vehicle.</li>
        <li>Customer must bring vehicle within <strong>3 business days</strong> of parts arrival, or a <strong>20% restocking/cancellation fee</strong> applies.</li>
        <li><strong>Cash = $0 fee; 4% fee</strong> on non-cash. <strong>30-day</strong> labor warranty.</li>
      </ul>
      <label class="chk"><input type="checkbox" id="dp_c"> <span id="ct3">I agree to 50% Deposit & 3-Business-Day drop-off terms.</span></label>
    </div>
    <label id="sl3">Customer Signature *</label>
    <div class="sig-wrap">
      <canvas id="pad3" width="600" height="150"></canvas>
      <div class="sig-bar"><span id="st3">Sign inside box</span><button type="button" class="btn-clr" onclick="clr(3)">Clear / مسح</button></div>
    </div>
    <button type="button" class="btn-main btn-orange" id="bs3" onclick="sub3()">Confirm Deposit & Print Receipt</button>
  </div>

  <!-- RECORDS LOG -->
  <div class="log-box">
    <div class="log-header">
      <strong id="ltitle" style="color:var(--theme-color); font-size:1.05rem;">Saved Shop Records</strong>
      <div style="display:flex; gap:6px;">
        <button type="button" class="btn-sm" style="background:#15803d;" onclick="expCSV()">Export Excel (.CSV)</button>
        <button type="button" class="btn-sm" style="background:#dc2626;" onclick="clrAll()">Clear</button>
      </div>
    </div>
    <div id="llist"></div>
  </div>
</div>

<!-- VIN BARCODE SCANNER MODAL -->
<div id="scanModal">
  <div class="scan-box">
    <h4 id="scanTitle">Scan Vehicle VIN Barcode</h4>
    <div class="video-wrap">
      <video id="scanVideo" playsinline autoplay muted></video>
      <div class="scan-guide"></div>
    </div>
    <p id="scanMsg">Point camera at the VIN barcode on door jamb or windshield...</p>
    <div class="scan-actions">
      <button type="button" class="btn-close-scan" onclick="stopVinScan()">Close / إغلاق</button>
    </div>
  </div>
</div>

<div id="pArea"></div>

<script>
var GOOGLE_MAPS_URL = "https://www.google.com/maps/search/?api=1&query=Get+way+auto+car+service+and+tire+LLC+1541+Walcutt+Rd+Columbus+OH+43228";
var pads = {}, ok = {1:false, 2:false, 3:false}, ar = false;
var scanStream = null, scanTimer = null, scanTarget = 'ci';

function cleanNum(val) {
  if (!val) return 0;
  var s = String(val);
  var map = {'٠':'0','١':'1','٢':'2','٣':'3','٤':'4','٥':'5','٦':'6','٧':'7','٨':'8','٩':'9','۰':'0','۱':'1','۲':'2','۳':'3','۴':'4','۵':'5','۶':'6','۷':'7','۸':'8','۹':'9'};
  s = s.replace(/[٠-٩۰-۹]/g, function(m) { return map[m]; });
  s = s.replace(/[^0-9.]/g, '');
  return parseFloat(s) || 0;
}

/* VIN DECODER (NHTSA FREE API) */
function cleanVinText(raw) {
  if (!raw) return '';
  var s = String(raw).toUpperCase().replace(/[^A-Z0-9]/g, '');
  if (s.length === 18 && s.charAt(0) === 'I') s = s.substring(1);
  return s.substring(0, 17);
}

function decodeVin(prefix) {
  var vinInput = document.getElementById(prefix + '_vin');
  var vehInput = document.getElementById(prefix + '_v');
  var stEl = document.getElementById(prefix + '_vin_st');
  var vin = cleanVinText(vinInput.value);
  vinInput.value = vin;

  if (vin.length < 17) {
    stEl.innerText = vin.length > 0 ? (vin.length + '/17') : '';
    return;
  }

  stEl.style.color = '#0369a1';
  stEl.innerText = ar ? 'جاري جلب بيانات السيارة...' : 'Decoding VIN...';

  fetch('https://vpic.nhtsa.dot.gov/api/vehicles/DecodeVinValues/' + vin + '?format=json')
    .then(function(res) { return res.json(); })
    .then(function(data) {
      if (data && data.Results && data.Results[0]) {
        var r = data.Results[0];
        var yr = r.ModelYear || '';
        var mk = r.Make || '';
        var md = r.Model || '';
        var trim = r.Trim || '';
        var info = [yr, mk, md, trim].filter(Boolean).join(' ').trim();
        if (info) {
          vehInput.value = info;
          stEl.style.color = '#15803d';
          stEl.innerText = (ar ? '✓ تم التعرف: ' : '✓ Vehicle: ') + info;
        } else {
          stEl.style.color = '#b45309';
          stEl.innerText = ar ? 'لم يتم العثور على تفاصيل، أدخل السيارة يدوياً' : 'VIN not found, enter vehicle manually';
        }
      }
    })
    .catch(function() {
      stEl.style.color = '#b45309';
      stEl.innerText = ar ? 'تعذر الاتصال لفك الشاصي' : 'Could not reach VIN decoder';
    });
}

document.getElementById('ci_vin').addEventListener('input', function() { decodeVin('ci'); });
document.getElementById('dp_vin').addEventListener('input', function() { decodeVin('dp'); });

/* VIN CAMERA BARCODE SCANNER */
function startVinScan(prefix) {
  scanTarget = prefix;
  var modal = document.getElementById('scanModal');
  var video = document.getElementById('scanVideo');
  var msg = document.getElementById('scanMsg');
  document.getElementById('scanTitle').innerText = ar ? 'امسح باركود رقم الشاصي (VIN)' : 'Scan Vehicle VIN Barcode';
  msg.innerText = ar ? 'وجّه الكاميرا نحو باركود الشاصي على الباب أو الزجاج...' : 'Point camera at VIN barcode on door jamb or windshield...';
  modal.classList.add('open');

  if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
    msg.innerText = ar ? 'المتصفح لا يدعم الكاميرا هنا (يجب فتح الصفحة عبر رابط HTTPS).' : 'Camera requires HTTPS link or supported mobile browser.';
    return;
  }

  navigator.mediaDevices.getUserMedia({ video: { facingMode: { ideal: 'environment' } }, audio: false })
    .then(function(stream) {
      scanStream = stream;
      video.srcObject = stream;
      video.play();

      if ('BarcodeDetector' in window) {
        var detector = new BarcodeDetector({ formats: ['code_39', 'code_128', 'data_matrix', 'qr_code', 'pdf417'] });
        scanTimer = setInterval(function() {
          if (video.readyState === video.HAVE_ENOUGH_DATA) {
            detector.detect(video).then(function(codes) {
              for (var i = 0; i < codes.length; i++) {
                var val = cleanVinText(codes[i].rawValue);
                if (val.length === 17) {
                  document.getElementById(scanTarget + '_vin').value = val;
                  stopVinScan();
                  decodeVin(scanTarget);
                  return;
                }
              }
            }).catch(function(){});
          }
        }, 350);
      } else {
        msg.innerText = ar ? 'متصفحك لا يدعم قراءة الباركود التلقائية؛ يرجى كتابة الـ VIN أو استخدام Chrome على أندرويد.' : 'Auto barcode reading not supported in this browser; please type VIN or use Chrome.';
      }
    })
    .catch(function() {
      msg.innerText = ar ? 'تعذر فتح الكاميرا. تأكد من إعطاء إذن الكاميرا وفتح الصفحة عبر HTTPS.' : 'Camera access denied or unavailable (HTTPS required).';
    });
}

function stopVinScan() {
  if (scanTimer) { clearInterval(scanTimer); scanTimer = null; }
  if (scanStream) {
    scanStream.getTracks().forEach(function(t) { t.stop(); });
    scanStream = null;
  }
  document.getElementById('scanModal').classList.remove('open');
}

function initP(n) {
  var c = document.getElementById('pad' + n), x = c.getContext('2d'), d = false;
  x.lineWidth = 3; x.lineCap = 'round'; x.strokeStyle = '#000';
  pads[n] = {c: c, x: x};
  function xy(e) {
    var r = c.getBoundingClientRect();
    var cx = e.touches ? e.touches[0].clientX : e.clientX;
    var cy = e.touches ? e.touches[0].clientY : e.clientY;
    return { x: (cx - r.left) * (c.width / r.width), y: (cy - r.top) * (c.height / r.height) };
  }
  function st(e) {
    if (e.cancelable) e.preventDefault();
    d = true; ok[n] = true;
    document.getElementById('st' + n).innerText = ar ? 'تم التوقيع ✓' : 'Signed ✓';
    var p = xy(e); x.beginPath(); x.moveTo(p.x, p.y); x.lineTo(p.x + 0.1, p.y + 0.1); x.stroke();
  }
  function mv(e) {
    if (!d) return;
    if (e.cancelable) e.preventDefault();
    var p = xy(e); x.lineTo(p.x, p.y); x.stroke();
  }
  function en() { d = false; }
  c.addEventListener('mousedown', st); c.addEventListener('mousemove', mv); window.addEventListener('mouseup', en);
  c.addEventListener('touchstart', st, {passive: false}); c.addEventListener('touchmove', mv, {passive: false}); window.addEventListener('touchend', en);
}
initP(1); initP(2); initP(3);

function clr(n) {
  pads[n].x.clearRect(0, 0, 600, 150);
  ok[n] = false;
  document.getElementById('st' + n).innerText = ar ? 'وقّع داخل المربع' : 'Sign inside box';
}

function showTab(n) {
  for (var i = 1; i <= 3; i++) {
    document.getElementById('tab' + i).classList.remove('active');
    document.getElementById('tb' + i).classList.remove('active');
  }
  document.getElementById('tab' + n).classList.add('active');
  document.getElementById('tb' + n).classList.add('active');
}

function uploadLogo(e) {
  var file = e.target.files[0];
  if (!file) return;
  var reader = new FileReader();
  reader.onload = function(evt) {
    var dataUrl = evt.target.result;
    try { localStorage.setItem('gw_logo', dataUrl); } catch(err) {}
    applyLogo(dataUrl);
  };
  reader.readAsDataURL(file);
}

function applyLogo(dataUrl) {
  var img = document.getElementById('logoImg');
  if (dataUrl) {
    img.src = dataUrl;
    img.style.display = 'block';
  }
}

function changeColor(hex) {
  document.documentElement.style.setProperty('--theme-color', hex);
  document.getElementById('colorPicker').value = hex;
  try { localStorage.setItem('gw_color', hex); } catch(err) {}
}

function setLang(l) {
  ar = (l === 'ar');
  document.body.dir = ar ? 'rtl' : 'ltr';
  document.getElementById('tb1').innerText = ar ? '1. تسجيل الدخول' : '1. Check-In';
  document.getElementById('tb2').innerText = ar ? '2. الموافقة على التصليح' : '2. Repair Approval';
  document.getElementById('tb3').innerText = ar ? '3. طلب قطعة ديبوزت 50%' : '3. Parts Deposit (50%)';
  document.getElementById('googleReviewLink').innerText = ar ? '⭐ قيّمنا على جوجل' : '⭐ Rate Us on Google';

  document.getElementById('h1').innerText = ar ? 'تسجيل دخول الكاستمر واستلام السيارة' : 'Customer & Vehicle Check-In';
  document.getElementById('ln1').innerText = ar ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('lp1').innerText = ar ? 'رقم الهاتف *' : 'Phone Number *';
  document.getElementById('lv1').innerText = ar ? 'نوع وموديل السيارة *' : 'Vehicle (Year, Make, Model) *';
  document.getElementById('lvin1').innerText = ar ? 'رقم الشاصي (VIN)' : 'VIN (17 Characters)';
  document.getElementById('scb1').innerText = ar ? '📷 مسح' : '📷 Scan';
  document.getElementById('li1').innerText = ar ? 'شركة التأمين ورقم المطالبة' : 'Insurance & Claim #';
  document.getElementById('lm1').innerText = ar ? 'عداد المسافات / رقم اللوحة' : 'Mileage / License Plate #';
  document.getElementById('lno1').innerText = ar ? 'وصف العطل وحالة السيارة *' : 'Problem Description & Condition *';
  document.getElementById('ct1').innerText = ar ? 'أوافق على جميع قوانين الورشة (فحص 150$/ساعة + ضريبة 8%، عمولة 4% لغير الكاش، باركنك 60$/يوم بعد يوم واحد، ضمان 30 يوم).' : 'I agree to all Shop Policies above and authorize diagnostic/test drives.';
  document.getElementById('sl1').innerText = ar ? 'توقيع الكاستمر *' : 'Customer Signature *';
  document.getElementById('bs1').innerText = ar ? 'حفظ التسجيل وطباعة الإيصال' : 'Submit Check-In & Print Receipt';

  document.getElementById('h2').innerText = ar ? 'الموافقة على تقدير التصليح (شامل ضريبة 8%)' : 'Repair Estimate Authorization';
  document.getElementById('ln2').innerText = ar ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('le2').innerText = ar ? 'رقم التقدير أو الفاتورة *' : 'Estimate / Invoice # *';
  document.getElementById('lv2').innerText = ar ? 'السيارة *' : 'Vehicle *';
  document.getElementById('ls2').innerText = ar ? 'المبلغ قبل الضريبة ($) *' : 'Subtotal Before Tax ($) *';
  document.getElementById('lpay2').innerText = ar ? 'طريقة الدفع' : 'Payment Method';
  document.getElementById('ct2').innerText = ar ? 'أوافق على التصليح مع ضريبة 8% وعلى شروط الدفع والباركنك وضمان 30 يوم.' : 'I authorize repairs and agree to terms above.';
  document.getElementById('sl2').innerText = ar ? 'توقيع الكاستمر للموافقة *' : 'Customer Signature *';
  document.getElementById('bs2').innerText = ar ? 'تأكيد الموافقة وطباعة الإيصال' : 'Approve Repair & Print Receipt';

  document.getElementById('h3').innerText = ar ? 'طلب قطعة ودفع ديبوزت 50% (بدون ترك السيارة)' : 'Parts Order & 50% Deposit (Vehicle Not Left)';
  document.getElementById('ln3').innerText = ar ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('lp3').innerText = ar ? 'رقم الهاتف *' : 'Phone Number *';
  document.getElementById('lv3').innerText = ar ? 'السيارة *' : 'Vehicle *';
  document.getElementById('lvin3').innerText = ar ? 'رقم الشاصي (VIN) *' : 'VIN (17 Characters) *';
  document.getElementById('scb3').innerText = ar ? '📷 مسح' : '📷 Scan';
  document.getElementById('lpt3').innerText = ar ? 'القطع المطلوبة *' : 'Ordered Parts *';
  document.getElementById('ls3').innerText = ar ? 'سعر القطع قبل الضريبة ($) *' : 'Parts Price Before Tax ($) *';
  document.getElementById('lpd3').innerText = ar ? 'الديبوزت المدفوع (50% شامل الضريبة) *' : 'Deposit Paid (Min 50% w/ Tax) ($) *';
  document.getElementById('lpay3').innerText = ar ? 'طريقة الدفع *' : 'Payment Method *';
  document.getElementById('ct3').innerText = ar ? 'أوافق على ديبوزت 50% وإحضار السيارة خلال 3 أيام عمل وعمولة 4% لغير الكاش.' : 'I agree to 50% Deposit & 3-Business-Day drop-off terms.';
  document.getElementById('sl3').innerText = ar ? 'توقيع الكاستمر *' : 'Customer Signature *';
  document.getElementById('bs3').innerText = ar ? 'تأكيد الديبوزت وطباعة الإيصال' : 'Confirm Deposit & Print Receipt';
  document.getElementById('ltitle').innerText = ar ? 'سجل المحل والتواقيع المحفوظة' : 'Saved Shop Records';
}

function calcAll() {
  // Tab 2 Repair Approval
  var s2 = cleanNum(document.getElementById('ap_s').value);
  var t2 = s2 * 0.08;
  var wt2 = s2 + t2;
  var isCash2 = document.getElementById('ap_pm').value === 'Cash';
  var f2 = isCash2 ? 0 : wt2 * 0.04;
  var g2 = wt2 + f2;
  document.getElementById('out2').innerHTML =
    'Subtotal: <b>$' + s2.toFixed(2) + '</b> | Tax (8%): <b>$' + t2.toFixed(2) +
    '</b> | Total w/ Tax: <b>$' + wt2.toFixed(2) + '</b> | Fee (4%): <b>$' + f2.toFixed(2) +
    '</b> | Final Total: <b>$' + g2.toFixed(2) + '</b>';

  // Tab 3 Parts Deposit
  var s3 = cleanNum(document.getElementById('dp_s').value);
  var wt3 = s3 * 1.08;
  var m3 = wt3 * 0.5;
  var pd3 = cleanNum(document.getElementById('dp_pd').value);
  var isCash3 = document.getElementById('dp_pm').value === 'Cash';
  var f3 = isCash3 ? 0 : pd3 * 0.04;
  var ch3 = pd3 + f3;
  var b3 = Math.max(0, wt3 - pd3);
  document.getElementById('out3').innerHTML =
    'Price + 8% Tax: <b>$' + wt3.toFixed(2) + '</b> | Min 50% Deposit: <b>$' + m3.toFixed(2) +
    '</b> | Balance: <b>$' + b3.toFixed(2) + '</b> | Charged Today (w/ Fee): <b>$' + ch3.toFixed(2) + '</b>';
}

document.getElementById('ap_s').addEventListener('input', calcAll);
document.getElementById('ap_pm').addEventListener('change', calcAll);

document.getElementById('dp_s').addEventListener('input', function() {
  var s3 = cleanNum(this.value);
  document.getElementById('dp_pd').value = s3 > 0 ? (s3 * 1.08 * 0.5).toFixed(2) : '';
  calcAll();
});
document.getElementById('dp_pd').addEventListener('input', calcAll);
document.getElementById('dp_pm').addEventListener('change', calcAll);

function getR() { try { return JSON.parse(localStorage.getItem('gw_rec_v7') || '[]'); } catch(e) { return []; } }
function addR(o) { var a = getR(); a.unshift(o); try { localStorage.setItem('gw_rec_v7', JSON.stringify(a)); } catch(e) {} showR(); }

function showR() {
  var a = getR(), el = document.getElementById('llist');
  if (!a.length) { el.innerHTML = '<p style="color:#64748b; margin:0;">No records yet.</p>'; return; }
  el.innerHTML = a.map(function(r, i) {
    return '<div class="litem"><div><b>[' + r.t + '] ' + r.n + '</b> - ' + r.v + ' (' + r.tm + ')<br><small>' + r.i + '</small></div>' +
           '<button type="button" class="bsm" style="background:#334155;" onclick="prt(' + i + ')">Print / PDF</button></div>';
  }).join('');
}

function prt(i) {
  var r = getR()[i]; if (!r) return;
  var themeColor = localStorage.getItem('gw_color') || '#1f4e78';
  var savedLogo = localStorage.getItem('gw_logo') || '';
  var logoHtml = savedLogo ? '<img src="' + savedLogo + '" style="max-height:65px; display:block; margin:0 auto 8px;">' : '';
  var qrUrl = "https://api.qrserver.com/v1/create-qr-code/?size=110x110&data=" + encodeURIComponent(GOOGLE_MAPS_URL);

  document.getElementById('pArea').innerHTML =
    '<div style="border:2px solid ' + themeColor + '; padding:20px; max-width:700px; margin:0 auto; font-family:Arial,sans-serif; background:#fff; color:#000;">' +
    logoHtml +
    '<h2 style="margin:0; color:' + themeColor + '; text-align:center;">GETWAY AUTO CAR SERVICE & TIRE LLC</h2>' +
    '<p style="text-align:center; margin:4px 0 12px; font-size:13px;">1541 Walcutt Rd, Columbus, OH 43228 | (614) 742-7037</p>' +
    '<h3 style="background:' + themeColor + '; color:#fff; padding:6px; text-align:center;">' + r.t + ' RECEIPT</h3>' +
    '<p><b>Date:</b> ' + r.tm + ' | <b>Customer:</b> ' + r.n + '</p>' +
    '<p><b>Vehicle:</b> ' + r.v + '</p>' +
    '<p><b>Details:</b> ' + r.i + '</p>' +
    '<p style="font-size:11px; color:#334155; background:#f8fafc; padding:8px; border:1px solid #cbd5e1;">Agreed Terms: Diagnostic/Teardown $150/hr + 8% Tax. Cash = $0 fee; 4% fee on non-cash. Parts Order: 50% min deposit & 3 business days drop-off (20% restocking fee). Storage: $60/day after 1 business day. Labor Warranty: 30 days.</p>' +
    '<div style="display:flex; justify-content:space-between; align-items:flex-end; margin-top:15px;">' +
      '<div><p style="margin:0 0 5px;"><b>Customer Signature:</b></p><img src="' + r.s + '" style="border:1px solid #94a3b8; max-height:85px;"></div>' +
      '<div style="text-align:center;"><img src="' + qrUrl + '" style="width:95px; height:95px; border:1px solid #ccc; padding:3px;"><br><small style="font-size:10px; font-weight:bold;">⭐ Rate Us on Google</small></div>' +
    '</div></div>';

  setTimeout(function() {
    window.print();
  }, 250);
}

function mail(sb, mg) {
  fetch('https://formsubmit.co/ajax/getway.service@gmail.com', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ _subject: sb, message: mg })
  }).catch(function(){});
}

function sub1() {
  var n = document.getElementById('ci_n').value.trim(), p = document.getElementById('ci_p').value.trim(), v = document.getElementById('ci_v').value.trim(), no = document.getElementById('ci_no').value.trim();
  if (!n || !p || !v || !no) return alert('Fill all (*) fields');
  if (!document.getElementById('ci_c').checked) return alert('Check agreement box');
  if (!ok[1]) return alert('Please sign');
  var inf = 'Phone: ' + p + ' | VIN: ' + document.getElementById('ci_vin').value + ' | Ins: ' + document.getElementById('ci_ins').value + ' | Miles: ' + document.getElementById('ci_m').value + ' | Note: ' + no;
  addR({t:'CHECK-IN', n:n, v:v, tm:new Date().toLocaleString(), i:inf, s:pads[1].c.toDataURL()});
  mail('Check-In: ' + n, inf); clr(1); prt(0);
}

function sub2() {
  calcAll();
  var n = document.getElementById('ap_n').value.trim(), e = document.getElementById('ap_e').value.trim(), v = document.getElementById('ap_v').value.trim(), s = cleanNum(document.getElementById('ap_s').value);
  if (!n || !e || !v || s <= 0) return alert('Fill all (*) fields');
  if (!document.getElementById('ap_c').checked) return alert('Check authorization box');
  if (!ok[2]) return alert('Please sign');
  var inf = 'Est #: ' + e + ' | ' + document.getElementById('out2').innerText;
  addR({t:'APPROVAL', n:n, v:v, tm:new Date().toLocaleString(), i:inf, s:pads[2].c.toDataURL()});
  mail('APPROVED: ' + n, inf); clr(2); prt(0);
}

function sub3() {
  calcAll();
  var n = document.getElementById('dp_n').value.trim(), p = document.getElementById('dp_p').value.trim(), v = document.getElementById('dp_v').value.trim(), vin = document.getElementById('dp_vin').value.trim(), pt = document.getElementById('dp_pt').value.trim(), s = cleanNum(document.getElementById('dp_s').value), pd = cleanNum(document.getElementById('dp_pd').value);
  if (!n || !p || !v || !vin || !pt || s <= 0) return alert('Fill all (*) fields');
  if (pd < (s * 1.08 * 0.5) - 0.01) return alert('Min 50% deposit required');
  if (!document.getElementById('dp_c').checked) return alert('Check agreement box');
  if (!ok[3]) return alert('Please sign');
  var inf = 'Phone: ' + p + ' | VIN: ' + vin + ' | Parts: ' + pt + ' | ' + document.getElementById('out3').innerText;
  addR({t:'PARTS DEPOSIT', n:n, v:v, tm:new Date().toLocaleString(), i:inf, s:pads[3].c.toDataURL()});
  mail('DEPOSIT: ' + n, inf); clr(3); prt(0);
}

function expCSV() {
  var a = getR(); if (!a.length) return alert('No records');
  var l = ['Type,Date,Name,Vehicle,Details'].concat(a.map(function(r) { return r.t + ',"' + r.tm + '","' + r.n + '","' + r.v + '","' + r.i.replace(/"/g, '""') + '"'; }));
  var b = new Blob(['\uFEFF' + l.join('\n')], {type:'text/csv;charset=utf-8;'}), u = document.createElement('a');
  u.href = URL.createObjectURL(b); u.download = 'GETWAY_Records.csv'; u.click();
}

function clrAll() {
  if (confirm('Clear all records?')) { localStorage.removeItem('gw_rec_v7'); showR(); }
}

(function initSettings() {
  var savedColor = localStorage.getItem('gw_color');
  if (savedColor) changeColor(savedColor);
  var savedLogo = localStorage.getItem('gw_logo');
  if (savedLogo) applyLogo(savedLogo);
  showR();
})();
</script>
</body>
</html>
