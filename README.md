# Ocean-Rescue-Conservation-Alliance
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Ocean Conservation Adventure — Icons Edition</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    :root{
      --bg1:#023e8a; --bg2:#0077b6; --bg3:#0096c7;
      --accent:#90e0ef; --accent-2:#48cae4;
      --card-bg: rgba(0,0,50,0.6);
      --glass: rgba(255,255,255,0.06);
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: linear-gradient(180deg,var(--bg1),var(--bg2),var(--bg3));
      color:#fff;
      min-height:100vh;
      display:flex;
      flex-direction:column;
      align-items:center;
      gap:18px;
      padding:22px;
    }

    header{max-width:960px; width:100%; text-align:center}
    h1{margin:6px 0 0; font-size:clamp(20px,3vw,34px)}
    p.lead{margin:6px 0 12px; opacity:0.95}

    /* meters */
    #meters{
      display:flex;
      gap:14px;
      width:100%;
      max-width:960px;
      justify-content:space-between;
      align-items:center;
    }
    .meter{
      flex:1 1 0;
      background:var(--glass);
      padding:12px;
      border-radius:10px;
      text-align:left;
      box-shadow: 0 6px 18px rgba(0,0,0,0.15) inset;
    }
    .meter label{display:block; font-weight:700; margin-bottom:8px; font-size:13px}
    .meter .bar-wrap{display:flex; gap:8px; align-items:center}
    progress{width:100%; height:14px; appearance:none; border-radius:10px; overflow:hidden}
    progress::-webkit-progress-bar{background:rgba(255,255,255,0.12); border-radius:10px}
    progress::-webkit-progress-value{background:linear-gradient(90deg,var(--accent),var(--accent-2)); border-radius:10px}
    .meter .val{min-width:36px; text-align:right; font-weight:700}

    /* scenario card */
    #scenario{
      width:100%;
      max-width:960px;
      background:var(--card-bg);
      border-radius:14px;
      padding:18px;
      display:flex;
      gap:14px;
      align-items:center;
      box-shadow:0 6px 30px rgba(0,0,0,0.2);
    }
    #icon{
      width:92px; height:92px;
      background:rgba(255,255,255,0.03);
      border-radius:12px;
      display:flex;
      align-items:center;
      justify-content:center;
      flex-shrink:0;
      padding:12px;
    }
    #scenario-content{flex:1}
    #scenario-text{margin:0 0 12px; font-size:18px; font-weight:600}
    #scenario-sub{margin:0; opacity:0.9; font-size:13px}

    #choices{display:flex; flex-wrap:wrap; gap:10px; margin-top:14px}
    #choices button{
      background:linear-gradient(180deg,var(--accent),var(--accent-2));
      border:none;
      color:#01303a;
      padding:10px 14px;
      border-radius:8px;
      cursor:pointer;
      font-weight:700;
      box-shadow: 0 6px 18px rgba(0,0,0,0.12);
    }
    #choices button.secondary{
      background:transparent;
      color:#fff;
      border:1px solid rgba(255,255,255,0.12);
    }
    #choices button:hover{transform:translateY(-3px)}
    #end-message{font-size:18px; font-weight:800; margin-top:6px; text-align:center}

    footer{opacity:0.9; font-size:13px}
    @media (max-width:720px){
      #meters{flex-direction:column}
      #scenario{flex-direction:column; align-items:stretch}
      #icon{width:70px;height:70px}
    }
  </style>
