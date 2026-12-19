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
  label { display: block; font-weight: 600; margin-bottom: 5px; font-size: 0.88rem; color: #334155; }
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
