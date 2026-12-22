<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>GETWAY AUTO CAR SERVICE & TIRE LLC</title>
<style>
  :root { --theme: #1f4e78; }
  * { box-sizing: border-box; font-family: system-ui, -apple-system, Arial, sans-serif; }
  body { margin: 0; background: #eef2f6; color: #1e293b; }
  header { background: var(--theme); color: #fff; padding: 16px; text-align: center; }
  header img { max-height: 65px; border-radius: 6px; margin-bottom: 6px; display: none; margin-inline: auto; }
  header h1 { margin: 0 0 4px; font-size: 1.35rem; }
  header p { margin: 0 0 10px; font-size: 0.85rem; opacity: 0.9; }
  .top-tools { display: flex; flex-wrap: wrap; justify-content: center; gap: 6px; }
  .t-tool { background: #fff; color: #0f172a; border: none; padding: 6px 12px; border-radius: 20px; font-weight: bold; cursor: pointer; font-size: 0.82rem; text-decoration: none; display: inline-flex; align-items: center; gap: 4px; }
  .tabs { display: flex; max-width: 860px; margin: 16px auto 0; padding: 0 10px; gap: 5px; }
  .tbtn { flex: 1; padding: 12px 6px; border: none; border-radius: 8px 8px 0 0; background: #cbd5e1; color: #334155; font-weight: bold; cursor: pointer; font-size: 0.88rem; }
  .tbtn.active { background: #fff; color: var(--theme); }
  .wrap { max-width: 860px; margin: 0 auto 30px; padding: 0 10px; }
  .card { background: #fff; padding: 20px; border-radius: 0 0 10px 10px; box-shadow: 0 3px 10px rgba(0,0,0,0.08); display: none; }
  .card.active { display: block; }
  .card h3 { margin: 0 0 14px; color: var(--theme); border-bottom: 2px solid #e2e8f0; padding-bottom: 8px; }
  .row { display: flex; flex-wrap: wrap; gap: 12px; margin-bottom: 12px; }
  .col { flex: 1; min-width: 210px; }
  label { display: block; font-weight: bold; margin-bottom: 4px; font-size: 0.85rem; }
  input, textarea, select { width: 100%; padding: 10px; border: 1px solid #cbd5e1; border-radius: 6px; font-size: 0.98rem; background: #f8fafc; }
  .vin-group { display: flex; gap: 6px; }
  .btn-scan { background: var(--theme); color: #fff; border: none; padding: 0 12px; border-radius: 6px; font-weight: bold; cursor: pointer; white-space: nowrap; font-size: 0.85rem; }
  .cbox { background: #eff6ff; border: 1px solid #bfdbfe; padding: 11px; border-radius: 6px; margin: 12px 0; font-size: 0.9rem; color: #1e3a8a; line-height: 1.6; }
  .pol { background: #fffbeb; border: 1px solid #fcd34d; padding: 12px; border-radius: 6px; margin: 14px 0; font-size: 0.84rem; line-height: 1.5; }
  .pol ul { margin: 5px 0; padding-inline-start: 20px; }
  .chk { display: flex; align-items: center; gap: 8px; margin-top: 10px; font-weight: bold; color: #92400e; cursor: pointer; }
  .chk input { width: 20px; height: 20px; }
  .swrap { border: 2px solid var(--theme); border-radius: 6px; background: #fff; margin-top: 5px; }
  canvas { width: 100%; height: 150px; display: block; touch-action: none; cursor: crosshair; }
  .sbar { background: #f1f5f9; padding: 6px 10px; display: flex; justify-content: space-between; align-items: center; font-size: 0.8rem; }
  .bclr { background: #64748b; color: #fff; border: none; padding: 5px 12px; border-radius: 4px; cursor: pointer; }
  .bsub { width: 100%; padding: 14px; background: var(--theme); color: #fff; border: none; border-radius: 6px; font-size: 1rem; font-weight: bold; cursor: pointer; margin-top: 12px; }
  .bgreen { background: #15803d; } .borange { background: #d97706; }
  .lbox { background: #fff; padding: 18px; border-radius: 10px; margin-top: 20px; box-shadow: 0 3px 10px rgba(0,0,0,0.06); }
  .litem { background: #f8fafc; border: 1px solid #e2e8f0; border-inline-start: 4px solid var(--theme); padding: 10px; border-radius: 6px; margin-bottom: 8px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; font-size: 0.86rem; }
  .bsm { padding: 6px 12px; border: none; border-radius: 5px; color: #fff; font-weight: bold; cursor: pointer; font-size: 0.8rem; }
  #scanModal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.85); z-index: 999; align-items: center; justify-content: center; padding: 15px; }
  .modal-card { background: #fff; padding: 16px; border-radius: 10px; max-width: 450px; width: 100%; text-align: center; }
  video { width: 100%; border-radius: 6px; background: #000; max-height: 260px; }
  #pArea { display: none; }
  @media print {
    header, .tabs, .wrap, #scanModal { display: none !important; }
    #pArea { display: block !important; width: 100%; padding: 10px; background: #fff; }
  }
</style>
</head>
<body dir="ltr">

<header>
  <img id="shopLogo" alt="Shop Logo">
  <h1>GETWAY AUTO CAR SERVICE & TIRE LLC</h1>
  <p>1541 Walcutt Rd, Columbus, OH 43228 | (614) 742-7037</p>
  <div class="top-tools">
    <button type="button" class="t-tool" onclick="setLang('en')">English</button>
    <button type="button" class="t-tool" onclick="setLang('ar')">العربية</button>
    <label class="t-tool" style="margin:0;">📷 Logo <input type="file" accept="image/*" style="display:none;" onchange="uploadLogo(this)"></label>
    <label class="t-tool" style="margin:0;">🎨 Color <input type="color" id="colorPick" value="#1f4e78" style="width:22px;height:22px;padding:0;border:none;background:none;" onchange="changeColor(this.value)"></label>
    <button type="button" class="t-tool" onclick="changeEmail()">⚙️ Email</button>
    <a class="t-tool" href="https://google.com" target="_blank" style="background:#fef08a;">⭐ Rate Us on Google</a>
  </div>
</header>

<div class="tabs">
  <button type="button" class="tbtn active" id="tb1" onclick="showTab(1)">1. Check-In</button>
  <button type="button" class="tbtn" id="tb2" onclick="showTab(2)">2. Repair Approval</button>
  <button type="button" class="tbtn" id="tb3" onclick="showTab(3)">3. Parts Deposit (50%)</button>
</div>

<div class="wrap">
  <!-- TAB 1 -->
  <div id="tab1" class="card active">
    <h3 id="h1">Customer & Vehicle Check-In</h3>
    <div class="row">
      <div class="col"><label id="ln1">Customer Name *</label><input id="ci_n"></div>
      <div class="col"><label id="lp1">Phone Number *</label><input type="tel" id="ci_p"></div>
    </div>
    <div class="row">
      <div class="col">
        <label id="lvin1">VIN (17 Characters)</label>
        <div class="vin-group">
          <input id="ci_vin" maxlength="17" oninput="decodeVIN(this.value, 'ci_v')">
          <button type="button" class="btn-scan" onclick="openScanner('ci_vin', 'ci_v')">📷 Scan VIN</button>
        </div>
      </div>
      <div class="col"><label id="lv1">Vehicle (Year, Make, Model) *</label><input id="ci_v"></div>
    </div>
    <div class="row">
      <div class="col"><label id="li1">Insurance & Claim #</label><input id="ci_ins"></div>
      <div class="col"><label id="lm1">Mileage / Plate #</label><input id="ci_m"></div>
    </div>
    <div class="row">
      <div class="col"><label id="lno1">Problem Description & Pre-Existing Condition *</label><textarea id="ci_no" rows="2"></textarea></div>
    </div>
    <div class="pol">
      <strong id="ph1">Shop Policies (Ohio Law):</strong>
      <ul id="pu1">
        <li>Diagnostic/Teardown: <b>$150.00/hr</b> + 8% Tax (credited if repair is approved).</li>
        <li>Payment: <b>Cash = $0 fee</b>; <b>4% fee</b> applies to ALL non-cash payments (Cards, Zelle, Checks).</li>
        <li>Storage/Parking: <b>$60.00/day</b> after <b>1 business day (24 hrs)</b> from completion notice.</li>
        <li>Warranty: <b>30-day</b> labor warranty. Not responsible for personal items left in vehicle.</li>
      </ul>
      <label class="chk"><input type="checkbox" id="ci_c"> <span id="ct1">I agree to all Shop Policies above and authorize diagnostic/test drives.</span></label>
    </div>
    <label id="sl1">Customer Signature *</label>
    <div class="swrap"><canvas id="pad1" width="600" height="150"></canvas><div class="sbar"><span id="st1">Sign inside box</span><button type="button" class="bclr" onclick="clr(1)">Clear / مسح</button></div></div>
    <button type="button" class="bsub" id="bs1" onclick="sub1()">Submit Check-In & Print</button>
  </div>

  <!-- TAB 2 -->
  <div id="tab2" class="card">
    <h3 id="h2">Repair Estimate Authorization</h3>
    <div class="row">
      <div class="col"><label id="ln2">Customer Name *</label><input id="ap_n"></div>
      <div class="col"><label id="le2">Estimate / Invoice # *</label><input id="ap_e"></div>
    </div>
    <div class="row">
      <div class="col"><label id="lv2">Vehicle *</label><input id="ap_v"></div>
      <div class="col"><label id="ls2">Subtotal Before Tax ($) *</label><input type="text" inputmode="decimal" id="ap_s" oninput="calcAll()" onkeyup="calcAll()"></div>
      <div class="col"><label id="lpay2">Payment Method</label><select id="ap_pm" onchange="calcAll()"><option value="Cash">Cash ($0 Fee)</option><option value="Card">Card / Zelle / Check (+4% Fee)</option></select></div>
    </div>
    <div class="cbox" id="out2">Subtotal: $0.00 | Tax (8%): $0.00 | Total w/ Tax: $0.00 | Non-Cash Fee (4%): $0.00 | Final Total: $0.00</div>
    <div class="pol">
      <strong id="ph2">Authorization Terms:</strong>
      <ul id="pu2">
        <li>I authorize GETWAY AUTO CAR SERVICE to complete repairs above (Ohio 10% variance rule).</li>
        <li>20% restocking fee on canceled special orders. <b>Cash = $0 fee; 4% fee</b> on all non-cash payments.</li>
        <li>Storage: <b>$60.00/day</b> after <b>1 business day</b>. Labor Warranty: <b>30 days</b>.</li>
      </ul>
      <label class="chk"><input type="checkbox" id="ap_c"> <span id="ct2">I authorize repairs and agree to terms above.</span></label>
    </div>
    <label id="sl2">Customer Signature *</label>
