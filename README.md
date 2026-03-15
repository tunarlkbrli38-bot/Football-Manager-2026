# Football-Manager-2026
<!DOCTYPE html>
<html lang="az">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FC Mobile 26 & UCL Manager Ultimate</title>
<script src="https://sdk.crazygames.com/crazygames-sdk-v3.js"></script>
    <style>
        :root {
            --fc-green: #00ff85; --fc-blue: #00d4ff; --fc-gold: #f59e0b;
            --fc-bg: #020617;
            --ucl-blue: #001952; --ucl-gold: #d4af37; --ucl-neon: #00ff85;
        }
        body { font-family: 'Arial Black', sans-serif; background: var(--fc-bg); color: white; margin: 0; text-align: center; }
        .hidden { display: none !important; }

        /* Header */
        .header { background: #111827; padding: 15px; border-bottom: 3px solid var(--fc-green); display: flex; justify-content: space-between; position: sticky; top: 0; z-index: 1000; }
        .currency-box { display: flex; gap: 8px; }
        .coin { background: rgba(255,255,255,0.1); padding: 5px 12px; border-radius: 20px; font-size: 13px; border: 1px solid var(--fc-green); }

        /* Card System */
        .card-container { display: flex; flex-wrap: wrap; justify-content: center; gap: 12px; padding: 15px; }
        .card { 
            width: 105px; height: 155px; border-radius: 12px; position: relative;
            background: linear-gradient(145deg, #f59e0b, #78350f); border: 2px solid #fff;
            box-shadow: 0 5px 15px rgba(0,0,0,0.5);
        }
        .card.is-icon { background: linear-gradient(145deg, #ffffff, #9ca3af); color: black; border: 2px solid gold; }
        .card.locked { border: 3px solid var(--fc-blue); box-shadow: 0 0 20px var(--fc-blue); }
        
        .ovr-txt { position: absolute; top: 5px; left: 8px; font-size: 22px; font-weight: 900; text-shadow: 2px 2px #000; color: white; }
        .card.is-icon .ovr-txt { color: black; text-shadow: none; }

        .name-txt { 
            position: absolute; bottom: 38px; width: 100%; left: 0;
            background: rgba(0,0,0,0.85); color: white !important;
            font-size: 10px; font-weight: 900; padding: 4px 0;
            text-transform: uppercase; letter-spacing: 0.5px;
            display: block !important; visibility: visible !important;
            z-index: 50;
        }
        .card.is-icon .name-txt { background: rgba(255,255,255,0.9); color: black !important; }
        
        .card-btn { position: absolute; bottom: 6px; left: 5px; right: 5px; padding: 5px; font-size: 9px; cursor: pointer; border: none; border-radius: 5px; font-weight: bold; background: white; color: black; }

        /* Pack Opening Overlay */
        #pack-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.95); z-index: 2000; display: flex; flex-direction: column; align-items: center; justify-content: center; }
        .reveal-title { font-size: 30px; color: var(--fc-gold); margin-bottom: 20px; text-shadow: 0 0 15px var(--fc-gold); }

        /* Match UI */
        .match-box { padding: 30px 15px; }
        .timer { font-size: 50px; color: var(--fc-green); font-weight: 900; }
        .score-board { font-size: 30px; background: #1e293b; padding: 20px; border-radius: 15px; border: 2px solid var(--fc-green); margin: 15px 0; }
        .logs { height: 160px; overflow-y: auto; background: #000; padding: 10px; border-radius: 10px; text-align: left; font-size: 12px; border: 1px dashed var(--fc-green); }

        .btn-kick { background: var(--fc-green); color: black; border: none; padding: 14px 28px; border-radius: 30px; font-weight: 900; cursor: pointer; margin: 10px; font-size: 16px; }
        .btn-ucl { background: var(--ucl-blue); color: white; border: 2px solid var(--ucl-gold); padding: 14px 28px; border-radius: 30px; font-weight: 900; cursor: pointer; margin: 10px; font-size: 16px; }
        .nav-bar { display: grid; grid-template-columns: repeat(3, 1fr); padding: 15px; gap: 10px; }
        .nav-item { background: #1e293b; padding: 15px; border: 1px solid var(--fc-green); border-radius: 12px; font-weight: bold; cursor: pointer; font-size: 12px; }

        /* UCL Specific Styles */
        .ucl-container { background: radial-gradient(circle, #001952 0%, #000 100%); min-height: 100vh; padding-top: 20px; }
        .ucl-table { width: 95%; margin: 20px auto; border-collapse: collapse; background: rgba(255,255,255,0.05); font-size: 14px; }
        .ucl-table th { background: var(--ucl-blue); color: var(--ucl-gold); padding: 10px; }
        .ucl-table td { padding: 8px; border-bottom: 1px solid #333; cursor: pointer; }
        .top-8 { border-left: 5px solid var(--ucl-neon); }
        .top-24 { border-left: 5px solid #00d4ff; }
        .bracket { display: flex; justify-content: center; gap: 15px; padding: 20px; flex-wrap: wrap; }
        .match-card { background: #111; border: 1px solid var(--ucl-gold); margin: 5px; padding: 15px; border-radius: 8px; min-width: 180px; position: relative; }
        .event-log-mini { font-size: 10px; color: #ccc; margin-top: 5px; text-align: left; }
        
        #squad-modal { position: fixed; inset: 0; background: rgba(0,0,0,0.9); z-index: 3000; display: flex; align-items: center; justify-content: center; }
        .modal-content { background: #1a1a1a; padding: 25px; border-radius: 15px; border: 2px solid var(--ucl-gold); width: 300px; }
        .squad-list { text-align: left; margin-top: 15px; max-height: 300px; overflow-y: auto; }
        .player-item { padding: 5px; border-bottom: 1px solid #333; font-size: 14px; }
    </style>
</head>
<body>

<div id="welcome-modal" style="position:fixed; inset:0; background:rgba(0,0,0,0.9); z-index:3000; display:flex; align-items:center; justify-content:center;">
    <div style="background:#1e293b; padding:35px; border-radius:20px; border:3px solid var(--fc-green); max-width:320px;">
        <h2 id="l-wh">XOŞ GƏLDİNİZ!</h2>
        <p id="l-wd">240 DP, 10 Elmas, 50 SP qazandınız.</p>
        <button class="btn-kick" onclick="claimGift()">TƏSDİQLƏ</button>
    </div>
</div>

<div id="pack-overlay" class="hidden">
    <div class="reveal-title" id="reveal-msg">YENİ OYUNÇU!</div>
    <div id="reveal-area"></div>
    <button class="btn-kick" id="pack-close-btn" onclick="closePackAndReturn()">HEYƏTƏ QAT VƏ ANA MENYUYA DÖN</button>
</div>

<div id="squad-modal" class="hidden" onclick="closeSquad()">
    <div class="modal-content" onclick="event.stopPropagation()">
        <h2 id="modal-team-name" style="color:var(--ucl-gold)">Komanda</h2>
        <div class="squad-list" id="modal-squad-list"></div>
        <button class="btn-kick" onclick="closeSquad()">BAĞLA</button>
    </div>
</div>

<div class="header">
    <select id="lang-sel" onchange="changeLang()">
        <option value="az">AZ</option><option value="en">EN</option><option value="tr">TR</option>
    </select>
    <div class="currency-box">
        <div class="coin">💰 <span id="dp-v">0</span></div>
        <div class="coin" style="color:var(--fc-gold)">💎 <span id="dm-v">0</span></div>
        <div class="coin" style="color:var(--fc-blue)">✨ <span id="sp-v">0</span></div>
    </div>
</div>

<div id="v-main">
    <div style="padding: 15px;">
        <div style="background: rgba(30,41,59,0.9); padding: 25px; border-radius: 20px; border: 1px solid var(--fc-green);">
            <div style="display:flex; justify-content: space-around; align-items: center;">
                <div><label id="l-h">EV</label><br><select id="h-team" onchange="syncMySquad()"></select></div>
                <h3>VS</h3>
                <div><label id="l-a">QONAQ</label><br><select id="a-team"></select></div>
            </div>
            <button class="btn-kick" id="l-start" onclick="startMatch()">BAŞLA</button>
            <br>
            <button class="btn-ucl" onclick="showView('ucl-menu')">UCL 2026 TURNİR</button>
        </div>
    </div>
    <div class="nav-bar">
        <div class="nav-item" id="n-m" onclick="showView('market')">BAZAR</div>
        <div class="nav-item" id="n-s" onclick="showView('shop')">MAĞAZA</div>
        <div class="nav-item" id="n-sq" onclick="showView('squad')">HEYƏT</div>
    </div>
</div>

<div id="v-match" class="hidden match-box">
    <div class="timer" id="m-time">00:00</div>
    <div class="score-board">
        <span id="m-h-name"></span> <b id="m-score">0 - 0</b> <span id="m-a-name"></span>
    </div>
    <div class="logs" id="m-logs"></div>
    <button class="btn-kick" id="l-quick" style="background:var(--fc-gold)" onclick="quickSim()">HIZLI SİMULE (90:00)</button>
    <button class="btn-kick hidden" id="l-exit" onclick="showView('main')">BİTİR</button>
</div>

<div id="v-squad" class="hidden">
    <button class="btn-kick" onclick="showView('main')">GERİ</button>
    <h3 id="l-m11">ƏSAS 11</h3><div class="card-container" id="list-m11"></div>
    <h3 id="l-sub">YEDƏKLƏR</h3><div class="card-container" id="list-sub"></div>
</div>
<div id="v-market" class="hidden">
    <button class="btn-kick" onclick="showView('main')">GERİ</button>
    <h3 id="l-mkt">BAZAR</h3><div class="card-container" id="list-market"></div>
</div>
<div id="v-shop" class="hidden">
    <button class="btn-kick" onclick="showView('main')">GERİ</button>
    <h3 id="l-shp">MAĞAZA</h3><div class="card-container" id="list-shop"></div>
</div>

<div id="v-ucl-menu" class="hidden ucl-container">
    <button class="btn-kick" onclick="showView('main')">ANA MENYUYA QAYIT</button>
    <div style="padding: 50px;">
        <h1 style="color:var(--ucl-gold)">CHAMPIONS LEAGUE 2026</h1>
        <p>36 Komandalı yeni Çempionlar Liqası formatına xoş gəldiniz.</p>
        <button class="btn-ucl" onclick="startNewTournament()">TURNİRİ BAŞLAT</button>
    </div>
</div>

<div id="v-ucl-league" class="hidden ucl-container">
    <h2 style="color:var(--ucl-gold)">Liqa Mərhələsi</h2>
    <div id="ucl-status-bar">Mərhələ: <span id="current-stage" style="color:var(--ucl-neon)">Gözlənilir</span></div>
    <table class="ucl-table">
        <thead>
            <tr><th>№</th><th>Komanda</th><th>O</th><th>Q</th><th>H</th><th>M</th><th>X</th></tr>
        </thead>
        <tbody id="league-body"></tbody>
    </table>
    <button class="btn-kick" id="btn-next-round" onclick="simulateLeagueRound()">HƏFTƏNİ OYNA</button>
    <button class="btn-ucl hidden" id="btn-to-playoff" onclick="setupPlayoffs()">PLEY-OFFA KEÇ</button>
    <br><button class="btn-kick" onclick="showView('main')">GERİ</button>
</div>

<div id="v-ucl-bracket" class="hidden ucl-container">
    <h2 id="bracket-title" style="color:var(--ucl-gold)">Pley-off</h2>
    <div class="bracket" id="bracket-area"></div>
    <button class="btn-ucl" id="btn-next-bracket" onclick="simulateBracketRound()">NÖVBƏTİ OYUNLAR</button>
    <button class="btn-kick hidden" id="btn-restart" onclick="restartGame()">TURNİRİ YENİDƏN BAŞLAT</button>
    <br><button class="btn-kick" onclick="showView('main')">GERİ</button>
</div>

<script>
const TRANSLATE = {
    az: { wh: "XOŞ GƏLDİNİZ!", wd: "240 DP, 10 Elmas, 50 SP qazandınız.", st: "BAŞLA", mkt: "BAZAR", shp: "MAĞAZA", sq: "HEYƏT", h: "EV", a: "QONAQ", goal: "QOL!", fin: "BİTİR", quick: "HIZLI SİMULE" },
    en: { wh: "WELCOME!", wd: "240 DP, 10 Diamonds, 50 SP added.", st: "START", mkt: "MARKET", shp: "SHOP", sq: "SQUAD", h: "HOME", a: "AWAY", goal: "GOAL!", fin: "FINISH", quick: "QUICK SIM" },
    tr: { wh: "HOŞ GELDİNİZ!", wd: "240 DP, 10 Elmas, 50 SP kazandınız.", st: "BAŞLA", mkt: "PAZAR", shp: "MAĞAZA", sq: "KADRO", h: "EV", a: "DEPLASMAN", goal: "GOL!", fin: "BİTİR", quick: "HIZLI SİMÜLE" }
};

const TEAMS = {
    "Qarabağ FK": ["Juninho", "Zoubir", "Benzia", "Andrade", "Medina", "Romao", "Jankovic", "Mustafazade", "Cafarguliyev", "Silva", "Buntic", "Bayramov", "Xhixha"],
    "Real Madrid": ["Mbappe", "Vinicius", "Bellingham", "Rodrygo", "Valverde", "Modric", "Rudiger", "Militao", "Courtois", "Guler", "Endrick"],
    "Barcelona": ["Lewandowski", "Yamal", "Pedri", "Gavi", "Raphinha", "Olmo", "Kounde", "Araujo", "Ter Stegen", "Cubarsi", "Balde"],
    "Galatasaray": ["Osimhen", "Icardi", "Mertens", "Torreira", "Sara", "Sanchez", "Bardakci", "Muslera", "Baris Alper", "Jakobs"],
    "Fenerbahçe": ["En-Nesyri", "Tadic", "Saint-Maximin", "Fred", "Amrabat", "Szymanski", "Livakovic", "Soyuncu", "Djiku", "Dzeko"],
    "Neftçi PFK": ["Sheydayev", "Mahmudov", "Matias", "Gueye", "Najah", "Kolanic", "Pashayev", "Tamgas", "Grzelak"],
    "Al Nassr": ["Ronaldo", "Mane", "Talisca", "Brozovic", "Otavio", "Laporte", "Bento", "Simakan", "Telles"]
};

const rest = ["Arsenal","Liverpool","Bayern","PSG","Inter","Juventus","Milan","Beşiktaş","Sabah FK","Zirə FK","Atletico","Dortmund","Chelsea","Man Utd","Al Hilal","Roma","Napoli","Ajax","Benfica","Porto","Leipzig","Newcastle","Monaco"];
rest.forEach(t => { if(!TEAMS[t]) TEAMS[t] = Array.from({length:11}, (_,i) => t + " Player " + (i+1)); });

const TEAM_NAMES_UCL = [
    "Real Madrid", "Man City", "Bayern Munich", "Arsenal", "Barcelona", "PSG", "Liverpool", "Inter Milan",
    "Bayer Leverkusen", "Atletico Madrid", "Dortmund", "Juventus", "Atalanta", "Benfica", "AC Milan", "Sporting CP",
    "Feyenoord", "PSV Eindhoven", "Celtic", "Salzburg", "Young Boys", "Monaco", "Sparta Prague", "Aston Villa",
    "Bologna", "Girona", "Stuttgart", "Stade Brestois", "Slovan Bratislava", "Qarabağ FK", "Galatasaray", "Fenerbahçe",
    "Lille", "Leipzig", "Shakhtar Donetsk", "Dinamo Zagreb"
];

let state = { dp:0, dm:0, sp:0, lang:'az', squad:[], market:[], hS:0, aS:0, time:0, timer:null };
let tournament = { teams: [], stage: "league", round: 0, bracketMatches: [] };

// --- LOGIC FUNCTIONS ---

function updateUI() { document.getElementById('dp-v').innerText = state.dp; document.getElementById('dm-v').innerText = state.dm; document.getElementById('sp-v').innerText = state.sp; }

function showView(v) {
    document.querySelectorAll('body > div:not(.header):not(#welcome-modal):not(#pack-overlay):not(#squad-modal)').forEach(x=>x.classList.add('hidden'));
    document.getElementById('v-'+v).classList.remove('hidden');
}

function claimGift() { state.dp=240; state.dm=10; state.sp=50; updateUI(); document.getElementById('welcome-modal').classList.add('hidden'); }

function syncMySquad() {
    const t = document.getElementById('h-team').value;
    state.squad = TEAMS[t].map((n, i) => ({ n: n, r: 85+Math.floor(Math.random()*10), p: i<11?'main':'sub' }));
    renderSquad();
}

function renderSquad() {
    const m = document.getElementById('list-m11'), s = document.getElementById('list-sub');
    m.innerHTML = ""; s.innerHTML = "";
    state.squad.forEach((p, i) => {
        const h = `<div class="card ${p.type=='icon'?'is-icon':''}"><div class="ovr-txt">${p.r}</div><div class="name-txt">${p.n}</div><button class="card-btn" onclick="swap(${i})">${p.p=='main'?'YEDƏK':'ƏSAS'}</button></div>`;
        if(p.p=='main') m.innerHTML+=h; else s.innerHTML+=h;
    });
}

function swap(i) {
    if(state.squad[i].p == 'sub' && state.squad.filter(x=>x.p=='main').length >= 11) return alert("Max 11!");
    state.squad[i].p = state.squad[i].p=='main'?'sub':'main'; renderSquad();
}

// --- FC MATCH SIMULATION ---

function startMatch() {
    state.time=0; state.hS=0; state.aS=0;
    const h = document.getElementById('h-team').value, a = document.getElementById('a-team').value;
    document.getElementById('m-h-name').innerText = h; document.getElementById('m-a-name').innerText = a;
    document.getElementById('m-score').innerText = "0 - 0"; document.getElementById('m-logs').innerHTML = "";
    document.getElementById('l-exit').classList.add('hidden'); document.getElementById('l-quick').classList.remove('hidden');
    showView('match');
    
    state.timer = setInterval(() => {
        state.time++;
        document.getElementById('m-time').innerText = (state.time<10?'0'+state.time:state.time)+":00";
        
        let rand = Math.random();
        
        // Goal Event
        if(rand > 0.96) {
            let side = Math.random()>0.5;
            if(side) state.hS++; else state.aS++;
            document.getElementById('m-score').innerText = state.hS + " - " + state.aS;
            let teamName = side ? h : a;
            let teamPlayers = TEAMS[teamName] || ["Naməlum"];
            let scorer = teamPlayers[Math.floor(Math.random()*teamPlayers.length)];
            addLog(`[${state.time}'] ⚽ ${TRANSLATE[state.lang].goal} ${scorer} (${teamName})`, "white");
        } 
        // Card Event
        else if(rand < 0.05) {
            let side = Math.random()>0.5;
            let isRed = Math.random() > 0.8;
            let teamName = side ? h : a;
            let teamPlayers = TEAMS[teamName] || ["Naməlum"];
            let player = teamPlayers[Math.floor(Math.random()*teamPlayers.length)];
            let icon = isRed ? "🟥" : "🟨";
            let color = isRed ? "#ff4d4d" : "#ffeb3b";
            addLog(`[${state.time}'] ${icon} Kart: ${player} (${teamName})`, color);
        }
        
        if(state.time>=90) endMatch();
    }, 150);
}

function addLog(msg, color) {
    const logs = document.getElementById('m-logs');
    logs.innerHTML = `<div style="color:${color}; margin-bottom:4px;">${msg}</div>` + logs.innerHTML;
}

function quickSim() {
    clearInterval(state.timer);
    const h = document.getElementById('h-team').value, a = document.getElementById('a-team').value;
    while(state.time < 90) {
        state.time++;
        if(Math.random()>0.95) {
            let side = Math.random()>0.5;
            if(side) state.hS++; else state.aS++;
            let teamName = side ? h : a;
            let scorer = (TEAMS[teamName] || ["Player"])[Math.floor(Math.random()*10)];
            addLog(`[${state.time}'] ⚽ QOL: ${scorer}`, "white");
        }
    }
    document.getElementById('m-time').innerText = "90:00";
    document.getElementById('m-score').innerText = state.hS + " - " + state.aS;
    endMatch();
}

function endMatch() {
    clearInterval(state.timer);
    document.getElementById('l-exit').classList.remove('hidden'); document.getElementById('l-quick').classList.add('hidden');
    if(state.hS > state.aS) { state.dp+=30; state.dm+=2; state.sp+=5; }
    else if(state.hS == state.aS) { state.dp+=15; state.sp+=2; }
    updateUI(); refreshMarket(true);
}

// --- UCL TOURNAMENT LOGIC ---

function startNewTournament() {
    tournament.teams = TEAM_NAMES_UCL.map(name => ({
        name: name, w: 0, d: 0, l: 0, pts: 0, gs: 0, ga: 0, played: 0,
        squad: TEAMS[name] || Array.from({length:11}, (_, i) => name + " Player " + (i+1))
    }));
    tournament.round = 0;
    tournament.stage = "league";
    document.getElementById('current-stage').innerText = "Liqa Mərhələsi";
    showView('ucl-league');
    updateLeagueTable();
}

function simulateLeagueRound() {
    if (tournament.round >= 8) return;
    tournament.round++;
    let shuffled = [...tournament.teams].sort(() => Math.random() - 0.5);
    for (let i = 0; i < shuffled.length; i += 2) {
        let s1 = Math.floor(Math.random() * 4), s2 = Math.floor(Math.random() * 3);
        updateStats(shuffled[i], shuffled[i+1], s1, s2);
    }
    updateLeagueTable();
    if (tournament.round === 8) {
        document.getElementById('btn-next-round').classList.add('hidden');
        document.getElementById('btn-to-playoff').classList.remove('hidden');
    }
}

function updateStats(t1, t2, s1, s2) {
    t1.played++; t2.played++; t1.gs += s1; t1.ga += s2; t2.gs += s2; t2.ga += s1;
    if (s1 > s2) { t1.pts += 3; t1.w++; t2.l++; }
    else if (s2 > s1) { t2.pts += 3; t2.w++; t1.l++; }
    else { t1.pts += 1; t2.pts += 1; t1.d++; t2.d++; }
}

function updateLeagueTable() {
    tournament.teams.sort((a, b) => b.pts - a.pts || (b.gs - b.ga) - (a.gs - a.ga));
    const body = document.getElementById('league-body');
    body.innerHTML = tournament.teams.map((t, i) => `
        <tr class="${i < 8 ? 'top-8' : (i < 24 ? 'top-24' : '')}" onclick="showSquad('${t.name}')">
            <td>${i+1}</td>
            <td><b>${t.name}</b></td>
            <td>${t.played}</td><td>${t.w}</td><td>${t.d}</td><td>${t.l}</td><td><b>${t.pts}</b></td>
        </tr>
    `).join('');
}

function setupPlayoffs() {
    tournament.stage = "playoff";
    document.getElementById('current-stage').innerText = "Pley-off";
    showView('ucl-bracket');
    let pTeams = tournament.teams.slice(8, 24);
    tournament.bracketMatches = [];
    for (let i = 0; i < 8; i++) tournament.bracketMatches.push({ t1: pTeams[i], t2: pTeams[15-i], score: null, winner: null, events: [] });
    renderBracket("Pley-off");
}

function simulateBracketRound() {
    tournament.bracketMatches.forEach(m => {
        let s1 = Math.floor(Math.random() * 5), s2 = Math.floor(Math.random() * 4);
        if (s1 === s2) s1++; 
        m.score = `${s1} - ${s2}`;
        m.winner = s1 > s2 ? m.t1 : m.t2;
        m.events = [];
        
        // Generate scorers for Team 1
        for(let j=0; j<s1; j++) {
            let p = m.t1.squad[Math.floor(Math.random()*m.t1.squad.length)];
            m.events.push({ min: Math.floor(Math.random()*90), p: p, t: "goal", side: 1 });
        }
        // Generate scorers for Team 2
        for(let j=0; j<s2; j++) {
            let p = m.t2.squad[Math.floor(Math.random()*m.t2.squad.length)];
            m.events.push({ min: Math.floor(Math.random()*90), p: p, t: "goal", side: 2 });
        }
        m.events.sort((a,b) => a.min - b.min);
    });
    renderBracket(tournament.stage);
    document.getElementById('btn-next-bracket').onclick = nextBracketStage;
}

function renderBracket(title) {
    document.getElementById('bracket-title').innerText = title;
    document.getElementById('bracket-area').innerHTML = tournament.bracketMatches.map(m => `
        <div class="match-card" onclick="showSquad('${m.t1.name}')">
            <div style="font-size:13px;">${m.t1.name} <b>${m.score || 'vs'}</b> ${m.t2.name}</div>
            ${m.winner ? '<div style="color:var(--ucl-neon); font-size:11px; font-weight:bold;">Qalib: ' + m.winner.name + '</div>' : ''}
            <div class="event-log-mini">
                ${m.events ? m.events.map(e => `<div>${e.min}' ⚽ ${e.p}</div>`).join('') : ''}
            </div>
        </div>
    `).join('');
}

function nextBracketStage() {
    let winners = tournament.bracketMatches.map(m => m.winner);
    if (tournament.stage === "playoff") {
        tournament.stage = "1/8 Final";
        let top8 = tournament.teams.slice(0, 8);
        tournament.bracketMatches = winners.map((w, i) => ({ t1: w, t2: top8[i], score: null, winner: null, events: [] }));
    } else if (winners.length > 1) {
        tournament.stage = winners.length === 8 ? "1/4 Final" : (winners.length === 4 ? "Yarımfinal" : "FİNAL");
        tournament.bracketMatches = [];
        for (let i = 0; i < winners.length; i += 2) tournament.bracketMatches.push({ t1: winners[i], t2: winners[i+1], score: null, winner: null, events: [] });
    } else {
        document.getElementById('bracket-title').innerHTML = `<span style="color:var(--ucl-neon)">ÇEMPİON: ${winners[0].name}</span>`;
        document.getElementById('btn-next-bracket').classList.add('hidden');
        document.getElementById('btn-restart').classList.remove('hidden');
        return;
    }
    document.getElementById('current-stage').innerText = tournament.stage;
    document.getElementById('btn-next-bracket').onclick = simulateBracketRound;
    renderBracket(tournament.stage);
}

// --- MARKET & SHOP & MISC ---

function refreshMarket(isNew = false) {
    if(isNew) state.market = state.market.filter(p => p.locked);
    const pool = ["Messi","Ronaldo","Neymar","Mbappe","Salah","Haaland","Kane","Vinicius"];
    while(state.market.length < 4) {
        state.market.push({ n: pool[Math.floor(Math.random()*pool.length)], r: 90+Math.floor(Math.random()*8), locked: false, price: 50 });
    }
    const l = document.getElementById('list-market'); l.innerHTML = "";
    state.market.forEach((p, i) => {
        l.innerHTML += `<div class="card ${p.locked?'locked':''}"><div style="position:absolute; top:5px; right:5px; cursor:pointer;" onclick="lock(${i})">${p.locked?'🔒':'🔓'}</div><div class="ovr-txt">${p.r}</div><div class="name-txt">${p.n}</div><button class="card-btn" onclick="buy(${i})">${p.price} DP</button></div>`;
    });
}

function renderShop() {
    document.getElementById('list-shop').innerHTML = `
        <div class="card" onclick="pack('dp', 75)"><div class="ovr-txt">75+</div><div class="name-txt">GOLD</div><button class="card-btn">10 DP</button></div>
        <div class="card" onclick="pack('dm', 85)"><div class="ovr-txt">85+</div><div class="name-txt">ELITE</div><button class="card-btn">5 💎</button></div>
        <div class="card is-icon" onclick="pack('sp', 94)"><div class="ovr-txt">94+</div><div class="name-txt">ICON</div><button class="card-btn">20 ✨</button></div>
    `;
}

function pack(type, min) {
    let cost = type=='dp'?10:(type=='dm'?5:20);
    if(state[type] < cost) return alert("Yetmir!");
    state[type] -= cost; updateUI();
    let pName = "New Player";
    if(type=='sp') {
        const icons = ["PELE", "MARADONA", "LEV YASHIN", "ZIDANE", "RONALDINHO", "CRUYFF"];
        pName = icons[Math.floor(Math.random()*icons.length)];
    }
    const p = { n: pName, r: min+Math.floor(Math.random()*6), p: 'sub', type: type=='sp'?'icon':'' };
    state.squad.push(p);
    document.getElementById('reveal-area').innerHTML = `<div class="card ${p.type=='icon'?'is-icon':''}" style="transform:scale(1.8)"><div class="ovr-txt">${p.r}</div><div class="name-txt">${p.n}</div></div>`;
    document.getElementById('reveal-msg').innerText = p.n;
    document.getElementById('pack-overlay').classList.remove('hidden');
}

function closePackAndReturn() { document.getElementById('pack-overlay').classList.add('hidden'); showView('main'); renderSquad(); }
function closeSquad() { document.getElementById('squad-modal').classList.add('hidden'); }
function restartGame() {
    document.getElementById('btn-restart').classList.add('hidden');
    document.getElementById('btn-next-bracket').classList.remove('hidden');
    document.getElementById('btn-next-round').classList.remove('hidden');
    document.getElementById('btn-to-playoff').classList.add('hidden');
    startNewTournament();
}

function showSquad(teamName) {
    const team = tournament.teams.find(t => t.name === teamName) || { name: teamName, squad: TEAMS[teamName] || [] };
    document.getElementById('modal-team-name').innerText = team.name;
    const list = document.getElementById('modal-squad-list');
    list.innerHTML = team.squad.map(p => `<div class="player-item">⚽ ${p}</div>`).join('');
    document.getElementById('squad-modal').classList.remove('hidden');
}

function changeLang() {
    state.lang = document.getElementById('lang-sel').value;
    const l = TRANSLATE[state.lang];
    document.getElementById('l-wh').innerText = l.wh; document.getElementById('l-wd').innerText = l.wd;
    document.getElementById('l-start').innerText = l.st; document.getElementById('n-m').innerText = l.mkt;
    document.getElementById('n-s').innerText = l.shp; document.getElementById('n-sq').innerText = l.sq;
    document.getElementById('l-h').innerText = l.h; document.getElementById('l-a').innerText = l.a;
    document.getElementById('l-m11').innerText = l.sq + " 11"; document.getElementById('l-sub').innerText = l.sq + " YEDƏK";
    document.getElementById('l-mkt').innerText = l.mkt; document.getElementById('l-shp').innerText = l.shp;
    document.getElementById('l-quick').innerText = l.quick; document.getElementById('l-exit').innerText = l.fin;
    renderShop();
}

(function init() {
    const h = document.getElementById('h-team'), a = document.getElementById('a-team');
    Object.keys(TEAMS).sort().forEach(t => { h.innerHTML+=`<option value="${t}">${t}</option>`; a.innerHTML+=`<option value="${t}">${t}</option>`; });
    h.selectedIndex = 0; a.selectedIndex = 1;
    changeLang(); syncMySquad(); refreshMarket();
})();
</script>
</body>
</html>
/* --- Walkout Ekranı Üçün Ümumi Stil --- */
#pack-overlay {
    background: radial-gradient(circle, #001952 0%, #000 100%); /* UCL/FC tünd fonu */
    transition: all 0.5s ease-in-out;
}

/* --- Animasiya Addımları (Milli, Mövqe, Reytinq) --- */
.walkout-step {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    /* Animasiya: Ad | Müddət | Effekt | Sonda qalma */
    animation: walkoutBounce 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
    will-change: transform, opacity;
}

@keyframes walkoutBounce {
    0% { 
        transform: scale(0.5); 
        opacity: 0; 
        filter: blur(10px) brightness(2); 
    }
    100% { 
        transform: scale(1); 
        opacity: 1; 
        filter: blur(0) brightness(1); 
    }
}

/* --- Bayraq Dizaynı --- */
.flag-img {
    width: 250px;
    height: auto;
    border-radius: 12px;
    border: 4px solid #fff;
    box-shadow: 0 0 40px rgba(255, 255, 255, 0.3), 0 10px 20px rgba(0, 0, 0, 0.5);
    object-fit: cover;
}

/* --- Mövqe (POS) Mətni --- */
.pos-badge {
    font-size: 90px;
    color: var(--fc-green); /* Neon Yaşıl */
    text-shadow: 0 0 25px rgba(0, 255, 133, 0.8), 2px 2px 5px #000;
    font-weight: 900;
    letter-spacing: -2px;
}

/* --- Reytinq (OVR) Mətni --- */
.ovr-badge {
    font-size: 140px;
    color: var(--fc-gold); /* Qızılı */
    text-shadow: 0 0 40px rgba(245, 158, 11, 0.6), 4px 4px 10px #000;
    font-weight: 900;
    line-height: 1;
}

/* --- Kartın Son Görünüşü (Glow Effekti) --- */
.reveal-card-anim {
    animation: finalCardReveal 0.8s ease-out forwards;
    box-shadow: 0 0 60px rgba(255, 255, 255, 0.4);
}

@keyframes finalCardReveal {
    0% { transform: scale(0) rotate(-10deg); opacity: 0; }
    70% { transform: scale(1.9) rotate(5deg); }
    100% { transform: scale(1.8) rotate(0deg); opacity: 1; }
}

/* --- Fon İşığı (Arxa tərəfdəki hərəkətli işıq) --- */
.glow-effect::before {
    content: "";
    position: absolute;
    top: -50%; left: -50%;
    width: 200%; height: 200%;
    background: conic-gradient(transparent, rgba(255,255,255,0.3), transparent 30%);
    animation: rotateGlow 4s linear infinite;
    z-index: -1;
}

@keyframes rotateGlow {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}
async function pack(type, min) {
    let cost = type == 'dp' ? 10 : (type == 'dm' ? 5 : 20);
    if (state[type] < cost) {
        alert("Kifayət qədər vəsait yoxdur!");
        return;
    }
    
    state[type] -= cost;
    updateUI();

    const overlay = document.getElementById('pack-overlay');
    const area = document.getElementById('reveal-area');
    const msg = document.getElementById('reveal-msg');
    const closeBtn = document.getElementById('pack-close-btn');

    // --- OYUNÇU DATA BAZASI (Bayraq və ad əlaqəsi burada qurulur) ---
    const allPlayers = [
        {n: "Juninho", f: "https://flagcdn.com/w640/br.png", c: "BRAZIL", p: "ST"},
        {n: "Messi", f: "https://flagcdn.com/w640/ar.png", c: "ARGENTINA", p: "RW"},
        {n: "Ronaldo", f: "https://flagcdn.com/w640/pt.png", c: "PORTUGAL", p: "ST"},
        {n: "Mbappe", f: "https://flagcdn.com/w640/fr.png", c: "FRANCE", p: "LW"},
        {n: "Haaland", f: "https://flagcdn.com/w640/no.png", c: "NORWAY", p: "ST"},
        {n: "Salah", f: "https://flagcdn.com/w640/eg.png", c: "EGYPT", p: "RW"},
        {n: "Vinicius", f: "https://flagcdn.com/w640/br.png", c: "BRAZIL", p: "LW"},
        {n: "Zoubir", f: "https://flagcdn.com/w640/fr.png", c: "FRANCE", p: "LW"},
        {n: "Benzia", f: "https://flagcdn.com/w640/dz.png", c: "ALGERIA", p: "CAM"}
    ];

    const iconPlayers = [
        {n: "PELE", f: "https://flagcdn.com/w640/br.png", c: "BRAZIL", p: "ST"},
        {n: "MARADONA", f: "https://flagcdn.com/w640/ar.png", c: "ARGENTINA", p: "CAM"},
        {n: "YASHIN", f: "https://flagcdn.com/w640/ru.png", c: "RUSSIA", p: "GK"},
        {n: "ZIDANE", f: "https://flagcdn.com/w640/fr.png", c: "FRANCE", p: "CAM"},
        {n: "RONALDINHO", f: "https://flagcdn.com/w640/br.png", c: "BRAZIL", p: "LW"}
    ];

    // Seçim məntiqi
    let pool = type == 'sp' ? iconPlayers : allPlayers;
    let selectedPlayer = pool[Math.floor(Math.random() * pool.length)];
    let selOvr = min + Math.floor(Math.random() * 8);

    // Hazırlıq
    overlay.classList.remove('hidden');
    closeBtn.classList.add('hidden');
    area.innerHTML = "";
    const wait = (ms) => new Promise(res => setTimeout(res, ms));

    // --- MƏRHƏLƏ 1: BAYRAQ (İndi düzgün gələcək) ---
    msg.innerText = "MİLLİYYƏT";
    area.innerHTML = `
        <div class="walkout-step">
            <img src="${selectedPlayer.f}" class="flag-img">
            <h2 style="margin-top:20px; color:white;">${selectedPlayer.c}</h2>
        </div>`;
    await wait(1500);

    // --- MƏRHƏLƏ 2: MÖVQEY ---
    msg.innerText = "MÖVQEY";
    area.innerHTML = `
        <div class="walkout-step">
            <div class="pos-badge">${selectedPlayer.p}</div>
        </div>`;
    await wait(1200);

    // --- MƏRHƏLƏ 3: REYTİNQ ---
    msg.innerText = "REYTİNQ";
    area.innerHTML = `
        <div class="walkout-step">
            <div class="ovr-badge">${selOvr}</div>
        </div>`;
    await wait(1200);

    // --- MƏRHƏLƏ 4: KART ---
    const p = { n: selectedPlayer.n, r: selOvr, p: 'sub', type: type == 'sp' ? 'icon' : '' };
    state.squad.push(p);

    msg.innerText = "VƏ BUDUR!";
    area.innerHTML = `
        <div class="card ${p.type == 'icon' ? 'is-icon' : ''}" style="transform:scale(1.8); transition: all 0.5s;">
            <div class="ovr-txt">${p.r}</div>
            <div class="name-txt">${p.n}</div>
        </div>
    `;

    await wait(500);
    closeBtn.classList.remove('hidden');
    msg.innerText = p.n;
}

