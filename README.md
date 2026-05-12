<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>LINK Community Hub — Presentation</title>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700;800;900&family=Open+Sans:wght@400;600&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;}
html,body{width:100%;height:100%;background:#020b1c;font-family:'Open Sans',sans-serif;overflow:hidden;}

/* SLIDES */
.deck{width:100%;height:100%;position:relative;}
.slide{position:absolute;inset:0;display:none;flex-direction:column;align-items:center;justify-content:center;padding:70px 48px 90px;animation:fadeIn .5s ease;}
.slide.active{display:flex;}
@keyframes fadeIn{from{opacity:0;transform:translateY(12px);}to{opacity:1;transform:translateY(0);}}

/* COLORS */
:root{
–navy:#0d1f45;
–blue:#1d4e9f;
–gold:#d4870a;
–green:#15803d;
–white:#ffffff;
–soft:#f0f4ff;
}

/* NAV */
.nav{position:fixed;bottom:28px;left:50%;transform:translateX(-50%);display:flex;align-items:center;gap:16px;background:rgba(255,255,255,.1);backdrop-filter:blur(12px);border:1px solid rgba(255,255,255,.15);border-radius:100px;padding:10px 24px;z-index:100;}
.nav button{background:none;border:none;color:rgba(255,255,255,.6);font-family:Montserrat,sans-serif;font-weight:700;font-size:.82rem;cursor:pointer;padding:6px 16px;border-radius:100px;transition:.2s;}
.nav button:hover{background:rgba(255,255,255,.1);color:#fff;}
.nav .dot{width:8px;height:8px;border-radius:50%;background:rgba(255,255,255,.25);cursor:pointer;transition:.2s;}
.nav .dot.active{background:#d4870a;transform:scale(1.3);}
.slide-num{font-family:Montserrat,sans-serif;font-size:.72rem;color:rgba(255,255,255,.4);min-width:40px;text-align:center;}

/* SLIDE TYPES */
.s-title{background:linear-gradient(155deg,#020b1c 0%,#0d1f45 50%,#1d4e9f 100%);}
.s-dark{background:linear-gradient(135deg,#020b1c,#0d1f45);}
.s-navy{background:linear-gradient(135deg,#0d1f45,#1d4e9f);}
.s-green{background:linear-gradient(135deg,#0a2318,#15803d);}
.s-gold{background:linear-gradient(135deg,#3d1f00,#d4870a);}
.s-white{background:#fff;}
.s-split{display:grid!important;grid-template-columns:1fr 1fr;gap:0;padding:0;align-items:stretch;}

/* TYPOGRAPHY */
.eyebrow{font-family:Montserrat,sans-serif;font-weight:800;font-size:.7rem;letter-spacing:2px;text-transform:uppercase;color:#d4870a;margin-bottom:12px;}
.eyebrow.light{color:rgba(255,255,255,.5);}
h1.hero{font-family:Montserrat,sans-serif;font-weight:900;font-size:3.2rem;line-height:1.1;color:#fff;text-align:center;margin-bottom:14px;}
h1.hero span{color:#d4870a;}
h2.slide-h{font-family:Montserrat,sans-serif;font-weight:900;font-size:2.4rem;line-height:1.1;color:#fff;margin-bottom:12px;}
h2.slide-h.dark{color:#0d1f45;}
.sub{font-size:1.05rem;color:rgba(255,255,255,.75);line-height:1.7;max-width:700px;text-align:center;}
.sub.left{text-align:left;}
.sub.dark{color:#374151;}

/* STAT GRID */
.stat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:16px;width:100%;max-width:900px;margin-top:24px;}
.stat-card{background:rgba(255,255,255,.07);border-radius:14px;padding:24px 16px;text-align:center;border:1px solid rgba(255,255,255,.1);}
.stat-card .sn{font-family:Montserrat,sans-serif;font-weight:900;font-size:2.8rem;color:#d4870a;line-height:1;}
.stat-card .sl{font-size:.76rem;color:rgba(255,255,255,.6);margin-top:6px;line-height:1.4;}

/* PILL TAGS */
.pills{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-top:20px;}
.pill{background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);border-radius:100px;padding:7px 18px;font-size:.78rem;font-weight:700;color:#fff;}
.pill.gold{background:rgba(212,135,10,.2);border-color:rgba(212,135,10,.5);color:#fde68a;}

/* FLOW STEPS */
.flow{display:flex;flex-direction:column;gap:12px;width:100%;max-width:700px;}
.flow-step{display:flex;align-items:flex-start;gap:16px;background:rgba(255,255,255,.06);border-radius:12px;padding:16px 20px;}
.flow-num{width:36px;height:36px;border-radius:50%;background:#d4870a;display:flex;align-items:center;justify-content:center;font-family:Montserrat,sans-serif;font-weight:900;font-size:.9rem;color:#fff;flex-shrink:0;}
.flow-text strong{font-family:Montserrat,sans-serif;font-weight:800;font-size:.9rem;color:#fff;display:block;margin-bottom:2px;}
.flow-text span{font-size:.78rem;color:rgba(255,255,255,.65);line-height:1.5;}

/* FEATURE LIST */
.feat-list{display:grid;grid-template-columns:1fr 1fr;gap:10px;width:100%;max-width:900px;}
.feat{display:flex;align-items:flex-start;gap:12px;background:rgba(255,255,255,.06);border-radius:10px;padding:14px 16px;}
.feat .fi{font-size:1.5rem;flex-shrink:0;}
.feat strong{font-family:Montserrat,sans-serif;font-weight:800;font-size:.84rem;color:#fff;display:block;margin-bottom:2px;}
.feat span{font-size:.74rem;color:rgba(255,255,255,.6);line-height:1.5;}

/* TIER GRID */
.tier-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;width:100%;max-width:960px;}
.tier-card{border-radius:14px;padding:20px 16px;text-align:center;display:flex;flex-direction:column;gap:8px;}
.tier-card .t-icon{font-size:2rem;}
.tier-card .t-name{font-family:Montserrat,sans-serif;font-weight:900;font-size:.82rem;color:#fff;}
.tier-card .t-price{font-family:Montserrat,sans-serif;font-weight:900;font-size:1.4rem;color:#fde68a;}
.tier-card .t-perks{font-size:.7rem;color:rgba(255,255,255,.7);line-height:1.6;margin-top:4px;}

/* SPLIT SLIDE PANELS */
.split-left,.split-right{padding:56px 48px;display:flex;flex-direction:column;justify-content:center;}
.split-left{background:linear-gradient(155deg,#020b1c,#0d1f45);}
.split-right{background:linear-gradient(135deg,#0d1f45,#1d4e9f);}

/* VIDEO SLIDE */
.video-container{width:100%;max-width:880px;background:#000;border-radius:16px;overflow:hidden;box-shadow:0 24px 80px rgba(0,0,0,.6);}
.video-container iframe{width:100%;height:495px;border:none;display:block;}
.video-tabs{display:flex;gap:8px;margin-bottom:16px;justify-content:center;}
.vtab{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.15);border-radius:100px;padding:7px 18px;font-family:Montserrat,sans-serif;font-weight:700;font-size:.76rem;color:rgba(255,255,255,.7);cursor:pointer;transition:.2s;}
.vtab.active,.vtab:hover{background:#d4870a;border-color:#d4870a;color:#fff;}

/* QR / CONTACT SLIDE */
.contact-grid{display:grid;grid-template-columns:1fr auto;gap:48px;align-items:center;width:100%;max-width:900px;}
.contact-info{display:flex;flex-direction:column;gap:14px;}
.contact-row{display:flex;align-items:center;gap:14px;font-size:1rem;color:#fff;}
.contact-row .ci{font-size:1.6rem;}
.contact-row strong{font-family:Montserrat,sans-serif;font-weight:800;color:#fde68a;display:block;font-size:.76rem;margin-bottom:1px;}
.contact-row a{color:#fff;text-decoration:none;}
.qr-box{width:180px;height:180px;background:#fff;border-radius:16px;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:12px;gap:8px;}
.qr-box svg{width:140px;height:140px;}
.qr-box span{font-family:Montserrat,sans-serif;font-weight:800;font-size:.62rem;color:#0d1f45;text-align:center;line-height:1.4;}

/* LOGO */
.link-logo{font-family:Montserrat,sans-serif;font-weight:900;font-size:.78rem;color:#fff;position:fixed;top:14px;left:20px;z-index:100;opacity:.45;letter-spacing:.5px;}
.link-logo span{color:#d4870a;}
</style>

</head>
<body>

<div class="link-logo">LINK <span>Community Hub</span></div>

<div class="deck">

<!-- ═══════════════════════════════════════════════════════
     SLIDE 1 — TITLE
═══════════════════════════════════════════════════════ -->

<div class="slide s-title active" id="s1">
  <div class="eyebrow">Lake Norman · North Mecklenburg · South Iredell</div>
  <h1 class="hero">What if everything<br>your community needs<br>was <span>right here?</span></h1>
  <p class="sub">The story of LINK Lake Norman — and the platform built to connect it all.</p>
  <div class="pills" style="margin-top:32px;">
    <div class="pill">30+ Nonprofits</div>
    <div class="pill">Volunteers</div>
    <div class="pill">Students</div>
    <div class="pill">Businesses</div>
    <div class="pill">Schools</div>
    <div class="pill gold">One Platform</div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 2 — THE PROBLEM: THE COMMUTE
═══════════════════════════════════════════════════════ -->

<div class="slide s-dark" id="s2">
  <div class="eyebrow">The Problem We Discovered</div>
  <h2 class="slide-h" style="text-align:center;">Lake Norman residents are<br>driving <span style="color:#d4870a;">25+ miles</span> to volunteer<br>in Charlotte every week.</h2>
  <div class="stat-grid" style="margin-top:32px;">
    <div class="stat-card">
      <div class="sn">25mi</div>
      <div class="sl">Average distance from LKN to Charlotte volunteer sites via I-77</div>
    </div>
    <div class="stat-card">
      <div class="sn">30–90</div>
      <div class="sl">Minutes each way depending on rush hour on I-77 North Corridor</div>
    </div>
    <div class="stat-card">
      <div class="sn">831%</div>
      <div class="sl">Population growth in LKN area from 1990–2016 — fastest in NC</div>
    </div>
    <div class="stat-card">
      <div class="sn">130K+</div>
      <div class="sl">Residents now in North Mecklenburg & South Iredell combined</div>
    </div>
  </div>
  <p class="sub" style="margin-top:24px;font-size:.88rem;">While LKN residents drive south to volunteer, their own neighbors — the elderly, food-insecure, unemployed, and underserved — are waiting for resources that never arrive.</p>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 3 — THE DISCONNECT
═══════════════════════════════════════════════════════ -->

<div class="slide s-dark" id="s3">
  <div class="eyebrow">The Disconnect</div>
  <h2 class="slide-h" style="text-align:center;">The generosity was always here.<br>The <span style="color:#d4870a;">connection</span> wasn't.</h2>
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:24px;width:100%;max-width:900px;margin-top:32px;">
    <div style="background:rgba(220,38,38,.1);border:1px solid rgba(220,38,38,.25);border-radius:14px;padding:28px;">
      <div style="font-size:1.8rem;margin-bottom:12px;">🚗</div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;font-size:1rem;color:#fca5a5;margin-bottom:10px;">What was happening</div>
      <div style="font-size:.82rem;color:rgba(255,255,255,.7);line-height:1.8;">
        LKN volunteers driving 25+ miles to Charlotte weekly<br>
        Nonprofits cold-calling businesses for donations one at a time<br>
        Students losing service hours with no tracking system<br>
        30+ local nonprofits operating in silos with no shared infrastructure<br>
        Businesses fielding repeated donation requests with no central answer<br>
        Grants going unclaimed because nonprofits didn't know they existed
      </div>
    </div>
    <div style="background:rgba(21,128,61,.1);border:1px solid rgba(21,128,61,.3);border-radius:14px;padding:28px;">
      <div style="font-size:1.8rem;margin-bottom:12px;">🌐</div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;font-size:1rem;color:#86efac;margin-bottom:10px;">What was needed</div>
      <div style="font-size:.82rem;color:rgba(255,255,255,.7);line-height:1.8;">
        A platform that matches LKN volunteers to LKN nonprofits locally<br>
        One place for businesses to post all their giving — once<br>
        Verified service hour tracking for students across the region<br>
        A shared infrastructure all 30+ nonprofits could plug into<br>
        A single destination that tells the whole community's story<br>
        Grant discovery filtered to each nonprofit's specific mission
      </div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 4 — THE NEED IN OUR OWN BACKYARD
═══════════════════════════════════════════════════════ -->

<div class="slide s-dark" id="s4">
  <div class="eyebrow">The Need Right Here</div>
  <h2 class="slide-h" style="text-align:center;">North Mecklenburg & South Iredell<br>have <span style="color:#d4870a;">unmet needs</span> that are growing<br>as fast as the population.</h2>
  <div class="feat-list" style="margin-top:28px;">
    <div class="feat">
      <div class="fi">🥗</div>
      <div><strong>Food Insecurity</strong><span>Bags of Hope LKN serves 576+ food-insecure children weekly during the school year — in Lake Norman, not Charlotte.</span></div>
    </div>
    <div class="feat">
      <div class="fi">🏠</div>
      <div><strong>Housing Instability</strong><span>Affordable housing remains a critical gap. The Ada Jenkins Center is pursuing ground-lease affordable housing for families at 80% area median income.</span></div>
    </div>
    <div class="feat">
      <div class="fi">👵</div>
      <div><strong>Senior Isolation</strong><span>LKN's rapid growth brought an aging population without proportional senior services. Seasons of Giving LKN addresses this gap weekly.</span></div>
    </div>
    <div class="feat">
      <div class="fi">🧠</div>
      <div><strong>Mental Health Access</strong><span>The LKN Community Health Clinic operates across North Mecklenburg serving patients below the poverty line — with $100K in county grant support.</span></div>
    </div>
    <div class="feat">
      <div class="fi">💼</div>
      <div><strong>Workforce Gaps</strong><span>Rapid growth created service industry and skills gaps. The Ada Jenkins Center has run VITA tax prep, saving low-income families $75,000+ annually.</span></div>
    </div>
    <div class="feat">
      <div class="fi">👶</div>
      <div><strong>Youth Support</strong><span>The Cool Kids Campaign supports children with cancer in Huntersville. Peninsula Community Foundation has contributed $2M+ to local North Mecklenburg charities since 2001.</span></div>
    </div>
  </div>
  <p class="sub" style="margin-top:20px;font-size:.82rem;">These needs don't require a drive to Charlotte to address. They're here. The volunteers and donors needed to serve them — are also here. They just weren't connected.</p>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 5 — INTRODUCING LINK
═══════════════════════════════════════════════════════ -->

<div class="slide s-title" id="s5">
  <div class="eyebrow">The Solution</div>
  <h1 class="hero">Introducing the<br><span>LINK Community Hub</span></h1>
  <p class="sub">Lake Norman's first shared community ecosystem — connecting every person, organization, and resource in the region through one platform.</p>
  <div class="pills" style="margin-top:28px;">
    <div class="pill">linkcommunityhub.com</div>
    <div class="pill gold">Live Now</div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 6 — HOW IT WORKS
═══════════════════════════════════════════════════════ -->

<div class="slide s-navy" id="s6">
  <div class="eyebrow">The Ecosystem</div>
  <h2 class="slide-h" style="text-align:center;margin-bottom:28px;">How being <span style="color:#fde68a;">connected</span> changes everything</h2>
  <div class="flow">
    <div class="flow-step">
      <div class="flow-num">1</div>
      <div class="flow-text">
        <strong>Volunteers sign up — and get matched locally</strong>
        <span>Students, adults, school groups, NHS chapters, sports teams, and corporate employees register on LINK and are matched to LKN nonprofits by interest and location. No more driving 30 minutes to volunteer when the need is 5 minutes away.</span>
      </div>
    </div>
    <div class="flow-step">
      <div class="flow-num">2</div>
      <div class="flow-text">
        <strong>Businesses post once — every nonprofit sees it</strong>
        <span>A business submits one form listing their donation, auction item, or sponsorship. Every member nonprofit can browse and claim what fits their mission directly. No cold calls. No repeated asks. Done for the year.</span>
      </div>
    </div>
    <div class="flow-step">
      <div class="flow-num">3</div>
      <div class="flow-text">
        <strong>Nonprofits find grants filtered to their mission</strong>
        <span>The platform surfaces local, state, and federal grant opportunities filtered by each nonprofit's service area — food & hunger, senior services, youth education, mental health, and more. Grants that used to go unclaimed now get found.</span>
      </div>
    </div>
    <div class="flow-step">
      <div class="flow-num">4</div>
      <div class="flow-text">
        <strong>The community gathers — quarterly, in person</strong>
        <span>Every quarter, LINK brings nonprofit leaders, community partners, businesses, and volunteers together for a working roundtable. Shared resources. Real partnerships. The kind of collaboration that doesn't happen by accident.</span>
      </div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 7 — WHAT'S INSIDE THE HUB
═══════════════════════════════════════════════════════ -->

<div class="slide s-dark" id="s7">
  <div class="eyebrow">What's Inside</div>
  <h2 class="slide-h" style="text-align:center;margin-bottom:24px;">Every tool the community needs.<br><span style="color:#d4870a;">One platform.</span></h2>
  <div class="feat-list">
    <div class="feat">
      <div class="fi">🌐</div>
      <div><strong>Nonprofit Directory</strong><span>30+ member nonprofits with mission, contact, volunteer, and donate links — all verified and searchable.</span></div>
    </div>
    <div class="feat">
      <div class="fi">📋</div>
      <div><strong>Live Volunteer Board</strong><span>Real-time volunteer opportunities posted by member nonprofits. Filter by category, urgency, and location.</span></div>
    </div>
    <div class="feat">
      <div class="fi">🎓</div>
      <div><strong>Student Portal</strong><span>Free verified service hour logging. Badges, leaderboard, and $500 quarterly scholarship for top student volunteers.</span></div>
    </div>
    <div class="feat">
      <div class="fi">🏫</div>
      <div><strong>Groups & Schools</strong><span>NHS chapters, sports teams, clubs, and civic groups register collectively and track community hours as a unit.</span></div>
    </div>
    <div class="feat">
      <div class="fi">📥</div>
      <div><strong>In-Kind & Auction Board</strong><span>Businesses post goods, services, and auction items. Member nonprofits claim directly with one-click connection to the donor.</span></div>
    </div>
    <div class="feat">
      <div class="fi">🏆</div>
      <div><strong>Grant Opportunities</strong><span>Local, state, and federal grants filtered to each nonprofit's service area. Submit form for member NPs to add new opportunities.</span></div>
    </div>
    <div class="feat">
      <div class="fi">📊</div>
      <div><strong>Community Data</strong><span>Mecklenburg and Iredell county data for grant writing, impact reporting, and community storytelling.</span></div>
    </div>
    <div class="feat">
      <div class="fi">🔑</div>
      <div><strong>Member Portal</strong><span>Each nonprofit gets their own portal — profile, stats, volunteer tracking, grant recommendations, and in-kind claims.</span></div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 8 — DEMO VIDEO 1
═══════════════════════════════════════════════════════ -->

<div class="slide s-dark" id="s8">
  <div class="eyebrow" style="margin-bottom:8px;">See It In Action</div>
  <h2 class="slide-h" style="text-align:center;margin-bottom:20px;">Watch How It <span style="color:#d4870a;">All Works</span></h2>
  <div class="video-tabs">
    <div class="vtab active" onclick="switchVideo('https://www.youtube.com/embed/rAz_obsKh4Y?autoplay=1&mute=0&rel=0','v1',this)">▶ LINK LKN Overview</div>
    <div class="vtab" onclick="switchVideo('https://www.youtube.com/embed/l3oIv2ffteA?autoplay=1&mute=0&rel=0','v1',this)">▶ Community in Action</div>
  </div>
  <div class="video-container">
    <iframe id="v1" src="https://www.youtube.com/embed/rAz_obsKh4Y?autoplay=1&mute=0&rel=0&enablejsapi=1" allow="autoplay; encrypted-media; picture-in-picture" allowfullscreen></iframe>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 9 — WHO IT'S FOR
═══════════════════════════════════════════════════════ -->

<div class="slide s-dark" id="s9">
  <div class="eyebrow">Who It Serves</div>
  <h2 class="slide-h" style="text-align:center;margin-bottom:28px;">Built for <span style="color:#d4870a;">every part</span> of Lake Norman</h2>
  <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:14px;width:100%;max-width:960px;">
    <div style="background:rgba(255,255,255,.06);border-radius:14px;padding:22px;border-top:3px solid #d4870a;">
      <div style="font-size:1.8rem;margin-bottom:10px;">🌐</div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;color:#fde68a;font-size:.92rem;margin-bottom:8px;">Nonprofits — $200/yr</div>
      <div style="font-size:.76rem;color:rgba(255,255,255,.7);line-height:1.7;">Member portal · Volunteer matching · Grant discovery · In-kind board · Quarterly roundtables · Social features</div>
    </div>
    <div style="background:rgba(255,255,255,.06);border-radius:14px;padding:22px;border-top:3px solid #1d4e9f;">
      <div style="font-size:1.8rem;margin-bottom:10px;">💼</div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;color:#93c5fd;font-size:.92rem;margin-bottom:8px;">Businesses — Free + Tiers</div>
      <div style="font-size:.76rem;color:rgba(255,255,255,.7);line-height:1.7;">Post donations once · Community Supporter decal · No-Solicitation sticker · Annual giving summary · Social recognition</div>
    </div>
    <div style="background:rgba(255,255,255,.06);border-radius:14px;padding:22px;border-top:3px solid #15803d;">
      <div style="font-size:1.8rem;margin-bottom:10px;">🎓</div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;color:#86efac;font-size:.92rem;margin-bottom:8px;">Students — Free</div>
      <div style="font-size:.76rem;color:rgba(255,255,255,.7);line-height:1.7;">Verified service hours · Badges · Leaderboard · Scholarship eligibility · College app documentation</div>
    </div>
    <div style="background:rgba(255,255,255,.06);border-radius:14px;padding:22px;border-top:3px solid #7c3aed;">
      <div style="font-size:1.8rem;margin-bottom:10px;">🏫</div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;color:#c4b5fd;font-size:.92rem;margin-bottom:8px;">Schools & Groups — Free</div>
      <div style="font-size:.76rem;color:rgba(255,255,255,.7);line-height:1.7;">NHS chapters · Sports teams · Civic groups · Collective hour tracking · Community leaderboard presence</div>
    </div>
    <div style="background:rgba(255,255,255,.06);border-radius:14px;padding:22px;border-top:3px solid #ea580c;">
      <div style="font-size:1.8rem;margin-bottom:10px;">🙋</div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;color:#fdba74;font-size:.92rem;margin-bottom:8px;">Adult Volunteers — Free</div>
      <div style="font-size:.76rem;color:rgba(255,255,255,.7);line-height:1.7;">Browse live NP needs · Sign up directly · Log hours · Build your community profile · Earn recognition</div>
    </div>
    <div style="background:rgba(255,255,255,.06);border-radius:14px;padding:22px;border-top:3px solid #0891b2;">
      <div style="font-size:1.8rem;margin-bottom:10px;">🏘️</div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;color:#67e8f9;font-size:.92rem;margin-bottom:8px;">Neighborhoods — Free</div>
      <div style="font-size:.76rem;color:rgba(255,255,255,.7);line-height:1.7;">Register as civic group · Track member volunteer hours · Appear on the community leaderboard as a group</div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 10 — COMMUNITY RECOGNITION STICKERS
═══════════════════════════════════════════════════════ -->

<div class="slide s-gold" id="s10">
  <div class="eyebrow light">Community Recognition</div>
  <h2 class="slide-h" style="text-align:center;margin-bottom:8px;">Every contributor gets<br>officially <span style="color:#fde68a;">recognized.</span></h2>
  <p class="sub" style="margin-bottom:32px;font-size:.9rem;">Two digital decals awarded to every business, school, and community partner that participates in LINK.</p>
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:24px;width:100%;max-width:800px;">
    <div style="background:rgba(0,0,0,.25);border-radius:16px;padding:32px;text-align:center;border:2px solid rgba(253,230,138,.3);">
      <img src="data:image/png;base64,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" alt="Community Certified Partner Badge" style="width:110px;height:110px;object-fit:contain;margin-bottom:10px;filter:drop-shadow(0 4px 12px rgba(0,0,0,.4));">
      <div style="font-family:Montserrat,sans-serif;font-weight:900;font-size:1.15rem;color:#fde68a;margin-bottom:10px;">LINK Community Certified Partner</div>
      <div style="font-size:.84rem;color:rgba(255,255,255,.8);line-height:1.7;">Awarded to every business, school, or community member that donates, fundraises, sponsors, or gives back through LINK — in any form.</div>
      <div style="margin-top:16px;font-size:.72rem;font-weight:700;color:#fde68a;letter-spacing:.5px;">DISPLAY ON: Storefront · Website · Email · Social Media · Print</div>
    </div>
    <div style="background:rgba(0,0,0,.25);border-radius:16px;padding:32px;text-align:center;border:2px solid rgba(147,197,253,.3);">
      <div style="font-size:3.5rem;margin-bottom:12px;">🔵</div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;font-size:1.15rem;color:#93c5fd;margin-bottom:10px;">No-Solicitation Platform Participant</div>
      <div style="font-size:.84rem;color:rgba(255,255,255,.8);line-height:1.7;">For businesses posting on the hub. Display it publicly to tell nonprofits: <em>"Our giving is listed on the LINK Hub — find us there. No individual asks needed."</em></div>
      <div style="margin-top:16px;font-size:.72rem;font-weight:700;color:#93c5fd;letter-spacing:.5px;">ELIMINATES: Repeated asks · Phone calls · Wasted time</div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 11 — SPONSORSHIP TIERS
═══════════════════════════════════════════════════════ -->

<div class="slide s-navy" id="s11">
  <div class="eyebrow">Community Sponsorship</div>
  <h2 class="slide-h" style="text-align:center;margin-bottom:8px;">Invest in Lake Norman.<br><span style="color:#fde68a;">Build your brand.</span> Be remembered.</h2>
  <p class="sub" style="margin-bottom:28px;font-size:.86rem;">All tiers include both community decals, social recognition, newsletter mention, and event invitations.</p>
  <div class="tier-grid">
    <div class="tier-card" style="background:rgba(21,128,61,.15);border:1.5px solid rgba(21,128,61,.4);">
      <div class="t-icon">🌱</div>
      <div class="t-name">Community Seed</div>
      <div class="t-price">$250<span style="font-size:.75rem;font-weight:400;opacity:.7;">/yr</span></div>
      <div class="t-perks">Both stickers · Name listed on hub · Social thank-you post · Invited to community mingles</div>
    </div>
    <div class="tier-card" style="background:rgba(212,135,10,.15);border:1.5px solid rgba(212,135,10,.4);">
      <div class="t-icon">⭐</div>
      <div class="t-name">Community Builder</div>
      <div class="t-price">$500<span style="font-size:.75rem;font-weight:400;opacity:.7;">/yr</span></div>
      <div class="t-perks">Logo on hub · Event materials · Quarterly social spotlight · Roundtable invitations</div>
    </div>
    <div class="tier-card" style="background:rgba(29,78,159,.25);border:2px solid #1d4e9f;position:relative;">
      <div style="position:absolute;top:-12px;left:50%;transform:translateX(-50%);background:#d4870a;color:#fff;font-size:.6rem;font-weight:800;padding:3px 12px;border-radius:100px;white-space:nowrap;">MOST POPULAR</div>
      <div class="t-icon">🏆</div>
      <div class="t-name">Community Champion</div>
      <div class="t-price">$1,500<span style="font-size:.75rem;font-weight:400;opacity:.7;">/yr</span></div>
      <div class="t-perks">Homepage logo · Event banner · Monthly recognition · Leaderboard co-sponsor · 2 event seats/qtr</div>
    </div>
    <div class="tier-card" style="background:linear-gradient(135deg,rgba(13,31,69,.8),rgba(29,78,159,.4));border:1.5px solid rgba(253,230,138,.3);">
      <div class="t-icon">👑</div>
      <div class="t-name">Presenting Sponsor</div>
      <div class="t-price" style="color:#fff;">$5,000<span style="font-size:.75rem;font-weight:400;opacity:.7;">/yr</span></div>
      <div class="t-perks">"Presented by You" on hub · Speaking slot · Named scholarship · Press release · VIP seats</div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 12 — THE NUMBERS
═══════════════════════════════════════════════════════ -->

<div class="slide s-green" id="s12">
  <div class="eyebrow">The Impact So Far</div>
  <h2 class="slide-h" style="text-align:center;margin-bottom:32px;">What <span style="color:#fde68a;">connected</span> looks like<br>in real numbers</h2>
  <div class="stat-grid">
    <div class="stat-card">
      <div class="sn">30+</div>
      <div class="sl">Member nonprofits in the LINK LKN ecosystem</div>
    </div>
    <div class="stat-card">
      <div class="sn">$200</div>
      <div class="sl">Annual NP membership — less than one hour of missed opportunity</div>
    </div>
    <div class="stat-card">
      <div class="sn">$2M+</div>
      <div class="sl">Contributed to North Mecklenburg charities by Peninsula Community Foundation alone since 2001</div>
    </div>
    <div class="stat-card">
      <div class="sn">576</div>
      <div class="sl">Food-insecure children served weekly by Bags of Hope LKN — in Lake Norman</div>
    </div>
    <div class="stat-card">
      <div class="sn">4</div>
      <div class="sl">Counties connected: Mecklenburg, Iredell, Lincoln, Catawba</div>
    </div>
    <div class="stat-card">
      <div class="sn">$0</div>
      <div class="sl">Cost to participate as a student, adult volunteer, school, or neighborhood group</div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 13 — THE VISION
═══════════════════════════════════════════════════════ -->

<div class="slide s-title" id="s13">
  <div class="eyebrow">The Vision</div>
  <h1 class="hero" style="font-size:3rem;">A Lake Norman where<br>the person who <span>needs help</span><br>and the person who <span>can help</span><br>are never more than<br><span style="color:#fff;font-size:4rem;">one click apart.</span></h1>
</div>

<!-- ═══════════════════════════════════════════════════════
     SLIDE 14 — JOIN / CONTACT / QR
═══════════════════════════════════════════════════════ -->

<div class="slide s-dark" id="s14">
  <div class="eyebrow" style="margin-bottom:16px;">Join the Ecosystem</div>
  <h2 class="slide-h" style="text-align:center;margin-bottom:32px;">Your next step starts<br><span style="color:#d4870a;">right here.</span></h2>
  <div class="contact-grid">
    <div class="contact-info">
      <div class="contact-row">
        <div class="ci">🌐</div>
        <div>
          <strong>Explore the Hub</strong>
          <a href="https://www.linkcommunityhub.com" target="_blank">www.linkcommunityhub.com</a>
        </div>
      </div>
      <div class="contact-row">
        <div class="ci">📅</div>
        <div>
          <strong>Schedule a 15-Minute Call</strong>
          <a href="https://calendly.com/linklakenorman" target="_blank">calendly.com/linklakenorman</a>
        </div>
      </div>
      <div class="contact-row">
        <div class="ci">📧</div>
        <div>
          <strong>Email Us Directly</strong>
          <a href="mailto:info@linklakenorman.com">info@linklakenorman.com</a>
        </div>
      </div>
      <div class="contact-row">
        <div class="ci">📍</div>
        <div>
          <strong>Serving</strong>
          <span>North Mecklenburg & South Iredell, NC</span>
        </div>
      </div>
      <div class="contact-row">
        <div class="ci">🎬</div>
        <div>
          <strong>Watch the Demo</strong>
          <a href="https://youtu.be/rAz_obsKh4Y" target="_blank">youtu.be/rAz_obsKh4Y</a>
        </div>
      </div>
      <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:8px;">
        <div style="background:rgba(21,128,61,.2);border:1px solid rgba(21,128,61,.4);border-radius:100px;padding:6px 16px;font-size:.74rem;font-weight:700;color:#86efac;">Nonprofits: $200/yr</div>
        <div style="background:rgba(29,78,159,.2);border:1px solid rgba(29,78,159,.4);border-radius:100px;padding:6px 16px;font-size:.74rem;font-weight:700;color:#93c5fd;">Businesses: Start Free</div>
        <div style="background:rgba(212,135,10,.2);border:1px solid rgba(212,135,10,.4);border-radius:100px;padding:6px 16px;font-size:.74rem;font-weight:700;color:#fde68a;">Volunteers & Students: Free</div>
      </div>
    </div>
    <div style="display:flex;flex-direction:column;align-items:center;gap:16px;">
      <div class="qr-box">
        <!-- QR code for linkcommunityhub.com - SVG placeholder styled as QR -->
        <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
          <!-- QR outer frame -->
          <rect x="5" y="5" width="30" height="30" fill="none" stroke="#0d1f45" stroke-width="3"/>
          <rect x="10" y="10" width="20" height="20" fill="#0d1f45"/>
          <rect x="65" y="5" width="30" height="30" fill="none" stroke="#0d1f45" stroke-width="3"/>
          <rect x="70" y="10" width="20" height="20" fill="#0d1f45"/>
          <rect x="5" y="65" width="30" height="30" fill="none" stroke="#0d1f45" stroke-width="3"/>
          <rect x="10" y="70" width="20" height="20" fill="#0d1f45"/>
          <!-- Data modules -->
          <rect x="40" y="5" width="5" height="5" fill="#0d1f45"/>
          <rect x="50" y="5" width="5" height="5" fill="#0d1f45"/>
          <rect x="55" y="5" width="5" height="5" fill="#0d1f45"/>
          <rect x="40" y="15" width="5" height="5" fill="#0d1f45"/>
          <rect x="50" y="15" width="5" height="5" fill="#0d1f45"/>
          <rect x="40" y="25" width="5" height="5" fill="#0d1f45"/>
          <rect x="60" y="15" width="5" height="5" fill="#0d1f45"/>
          <rect x="5" y="40" width="5" height="5" fill="#0d1f45"/>
          <rect x="15" y="40" width="5" height="5" fill="#0d1f45"/>
          <rect x="25" y="40" width="5" height="5" fill="#0d1f45"/>
          <rect x="5" y="50" width="5" height="5" fill="#0d1f45"/>
          <rect x="20" y="50" width="5" height="5" fill="#0d1f45"/>
          <rect x="30" y="50" width="5" height="5" fill="#0d1f45"/>
          <rect x="5" y="60" width="5" height="5" fill="#0d1f45"/>
          <rect x="15" y="60" width="5" height="5" fill="#0d1f45"/>
          <rect x="40" y="40" width="5" height="5" fill="#0d1f45"/>
          <rect x="50" y="40" width="5" height="5" fill="#0d1f45"/>
          <rect x="60" y="40" width="5" height="5" fill="#0d1f45"/>
          <rect x="70" y="40" width="5" height="5" fill="#0d1f45"/>
          <rect x="80" y="40" width="5" height="5" fill="#0d1f45"/>
          <rect x="90" y="40" width="5" height="5" fill="#0d1f45"/>
          <rect x="40" y="50" width="5" height="5" fill="#0d1f45"/>
          <rect x="55" y="50" width="5" height="5" fill="#0d1f45"/>
          <rect x="65" y="50" width="5" height="5" fill="#0d1f45"/>
          <rect x="85" y="50" width="5" height="5" fill="#0d1f45"/>
          <rect x="40" y="60" width="5" height="5" fill="#0d1f45"/>
          <rect x="50" y="60" width="5" height="5" fill="#0d1f45"/>
          <rect x="70" y="60" width="5" height="5" fill="#0d1f45"/>
          <rect x="80" y="60" width="5" height="5" fill="#0d1f45"/>
          <rect x="40" y="70" width="5" height="5" fill="#0d1f45"/>
          <rect x="55" y="70" width="5" height="5" fill="#0d1f45"/>
          <rect x="65" y="70" width="5" height="5" fill="#0d1f45"/>
          <rect x="75" y="70" width="5" height="5" fill="#0d1f45"/>
          <rect x="90" y="70" width="5" height="5" fill="#0d1f45"/>
          <rect x="40" y="80" width="5" height="5" fill="#0d1f45"/>
          <rect x="50" y="80" width="5" height="5" fill="#0d1f45"/>
          <rect x="60" y="80" width="5" height="5" fill="#0d1f45"/>
          <rect x="80" y="80" width="5" height="5" fill="#0d1f45"/>
          <rect x="40" y="90" width="5" height="5" fill="#0d1f45"/>
          <rect x="60" y="90" width="5" height="5" fill="#0d1f45"/>
          <rect x="70" y="90" width="5" height="5" fill="#0d1f45"/>
          <rect x="85" y="90" width="5" height="5" fill="#0d1f45"/>
        </svg>
        <span>Scan to visit<br>linkcommunityhub.com</span>
      </div>
      <div style="font-family:Montserrat,sans-serif;font-weight:900;font-size:1.6rem;color:#fff;text-align:center;line-height:1.2;">LINK<br><span style="color:#d4870a;font-size:.9rem;font-weight:700;">Community Hub</span></div>
    </div>
  </div>
</div>

</div><!-- /deck -->

<!-- NAVIGATION -->

<div class="nav" id="nav"></div>

<script>
const slides = document.querySelectorAll('.slide');
let current = 0;

function buildNav(){
  const nav = document.getElementById('nav');
  nav.innerHTML = '';
  
  const prev = document.createElement('button');
  prev.textContent = '← Prev';
  prev.onclick = () => goTo(current - 1);
  nav.appendChild(prev);
  
  slides.forEach((_, i) => {
    const dot = document.createElement('div');
    dot.className = 'dot' + (i === 0 ? ' active' : '');
    dot.onclick = () => goTo(i);
    nav.appendChild(dot);
  });
  
  const num = document.createElement('div');
  num.className = 'slide-num';
  num.id = 'slide-num';
  num.textContent = '1 / ' + slides.length;
  nav.appendChild(num);
  
  const next = document.createElement('button');
  next.textContent = 'Next →';
  next.onclick = () => goTo(current + 1);
  nav.appendChild(next);
}

function goTo(n){
  if(n < 0 || n >= slides.length) return;
  slides[current].classList.remove('active');
  document.querySelectorAll('.dot')[current].classList.remove('active');
  current = n;
  slides[current].classList.add('active');
  document.querySelectorAll('.dot')[current].classList.add('active');
  document.getElementById('slide-num').textContent = (current + 1) + ' / ' + slides.length;
}

// Keyboard navigation
document.addEventListener('keydown', e => {
  if(e.key === 'ArrowRight' || e.key === 'ArrowDown' || e.key === ' ') goTo(current + 1);
  if(e.key === 'ArrowLeft' || e.key === 'ArrowUp') goTo(current - 1);
});

// Video tab switcher
function switchVideo(src, iframeId, tab){
  document.getElementById(iframeId).src = src;
  document.querySelectorAll('.vtab').forEach(t => t.classList.remove('active'));
  tab.classList.add('active');
}

buildNav();
</script>

</body>
</html>