</head>
<body>
  <header>
    <h1>🌊 Ocean Conservation Adventure</h1>
    <p class="lead">Decide for the ocean — balance ecosystem recovery with political pressures. Icons show scenario type.</p>
  </header>

  <div id="meters" aria-hidden="true">
    <div class="meter" title="Ocean Health">
      <label>🌍 Ocean Health</label>
      <div class="bar-wrap">
        <progress id="oceanHealth" value="50" max="100"></progress>
        <div class="val" id="oceanVal">50</div>
      </div>
    </div>
    <div class="meter" title="Marine Life">
      <label>🐠 Marine Life</label>
      <div class="bar-wrap">
        <progress id="marineLife" value="50" max="100"></progress>
        <div class="val" id="marineVal">50</div>
      </div>
    </div>
    <div class="meter" title="Government Relations">
      <label>🏛️ Government Relations</label>
      <div class="bar-wrap">
        <progress id="govRelations" value="50" max="100"></progress>
        <div class="val" id="govVal">50</div>
      </div>
    </div>
  </div>

  <section id="scenario" role="region" aria-labelledby="scenario-text">
    <div id="icon" aria-hidden="true"></div>
    <div id="scenario-content">
      <p id="scenario-text">Loading scenario...</p>
      <p id="scenario-sub">Make a decision — each choice affects the meters and future scenarios.</p>
      <div id="choices" aria-live="polite"></div>
    </div>
  </section>

  <div id="end-message" role="status" aria-live="polite"></div>

  <footer>Tip: replay with different choices to discover alternate endings.</footer>

  <script>
    // -------------------------
    // Inline SVG icon library
    // -------------------------
    const ICONS = {
      trawling: `<svg viewBox="0 0 64 64" width="72" height="72" fill="none" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#90e0ef" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 44s10-6 28-6 24 6 24 6" /><path d="M10 42c.6-5 4-12 10-14" /><path d="M46 22v-8l-8 2" /></g></svg>`,
      oil: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd166" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" fill="none"><path d="M32 12c0 6-8 10-8 16 0 8 8 8 8 20 0-12 8-12 8-20 0-6-8-10-8-16z"/></g></svg>`,
      reef: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#80ffdb" stroke-width="2.2" fill="none"><path d="M18 44c4-10 14-14 28-12" /><path d="M22 40c0-8 6-14 10-14" /><circle cx="44" cy="26" r="3"/></g></svg>`,
      plastic: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffadad" stroke-width="2" fill="none"><path d="M20 16h24l-2 10H22z"/><path d="M26 26v18M38 26v18" stroke-linecap="round"/></g></svg>`,
      fishing: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#caf0f8" stroke-width="2.5" fill="none"><path d="M10 12c10 4 20 0 30 6" /><path d="M40 22c-2 6-12 10-18 6" /><path d="M34 30l6 6" /></g></svg>`,
      globe: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd6a5" stroke-width="2" fill="none"><circle cx="32" cy="32" r="14"/><path d="M18 32h28M32 18v28"/></g></svg>`,
      shield: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><path d="M32 12l14 6v10c0 12-14 18-14 18s-14-6-14-18V18l14-6z" stroke="#bde0fe" stroke-width="2.5" fill="none"/></svg>`,
      pickaxe: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd6a5" stroke-width="2.5" fill="none"><path d="M12 46l18-18M32 26l18-18M42 36l10-10" /></g></svg>`,
      whale: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><path d="M8 36c8-8 26-10 36-6 6 3 10 8 10 8s-8 2-14 2c-8 0-20 2-32-4z" stroke="#bde0fe" stroke-width="2.2" fill="none"/><circle cx="26" cy="32" r="2" fill="#bde0fe"/></svg>`,
      wind: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#c7f9cc" stroke-width="2.2" fill="none"><path d="M20 40v-18l4-6 6 4" /><circle cx="44" cy="22" r="2"/><path d="M48 28v12" /></g></svg>`,
      thermometer: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffadad" stroke-width="2.2" fill="none"><rect x="28" y="12" width="8" height="28" rx="4"/><circle cx="32" cy="48" r="6"/></g></svg>`,
      beaker: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><path d="M22 12h20l-6 12v14c0 6-8 6-8 0V24L22 12z" stroke="#ffd6a5" stroke-width="2.2" fill="none"/></svg>`,
      wave: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><path d="M4 44c8-10 20-12 28-6 8-6 20-4 28 6" stroke="#90e0ef" stroke-width="2.2" fill="none"/></svg>`,
      barrel: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd166" stroke-width="2.4" fill="none"><rect x="18" y="18" width="28" height="28" rx="6"/><path d="M18 26h28M18 38h28"/></g></svg>`,
      net: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#caf0f8" stroke-width="1.8" fill="none"><path d="M10 40c14-10 38-10 44 0M10 30c14-8 38-8 44 0M20 18l12 12"/></g></svg>`,
      gavel: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd6a5" stroke-width="2" fill="none"><path d="M18 44l20-20M36 26l10-6M44 34l-6 4"/></g></svg>`,
      handshake: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#c7f9cc" stroke-width="2" fill="none"><path d="M12 34c8-10 24-10 36 0" /><path d="M22 26l8 8"/></g></svg>`,
      skull: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffadad" stroke-width="2" fill="none"><circle cx="32" cy="28" r="10"/><path d="M24 38h16" /></g></svg>`,
      pirate: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd166" stroke-width="2" fill="none"><path d="M14 12h36v24L32 44 14 36V12z"/><path d="M22 22l20 12"/></g></svg>`,
      reefblock: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#80ffdb" stroke-width="2" fill="none"><rect x="12" y="28" width="12" height="12" rx="2"/><rect x="28" y="22" width="12" height="18" rx="2"/></g></svg>`,
      dna: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd6a5" stroke-width="2" fill="none"><path d="M18 14c6 6 6 30 0 36M46 14c-6 6-6 30 0 36M32 18v28"/></g></svg>`,
      telescope: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#caf0f8" stroke-width="2" fill="none"><path d="M12 44l20-16 12 12" /><path d="M44 24l6-6"/></g></svg>`,
      radiation: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd166" stroke-width="2" fill="none"><circle cx="32" cy="32" r="6"/><path d="M16 32a16 16 0 0 0 32 0"/><path d="M18 18l12 12M46 46L34 34"/></g></svg>`,
      sunleaf: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#c7f9cc" stroke-width="2" fill="none"><circle cx="22" cy="18" r="6"/><path d="M36 28c6-6 12-4 18 2M10 46c10-12 26-8 34-12"/></g></svg>`,
      badge: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><path d="M32 12l10 6v14c0 8-10 12-10 12s-10-4-10-12V18l10-6z" stroke="#bde0fe" stroke-width="2.2" fill="none"/></svg>`,
      heartwhale: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#80ffdb" stroke-width="2" fill="none"><path d="M8 40c8-10 26-14 36-6 6 5 8 12 8 12"/><path d="M18 22c6 0 10-6 14-6"/></g></svg>`,
      cityfloat: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd6a5" stroke-width="2" fill="none"><rect x="12" y="22" width="10" height="16"/><rect x="26" y="18" width="12" height="20"/><path d="M10 44h44"/></g></svg>`,
      rocket: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><path d="M20 44c4-10 24-18 28-18 0 0-6 10-6 16 0 8-14 8-22 2z" stroke="#c7f9cc" stroke-width="2.2" fill="none"/></svg>`,
      megaphone: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#ffd6a5" stroke-width="2" fill="none"><path d="M12 28h14l12-8v28L26 36H12z"/><path d="M46 20v24"/></g></svg>`,
      scales: `<svg viewBox="0 0 64 64" width="72" height="72" xmlns="http://www.w3.org/2000/svg"><rect rx="8" width="64" height="64" fill="rgba(255,255,255,0.02)"/><g stroke="#bde0fe" stroke-width="2" fill="none"><path d="M32 12v8"/><path d="M16 30h32"/><path d="M20 30l6 10 6-10"/></g></svg>`
    };

    // -------------------------
    // game data & scenarios
    // -------------------------
    let stats = { ocean: 50, marine: 50, gov: 50 };
    let current = 1;

    // each scenario has iconKey to show corresponding SVG
    const scenarios = {
      1: { icon:'trawling', text:"Fishermen demand permission for deep-sea trawling." , choices:[
        {t:"Ban trawling", e:{o:10,m:15,g:-20}, next:2},
        {t:"Allow trawling", e:{o:-20,m:-15,g:25}, next:2}
      ]},
      2: { icon:'oil', text:"An offshore oil company requests drilling rights.", choices:[
        {t:"Ban drilling", e:{o:15,m:10,g:-20}, next:3},
        {t:"Approve drilling", e:{o:-25,m:-20,g:30}, next:3}
      ]},
      3: { icon:'reef', text:"Developers propose resorts near a coral atoll.", choices:[
        {t:"Protect the reef", e:{o:20,m:20,g:-15}, next:4},
        {t:"Approve resorts", e:{o:-15,m:-20,g:25}, next:4}
      ]},
      4: { icon:'plastic', text:"Plastic debris is choking coastal beaches. Push a ban?", choices:[
        {t:"Ban single-use plastics", e:{o:15,m:15,g:-10}, next:5},
        {t:"Do nothing", e:{o:-10,m:-10,g:5}, next:5}
      ]},
      5: { icon:'fishing', text:"Illegal fishing fleets are targeting your EEZ.", choices:[
        {t:"Crack down with patrols", e:{o:10,m:15,g:-10}, next:6},
        {t:"Turn a blind eye (trade $$$)", e:{o:-20,m:-15,g:10}, next:6}
      ]},
      6: { icon:'globe', text:"Global climate summit: will you participate?", choices:[
        {t:"Attend & commit", e:{o:20,m:10,g:-15}, next:7},
        {t:"Skip it for now", e:{o:-10,m:-5,g:10}, next:7}
      ]},
      7: { icon:'shield', text:"Proposal: expand Marine Protected Areas (MPAs).", choices:[
        {t:"Expand MPAs", e:{o:20,m:20,g:-20}, next:8},
        {t:"Reject MPAs", e:{o:-10,m:-15,g:15}, next:8}
      ]},
      8: { icon:'pickaxe', text:"A multinational wants to mine deep-sea minerals.", choices:[
        {t:"Reject mining", e:{o:15,m:10,g:-15}, next:9},
        {t:"Approve mining", e:{o:-25,m:-20,g:30}, next:9}
      ]},
      9: { icon:'whale', text:"Controversy: traditional whaling vs conservation.", choices:[
        {t:"Ban whaling", e:{o:10,m:20,g:-10}, next:10},
        {t:"Allow whaling limits", e:{o:-15,m:-20,g:15}, next:10}
      ]},
      10:{ icon:'wind', text:"Offshore wind project could power coastal cities.", choices:[
        {t:"Build wind farms", e:{o:15,m:5,g:-10}, next:11},
        {t:"Reject for now", e:{o:-10,m:0,g:10}, next:11}
      ]},
      11:{ icon:'thermometer', text:"A mass coral bleaching event hits the region.", choices:[
        {t:"Fund reef recovery & shading", e:{o:15,m:15,g:-15}, next:12},
        {t:"Cut spending", e:{o:-20,m:-20,g:10}, next:12}
      ]},
      12:{ icon:'beaker', text:"Scientists warn ocean acidification is accelerating.", choices:[
        {t:"Aggressive emissions cuts", e:{o:20,m:15,g:-20}, next:13},
        {t:"Delay action", e:{o:-15,m:-10,g:10}, next:13}
      ]},
      13:{ icon:'wave', text:"Sea level rise floods low-lying towns. Citizens demand defenses.", choices:[
        {t:"Build sea walls & nature buffers", e:{o:0,m:0,g:-15}, next:14},
        {t:"Prioritize other budgets", e:{o:-20,m:-10,g:10}, next:14}
      ]},
      14:{ icon:'barrel', text:"A tanker accident causes a major oil spill!", choices:[
        {t:"Massive cleanup & fines", e:{o:15,m:10,g:-20}, next:15},
        {t:"Downplay spill to protect industry", e:{o:-20,m:-20,g:15}, next:15}
      ]},
      15:{ icon:'net', text:"Fish stocks collapse — entire fisheries are at risk.", choices:[
        {t:"Emergency fishing moratorium", e:{o:15,m:20,g:-15}, next:16},
        {t:"Subsidize fishermen to keep them afloat", e:{o:-15,m:-20,g:15}, next:16}
      ]},
      16:{ icon:'gavel', text:"Trade partners threaten sanctions over unsustainable exports.", choices:[
        {t:"Comply & reform", e:{o:15,m:10,g:-15}, next:17},
        {t:"Resist sanctions", e:{o:-15,m:-10,g:20}, next:17}
      ]},
      17:{ icon:'handshake', text:"An international ocean treaty is on the table.", choices:[
        {t:"Sign the treaty", e:{o:20,m:15,g:-10}, next:18},
        {t:"Reject treaty", e:{o:-15,m:-15,g:15}, next:18}
      ]},
      18:{ icon:'skull', text:"A neighboring country dumps toxic waste into shared waters.", choices:[
        {t:"Confront & escalate diplomatically", e:{o:5,m:10,g:-10}, next:19},
        {t:"Ignore to preserve trade", e:{o:-15,m:-20,g:20}, next:19}
      ]},
      19:{ icon:'pirate', text:"Pirates & unregulated fleets exploit fisheries.", choices:[
        {t:"Fund maritime enforcement", e:{o:10,m:15,g:-15}, next:20},
        {t:"Let privateers handle it", e:{o:-20,m:-15,g:10}, next:20}
      ]},
      20:{ icon:'reefblock', text:"Proposal: large artificial reef program to restore habitat.", choices:[
        {t:"Fund the reefs", e:{o:20,m:20,g:-20}, next:21},
        {t:"Reject as costly", e:{o:-10,m:-10,g:10}, next:21}
      ]},
      21:{ icon:'dna', text:"Debate: approve genetically modified (GM) fish farming?", choices:[
        {t:"Allow GM fish (scale farming)", e:{o:-10,m:-15,g:20}, next:22},
        {t:"Ban GM fish", e:{o:10,m:15,g:-10}, next:22}
      ]},
      22:{ icon:'telescope', text:"Deep-ocean exploration & science initiative needs funding.", choices:[
        {t:"Fund research", e:{o:15,m:5,g:-10}, next:23},
        {t:"Cut funding", e:{o:-5,m:0,g:10}, next:23}
      ]},
      23:{ icon:'radiation', text:"Private firm proposes nuclear waste storage at sea.", choices:[
        {t:"Ban dumps", e:{o:20,m:20,g:-20}, next:24},
        {t:"Approve (money & jobs)", e:{o:-30,m:-25,g:25}, next:24}
      ]},
      24:{ icon:'sunleaf', text:"Should the nation accelerate a renewable energy transition?", choices:[
        {t:"Invest in solar/wind/tidal", e:{o:20,m:10,g:-15}, next:25},
        {t:"Stay with cheap fossil fuels", e:{o:-20,m:-15,g:20}, next:25}
      ]},
      25:{ icon:'badge', text:"International proposal: a joint Ocean Police Force to curb illegal activity.", choices:[
        {t:"Join the force", e:{o:15,m:15,g:-10}, next:26},
        {t:"Decline", e:{o:-10,m:-15,g:10}, next:26}
      ]},
      26:{ icon:'heartwhale', text:"Proposal: expand whale & marine mammal sanctuaries.", choices:[
        {t:"Approve sanctuary", e:{o:15,m:20,g:-10}, next:27},
        {t:"Reject sanctuary", e:{o:-15,m:-20,g:10}, next:27}
      ]},
      27:{ icon:'cityfloat', text:"Floating-city adaptation project for sea-rise refugees.", choices:[
        {t:"Support floating cities", e:{o:10,m:0,g:15}, next:28},
        {t:"Invest in relocation & habitat", e:{o:0,m:5,g:-10}, next:28}
      ]},
      28:{ icon:'rocket', text:"Government proposes big investment in space mining (divert funds).", choices:[
        {t:"Invest in space", e:{o:0,m:0,g:20}, next:29},
        {t:"Focus on Earth & oceans", e:{o:10,m:10,g:-10}, next:29}
      ]},
      29:{ icon:'megaphone', text:"Mass protests call for immediate climate action.", choices:[
        {t:"Support the protesters", e:{o:20,m:15,g:-20}, next:30},
        {t:"Crack down to keep order", e:{o:-10,m:-15,g:15}, next:30}
      ]},
      30:{ icon:'scales', text:"Final showdown: choose a national direction for oceans & economy.", choices:[
        {t:"Protect environment fully", e:{o:30,m:30,g:-30}, next:null},
        {t:"Seek compromise with industry", e:{o:10,m:5,g:10}, next:null}
      ]}
    };

    // Random global warming events (can trigger between scenarios)
    const randomEvents = [
      {txt:"🔥 Heatwave triggers mass coral bleaching!", e:{o:-15,m:-20,g:0}},
      {txt:"🌪️ Superstorm slams the coast — habitats damaged!", e:{o:-20,m:-15,g:-5}},
      {txt:"🌡️ Ocean acidification spike harms shellfish.", e:{o:-10,m:-15,g:0}},
      {txt:"🐟 Sudden fish die-off from warm currents!", e:{o:-10,m:-20,g:-5}}
    ];

    // -------------------------
    // UI helpers
    // -------------------------
    const el = id => document.getElementById(id);
    const iconEl = el('icon');
    const scenarioTextEl = el('scenario-text');
    const choicesEl = el('choices');
    const endEl = el('end-message');

    function renderIcon(key){
      iconEl.innerHTML = ICONS[key] || '';
    }

    function updateMetersUI(){
      const o = Math.round(stats.ocean), m=Math.round(stats.marine), g=Math.round(stats.gov);
      el('oceanHealth').value=o; el('oceanVal').textContent=o;
      el('marineLife').value=m; el('marineVal').textContent=m;
      el('govRelations').value=g; el('govVal').textContent=g;
      // subtle background tint based on ocean health
      const bg = `linear-gradient(180deg, rgba(2,62,138,${0.95 - (o/220)}), rgba(0,119,182,${0.95 - (o/300)}), rgba(0,180,216,${0.95 - (o/500)}))`;
      document.body.style.background = bg;
    }

    function clampStats(){
      stats.ocean = Math.max(0, Math.min(100, stats.ocean));
      stats.marine = Math.max(0, Math.min(100, stats.marine));
      stats.gov = Math.max(0, Math.min(100, stats.gov));
    }

    function maybeTriggerRandomEvent(){
      // probability increases as climate markers drop
      const p = 0.18 + (1 - ((stats.ocean/100 + stats.marine/100)/2)) * 0.22; // between ~0.18 and ~0.4
      if(Math.random() < p){
        const ev = randomEvents[Math.floor(Math.random()*randomEvents.length)];
        alert(ev.txt);
        stats.ocean += ev.e.o || 0;
        stats.marine += ev.e.m || 0;
        stats.gov += ev.e.g || 0;
        clampStats();
        updateMetersUI();
      }
    }

    // -------------------------
    // Scenario runner
    // -------------------------
    function showScenario(id){
      if(id === null){ endGame(); return; }
      const s = scenarios[id];
      if(!s){ endGame(); return; }
      current = id;
      renderIcon(s.icon);
      scenarioTextEl.textContent = s.text;
      choicesEl.innerHTML = '';
      endEl.textContent = '';
      // small helper subtext
      el('scenario-sub').textContent = "Choose an option — meters will update and the story continues.";

      s.choices.forEach((choice, idx)=>{
        const btn = document.createElement('button');
        btn.innerHTML = choice.t;
        // style secondary if effect is mostly negative for ocean
        if((choice.e.o||0) < 0 && (choice.e.m||0) < 0) btn.classList.add('secondary');
        btn.onclick = ()=>{
          // apply effects
          stats.ocean += (choice.e.o||0);
          stats.marine += (choice.e.m||0);
          stats.gov += (choice.e.g||0);
          clampStats();
          updateMetersUI();
          // random event
          maybeTriggerRandomEvent();
          // next scenario or end
          if(choice.next) showScenario(choice.next);
          else endGame();
        };
        choicesEl.appendChild(btn);
      });
    }

    // -------------------------
    // endgame logic
    // -------------------------
    function endGame(){
      // composite conditions and multiple endings
      clampStats();
      updateMetersUI();
      choicesEl.innerHTML = '';
      const o = stats.ocean, m = stats.marine, g = stats.gov;
      let msg='';
      if(o <= 0 || m <= 0){
        msg = "❌ Catastrophe — ocean ecosystems collapsed. This playthrough ends in ecological failure.";
      } else if(g <= 0){
        msg = "❌ Political ouster — you lost government support and were removed from office.";
      } else if(o >= 85 && m >= 85 && g >= 65){
        msg = "🏆 Triumphant balance — you achieved strong ocean recovery while maintaining political support. A best outcome!";
      } else if(o >= 80 && m >= 80){
        msg = "✅ Ocean Saved — ecosystems are thriving, but political friction remains.";
      } else if(g >= 85){
        msg = "💰 Government Win — strong political / economic gains, but ecosystems are degraded. A problematic victory.";
      } else if(o >= 60 && m >= 55 && g >= 40){
        msg = "⚖️ Fragile balance — you managed a workable compromise. Partial success.";
      } else {
        msg = "🔎 Mixed results — you survived but many challenges remain for the ocean.";
      }
      endEl.textContent = msg;
      // show replay buttons
      const replay = document.createElement('button');
      replay.textContent = "↺ Play again";
      replay.onclick = ()=>{ stats={ocean:50,marine:50,gov:50}; updateMetersUI(); showScenario(1); };
      replay.style.marginTop = '12px';
      replay.style.background = 'transparent';
      replay.style.border = '1px solid rgba(255,255,255,0.12)';
      replay.style.color = '#fff';
      replay.style.padding='8px 12px';
      replay.style.borderRadius='8px';
      choicesEl.appendChild(replay);
    }

    // initialize
    updateMetersUI();
    showScenario(1);
  </script>
</body>
</html>
