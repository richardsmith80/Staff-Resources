<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Staff Resource Hub – Veterans Transportation Program</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#f4f6f9;color:#1a1a2e;min-height:100vh}
  header{background:linear-gradient(135deg,#112240 0%,#1a3a6b 100%);color:#fff;padding:2.5rem 2rem 2rem;text-align:center}
  header h1{font-size:2rem;font-weight:700;letter-spacing:-0.5px}
  header p{margin-top:.5rem;font-size:1rem;opacity:.8}
  .badge{display:inline-block;background:rgba(255,255,255,.15);border:1px solid rgba(255,255,255,.3);border-radius:20px;padding:.25rem .75rem;font-size:.75rem;margin-top:.75rem;letter-spacing:.5px;text-transform:uppercase}
  nav{background:#fff;border-bottom:1px solid #e0e4ed;position:sticky;top:0;z-index:100;display:flex;gap:0;overflow-x:auto}
  nav a{display:block;padding:.85rem 1.25rem;font-size:.85rem;font-weight:600;color:#4a5568;text-decoration:none;white-space:nowrap;border-bottom:3px solid transparent;transition:all .2s}
  nav a:hover{color:#1a3a6b;background:#f7f9fc}
  nav a.active{color:#1a3a6b;border-bottom-color:#c8a951}
  main{max-width:1100px;margin:0 auto;padding:2rem 1rem}
  .section{margin-bottom:3rem}
  .section-header{display:flex;align-items:center;gap:.75rem;margin-bottom:1.25rem;padding-bottom:.75rem;border-bottom:2px solid #e0e4ed}
  .section-icon{width:36px;height:36px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0}
  .icon-web{background:#e8f0fe}
  .icon-forms{background:#fce8e6}
  .icon-guides{background:#e6f4ea}
  .icon-regs{background:#fef3e2}
  .section-header h2{font-size:1.25rem;font-weight:700;color:#1a2340}
  .section-header .count{background:#e8edf5;color:#4a5568;font-size:.75rem;font-weight:600;padding:.2rem .6rem;border-radius:12px;margin-left:.25rem}
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:1rem}
  .card{background:#fff;border:1px solid #e0e4ed;border-radius:12px;padding:1.1rem 1.25rem;display:flex;flex-direction:column;gap:.5rem;transition:all .2s;text-decoration:none;color:inherit}
  .card:hover{border-color:#1a3a6b;box-shadow:0 4px 16px rgba(26,58,107,.1);transform:translateY(-2px)}
  .card-title{font-size:.95rem;font-weight:600;color:#1a2340;line-height:1.3}
  .card-desc{font-size:.8rem;color:#6b7280;line-height:1.5}
  .card-tag{display:inline-block;font-size:.7rem;font-weight:600;padding:.2rem .6rem;border-radius:10px;width:fit-content;margin-top:.25rem}
  .tag-web{background:#e8f0fe;color:#1a56db}
  .tag-form{background:#fde8e8;color:#c81e1e}
  .tag-guide{background:#def7ec;color:#03543f}
  .tag-reg{background:#fef3c7;color:#92400e}
  .card-url{font-size:.72rem;color:#9ca3af;margin-top:.25rem;word-break:break-all}
  .search-wrap{margin-bottom:2rem}
  .search-wrap input{width:100%;padding:.75rem 1rem;font-size:.95rem;border:1.5px solid #d1d5db;border-radius:10px;outline:none;background:#fff;color:#1a1a2e;transition:border .2s}
  .search-wrap input:focus{border-color:#1a3a6b}
  .no-results{text-align:center;padding:3rem;color:#9ca3af;font-size:.95rem}
  footer{text-align:center;padding:2rem;font-size:.8rem;color:#9ca3af;border-top:1px solid #e0e4ed;background:#fff;margin-top:2rem}
  @media(max-width:600px){header h1{font-size:1.4rem}.grid{grid-template-columns:1fr}}
</style>
</head>
<body>

<header>
  <h1>&#x1F4CB; Staff Resource Hub</h1>
  <p>Veterans Transportation Program — Mann-Grandstaff VAMC</p>
  <span class="badge">Beneficiary Travel &amp; VTS Resources</span>
</header>

<nav id="nav">
  <a href="#" class="active" onclick="filterSection('all',this)">All</a>
  <a href="#" onclick="filterSection('web',this)">&#x1F310; Websites &amp; Tools</a>
  <a href="#" onclick="filterSection('form',this)">&#x1F4C4; Forms</a>
  <a href="#" onclick="filterSection('guide',this)">&#x1F4CB; Guides</a>
  <a href="#" onclick="filterSection('reg',this)">&#x1F4DC; Regulations</a>
</nav>

<main>
  <div class="search-wrap">
    <input type="text" id="search" placeholder="Search resources..." oninput="doSearch()">
  </div>

  <div id="all-content">

    <div class="section" data-cat="web" id="sec-web">
      <div class="section-header">
        <div class="section-icon icon-web">&#x1F310;</div>
        <h2>Websites &amp; Tools <span class="count">13</span></h2>
      </div>
      <div class="grid">

        <a class="card" href="https://jlv.med.va.gov/JLV/app/index" target="_blank">
          <div class="card-title">JLV – Joint Longitudinal Viewer</div>
          <div class="card-desc">View patient records across VA and DoD systems.</div>
          <span class="card-tag tag-web">VA System</span>
        </a>

        <a class="card" href="https://triwest.okta.com/" target="_blank">
          <div class="card-title">TriWest Sign In</div>
          <div class="card-desc">TriWest Healthcare Alliance portal login.</div>
          <span class="card-tag tag-web">Community Care</span>
        </a>

        <a class="card" href="https://dvagov-btsss.crm9.dynamics.com/main.aspx?appid=1a6fd193-4112-4192-a0a2-6987d3546b72&pagetype=dashboard&id=20f531fc-54d7-e611-80cb-000d3a17b8ca&type=system&_canOverride=true" target="_blank">
          <div class="card-title">BTSSS Facility Management</div>
          <div class="card-desc">Beneficiary Travel Self-Service System — facility dashboard (Dynamics 365).</div>
          <span class="card-tag tag-web">BTSSS</span>
        </a>

        <a class="card" href="https://admin.vetride.va.gov/app/veterans" target="_blank">
          <div class="card-title">VetRide</div>
          <div class="card-desc">VA transportation scheduling and metrics reporting system.</div>
          <span class="card-tag tag-web">VTS</span>
        </a>

        <a class="card" href="https://dvagov-veft.crm9.dynamics.com/main.aspx?app=patsr&appid=c29991dc-751f-4093-a820-facf40e7194c&pagetype=dashboard&id=8bbedc4c-b441-4037-91da-d024b3fdb76d&type=system&_canOverride=true" target="_blank">
          <div class="card-title">PatsR</div>
          <div class="card-desc">Patient transportation request and tracking system (Dynamics 365).</div>
          <span class="card-tag tag-web">VTS</span>
        </a>

        <a class="card" href="https://ssologon.iam.va.gov/centrallogin/Default.aspx?appname=core&URL=https://ssologon.iam.va.gov/centrallogin/core/redirect.aspx&TYPE=33619969&REALMOID=06-4bcb22ec-6eba-4a8d-a5d9-ed52208bb68c&GUID=&SMAUTHREASON=0&METHOD=GET&SMAGENTNAME=nmzkIWKZgPP1st1B6m5jRnWefsRbZg9YjX0xNrEAUKUYGL1iMIE6EaNnhp5v9Frt&TARGET=$SM$https%3a%2f%2fvaww%2ehce%2efsc%2eva%2egov%2fecams%2flogin" target="_blank">
          <div class="card-title">ECAMS</div>
          <div class="card-desc">Enterprise Contract and Management System — VA SSO login.</div>
          <span class="card-tag tag-web">VA System</span>
        </a>

        <a class="card" href="https://richardsmith80.github.io/VTP-Policy-Search/" target="_blank">
          <div class="card-title">VTP Policy Search</div>
          <div class="card-desc">Searchable VTP policy reference tool.</div>
          <span class="card-tag tag-web">VTP</span>
        </a>

        <a class="card" href="https://richardsmith80.github.io/Travel-Scenarios/" target="_blank">
          <div class="card-title">VTP Transportation Scenario Reference 2025</div>
          <div class="card-desc">Quick-reference guide for common transportation scenarios.</div>
          <span class="card-tag tag-web">VTP</span>
        </a>

        <a class="card" href="https://business.uber.com/dashboard/f411756a-0cf1-44d3-b26b-984f1ca0d334/home" target="_blank">
          <div class="card-title">Uber for Business – Activity</div>
          <div class="card-desc">Manage and review Uber Health rides for Veterans.</div>
          <span class="card-tag tag-web">Uber Health</span>
        </a>

        <a class="card" href="https://dvagov.sharepoint.com/sites/vhavisn20bimvtp" target="_blank">
          <div class="card-title">VISN 20 BIM – VTP SharePoint</div>
          <div class="card-desc">VISN 20 Veterans Transportation Program internal SharePoint site.</div>
          <span class="card-tag tag-web">SharePoint</span>
        </a>

        <a class="card" href="https://ccra.va.gov/" target="_blank">
          <div class="card-title">Community Care Referrals &amp; Authorizations (CCRA)</div>
          <div class="card-desc">Submit and manage community care referrals and authorizations.</div>
          <span class="card-tag tag-web">Community Care</span>
        </a>

        <a class="card" href="https://ves.va.gov/esr/admin/search.do?methodName=DISPLAY" target="_blank">
          <div class="card-title">VES – Enrollment System Search</div>
          <div class="card-desc">Veteran enrollment system — search and admin functions.</div>
          <span class="card-tag tag-web">Enrollment</span>
        </a>

        <a class="card" href="https://vaww.vrm.km.va.gov/system/templates/selfservice/va_kanew/help/agent/locale/en-US/portal/554400000001046/content/554400000123177/1601B05-Beneficiary-Travel-BT-Table-of-Contents" target="_blank">
          <div class="card-title">1601B.05 Beneficiary Travel – Table of Contents</div>
          <div class="card-desc">VA Knowledge Management portal — BT policy handbook TOC.</div>
          <span class="card-tag tag-web">Policy</span>
        </a>

      </div>
    </div>

    <div class="section" data-cat="form" id="sec-form">
      <div class="section-header">
        <div class="section-icon icon-forms">&#x1F4C4;</div>
        <h2>Forms &amp; Documents <span class="count">4</span></h2>
      </div>
      <div class="grid">

        <div class="card">
          <div class="card-title">VA Form 10091 – FSC Vendor File Request</div>
          <div class="card-desc">New or update vendor/payee information including EFT/ACH banking details. Submit via secure fax: 512-460-5221.</div>
          <span class="card-tag tag-form">VA Form 10091</span>
          <div class="card-url">Email: VAFSCVENDOT@VA.GOV | Phone: 1-877-353-9791</div>
        </div>

        <a class="card" href="https://eauth.va.gov/accessva" target="_blank">
          <div class="card-title">VA Form 10-3542 – Travel Expense Reimbursement</div>
          <div class="card-desc">Veteran/Beneficiary claim for reimbursement of travel expenses. Submit within 30 days of travel. File online at access.va.gov or in person.</div>
          <span class="card-tag tag-form">VA Form 10-3542 | May 2025</span>
        </a>

        <a class="card" href="https://www.va.gov/healthbenefits" target="_blank">
          <div class="card-title">VA Form 10-10EZR – Health Benefits Update</div>
          <div class="card-desc">Update personal, insurance, or financial information after enrollment. Mail to Health Eligibility Center, Atlanta GA 30329.</div>
          <span class="card-tag tag-form">VA Form 10-10EZR | Jan 2020</span>
        </a>

        <div class="card">
          <div class="card-title">VA Special Mode Transportation Authorization Request</div>
          <div class="card-desc">Medical justification form for ambulance, wheelchair van, or other special mode transport. Portland VAHCS. Fax: (503)402-2829. After hours: AOD at 503-721-7803.</div>
          <span class="card-tag tag-form">Special Mode | Portland VAHCS</span>
          <div class="card-url">Fax only — do not email completed form</div>
        </div>

      </div>
    </div>

    <div class="section" data-cat="guide" id="sec-guide">
      <div class="section-header">
        <div class="section-icon icon-guides">&#x1F4CB;</div>
        <h2>Guides &amp; Instructions <span class="count">6</span></h2>
      </div>
      <div class="grid">

        <div class="card">
          <div class="card-title">BTSSS How-To Guide</div>
          <div class="card-desc">Step-by-step: logging in via ID.me or Login.gov, creating appointments, initiating claims, adding expenses, and CITC documentation requirements.</div>
          <span class="card-tag tag-guide">BTSSS | Veteran-Facing</span>
        </div>

        <div class="card">
          <div class="card-title">BT Clinician Guide – Common Carrier</div>
          <div class="card-desc">How to place airline, train, bus, and taxi orders in PowerChart. Covers all BT consult types: Attendant, Nearest Facility, Special Mode, Repeat Travel, Caregiver, and Service Dog.</div>
          <span class="card-tag tag-guide">Clinician Guide</span>
        </div>

        <div class="card">
          <div class="card-title">BT Clinician Guide – Uber Health</div>
          <div class="card-desc">Uber Health Connect orders for Spokane / Mann-Grandstaff VAMC. Covers one-time rides and standing orders for recurring trips (dialysis, cancer treatments, etc.).</div>
          <span class="card-tag tag-guide">Clinician Guide | Uber Health</span>
        </div>

        <div class="card">
          <div class="card-title">BT Clinician Guide – Ambulance (Special Mode)</div>
          <div class="card-desc">ALS/BLS ambulance orders in PowerChart. Covers 38 CFR 70.2 clinician definition, clinical justification requirements, and SMT approval criteria.</div>
          <span class="card-tag tag-guide">Clinician Guide | SMT</span>
        </div>

        <div class="card">
          <div class="card-title">BT Clinician Guide – Wheelchair Van (SMT)</div>
          <div class="card-desc">Wheelchair van orders (Medstar, Medtran, etc.). Covers pickup time requirements, duration, SMT justification standards, and repeat travel setup.</div>
          <span class="card-tag tag-guide">Clinician Guide | SMT</span>
        </div>

        <div class="card">
          <div class="card-title">BT Clinician Guide – Repeat Travel Request</div>
          <div class="card-desc">For non-clinical staff requesting rides under an active SMT or Common Carrier consult. Covers Multi Patient Task List workflow and acceptable request formats.</div>
          <span class="card-tag tag-guide">Clinician Guide | Non-Clinical</span>
        </div>

      </div>
    </div>

    <div class="section" data-cat="reg" id="sec-reg">
      <div class="section-header">
        <div class="section-icon icon-regs">&#x1F4DC;</div>
        <h2>Regulations &amp; Directives <span class="count">2</span></h2>
      </div>
      <div class="grid">

        <a class="card" href="https://www.ecfr.gov/current/title-38/chapter-I/part-70" target="_blank">
          <div class="card-title">38 CFR Part 70 – Veterans Transportation Programs</div>
          <div class="card-desc">Federal regulation governing Beneficiary Travel eligibility, reimbursement rates, special mode transport, and program administration.</div>
          <span class="card-tag tag-reg">38 CFR Part 70 | eCFR</span>
        </a>

        <div class="card">
          <div class="card-title">VHA Directive 1695(1) – Veterans Transportation Services</div>
          <div class="card-desc">VHA policy for VTS operations: eligibility, types of transport, driver requirements, special needs transport, funding, and training. Amended November 22, 2022.</div>
          <span class="card-tag tag-reg">VHA Directive 1695(1) | Sep 2019</span>
          <div class="card-url">Authority: 38 U.S.C. 111A | 38 CFR 70.2, 70.30, 70.70–70.73</div>
        </div>

      </div>
    </div>

  </div>
  <div class="no-results" id="no-results" style="display:none">No resources match your search.</div>
</main>

<footer>
  Staff Resource Hub &mdash; Veterans Transportation Program &mdash; Mann-Grandstaff VAMC &mdash; Last updated April 2026
</footer>

<script>
var active='all';
function filterSection(cat,el){
  active=cat;
  document.querySelectorAll('nav a').forEach(a=>a.classList.remove('active'));
  el.classList.add('active');
  document.querySelectorAll('.section').forEach(s=>{
    s.style.display=(cat==='all'||s.dataset.cat===cat)?'':'none';
  });
  document.getElementById('search').value='';
  document.getElementById('no-results').style.display='none';
}
function doSearch(){
  var q=document.getElementById('search').value.toLowerCase();
  var cards=document.querySelectorAll('.card');
  var any=false;
  document.querySelectorAll('.section').forEach(s=>s.style.display='');
  cards.forEach(function(c){
    var txt=c.innerText.toLowerCase();
    var show=!q||txt.includes(q);
    c.style.display=show?'':'none';
    if(show)any=true;
  });
  document.querySelectorAll('.section').forEach(function(s){
    var visible=[...s.querySelectorAll('.card')].some(c=>c.style.display!=='none');
    s.style.display=visible?'':'none';
  });
  document.getElementById('no-results').style.display=any?'none':'block';
  document.querySelectorAll('nav a').forEach(a=>a.classList.remove('active'));
  document.querySelector('nav a').classList.add('active');
}
</script>
</body>
</html>
