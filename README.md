
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WEB GRAFIKA | SVG & ANIMATION</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');

:root {
    --bg: #080d19;
    --card: #111a2b;
    --card2: #17243a;
    --text: #f1f5ff;
    --muted: #9eabc3;
    --accent: #6d8cff;
    --cyan: #37e3d0;
    --border: rgba(255,255,255,.10);
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    line-height: 1.7;
    transition: .3s;
}

body.light {
    --bg: #f1f5fc;
    --card: #ffffff;
    --card2: #e8eef9;
    --text: #14213b;
    --muted: #64748b;
    --border: rgba(20,33,59,.12);
}

button { font-family: inherit; cursor: pointer; }

header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(8,13,25,.93);
    backdrop-filter: blur(18px);
    border-bottom: 1px solid var(--border);
}

body.light header { background: rgba(255,255,255,.93); }

.nav {
    max-width: 1200px;
    margin: auto;
    padding: 15px 22px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 15px;
}

.logo {
    font-size: 21px;
    font-weight: 900;
    color: var(--cyan);
}

.logo span { color: var(--text); }

.nav-links {
    display: flex;
    gap: 22px;
    list-style: none;
}

.nav-links a {
    text-decoration: none;
    color: var(--muted);
    font-size: 13px;
    font-weight: 600;
}

.nav-links a:hover { color: var(--cyan); }

.theme-btn {
    padding: 10px 15px;
    border: 1px solid var(--border);
    border-radius: 12px;
    background: var(--card);
    color: var(--text);
}

.hero {
    max-width: 1200px;
    margin: auto;
    padding: 100px 22px 85px;
    display: grid;
    grid-template-columns: 1.2fr .8fr;
    align-items: center;
    gap: 50px;
}

.tag {
    display: inline-block;
    background: rgba(55,227,208,.1);
    color: var(--cyan);
    border: 1px solid rgba(55,227,208,.25);
    padding: 7px 14px;
    border-radius: 30px;
    font-size: 12px;
    font-weight: 700;
}

.hero h1 {
    font-size: clamp(36px, 5vw, 66px);
    line-height: 1.12;
    margin: 23px 0;
    font-weight: 900;
    letter-spacing: -2px;
}

.gradient {
    background: linear-gradient(90deg,#6d8cff,#37e3d0);
    -webkit-background-clip: text;
    color: transparent;
}

.hero p {
    color: var(--muted);
    max-width: 590px;
    font-size: 16px;
}

.primary-btn {
    display: inline-block;
    margin-top: 28px;
    padding: 14px 25px;
    background: linear-gradient(100deg,#657fff,#37cfc8);
    color: #07101b;
    text-decoration: none;
    font-weight: 800;
    border-radius: 12px;
    border: none;
    transition: .3s;
}

.primary-btn:hover {
    transform: translateY(-4px);
    box-shadow: 0 10px 30px #657fff55;
}

.hero-art {
    min-height: 330px;
    display: grid;
    place-items: center;
    position: relative;
}

.orbit {
    width: 270px;
    height: 270px;
    border: 1px solid #657fff66;
    border-radius: 50%;
    display: grid;
    place-items: center;
    animation: rotate 15s linear infinite;
    position: relative;
}

.orbit::before {
    content: "";
    width: 190px;
    height: 190px;
    border: 1px dashed var(--cyan);
    border-radius: 50%;
    position: absolute;
}

.orbit-core {
    width: 115px;
    height: 115px;
    background: linear-gradient(135deg,#657fff,#37e3d0);
    border-radius: 30px;
    display: grid;
    place-items: center;
    font-size: 42px;
    color: #07101b;
    box-shadow: 0 0 60px #657fff66;
    animation: pulse 2s ease-in-out infinite alternate;
}

.float-icon {
    position: absolute;
    font-size: 30px;
    background: var(--card);
    padding: 12px;
    border-radius: 15px;
    border: 1px solid var(--border);
}

.float-icon.one { top: 15px; left: 20px; }
.float-icon.two { right: 0; top: 65px; }
.float-icon.three { bottom: 15px; left: 35px; }

@keyframes rotate {
    to { transform: rotate(360deg); }
}

@keyframes pulse {
    from { transform: scale(.92); }
    to { transform: scale(1.08); }
}

section {
    max-width: 1200px;
    margin: auto;
    padding: 65px 22px;
}

.section-title {
    font-size: 32px;
    margin-bottom: 12px;
    letter-spacing: -.8px;
}

.section-desc {
    color: var(--muted);
    margin-bottom: 35px;
    max-width: 750px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 20px;
}

.card {
    padding: 25px;
    border-radius: 19px;
    background: var(--card);
    border: 1px solid var(--border);
    transition: .3s;
}

.card:hover {
    transform: translateY(-6px);
    border-color: var(--accent);
}

.card-icon {
    width: 55px;
    height: 55px;
    display: grid;
    place-items: center;
    background: var(--card2);
    border-radius: 14px;
    margin-bottom: 17px;
}

.card h3 { margin-bottom: 10px; }
.card p { color: var(--muted); font-size: 14px; }

.comparison {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 22px;
}

.visual-box {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 25px;
    border-radius: 20px;
    text-align: center;
}

.visual-box h3 { margin-bottom: 20px; }

.visual-stage {
    height: 220px;
    background: var(--card2);
    border-radius: 15px;
    display: grid;
    place-items: center;
    overflow: hidden;
}

.svg-art {
    width: 135px;
    height: 135px;
    filter: drop-shadow(0 0 15px #657fff77);
    transition: .3s;
}

.svg-art:hover { transform: rotate(20deg) scale(1.2); }

.pixel-art {
    width: 135px;
    height: 135px;
    object-fit: cover;
    image-rendering: pixelated;
    transition: .3s;
}

.pixel-art:hover { transform: scale(1.15); }

.note {
    color: var(--muted);
    font-size: 13px;
    margin-top: 17px;
}

/* SVG ICONS */

.icon-grid {
    display: grid;
    grid-template-columns: repeat(4,1fr);
    gap: 17px;
}

.icon-card {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 23px 10px;
    text-align: center;
    border-radius: 16px;
    transition: .3s;
}

.icon-card:hover {
    background: var(--card2);
    transform: translateY(-5px);
}

.icon-card svg {
    width: 43px;
    height: 43px;
    stroke: var(--cyan);
    fill: none;
    stroke-width: 1.8;
    stroke-linecap: round;
    stroke-linejoin: round;
    margin-bottom: 8px;
}

.icon-card p {
    font-size: 13px;
    color: var(--muted);
}

/* ANIMATION */

.animation-area {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 22px;
    padding: 30px;
}

.animation-stage {
    height: 230px;
    background: var(--card2);
    border-radius: 15px;
    display: grid;
    place-items: center;
    overflow: hidden;
    margin: 20px 0;
}

.moving-object {
    width: 90px;
    height: 90px;
    border-radius: 22px;
    background: linear-gradient(135deg,#657fff,#37e3d0);
    display: grid;
    place-items: center;
    font-size: 36px;
    color: #07101b;
    will-change: transform;
}

.moving-object.play {
    animation: moveObject 2.5s ease-in-out infinite alternate;
}

@keyframes moveObject {
    0% { transform: translateX(-100px) rotate(0deg); }
    50% { transform: translateY(-45px) rotate(180deg); }
    100% { transform: translateX(100px) rotate(360deg); }
}

.controls {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
}

.control-btn {
    background: var(--card2);
    color: var(--text);
    border: 1px solid var(--border);
    padding: 12px 20px;
    border-radius: 10px;
    font-weight: 700;
}

.control-btn:hover {
    background: var(--accent);
    color: white;
}

.info-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin-top: 20px;
}

.info-box {
    padding: 20px;
    border-radius: 15px;
    background: var(--card2);
}

.info-box p { color: var(--muted); font-size: 14px; }

/* ESSAY */

.essay {
    background: var(--card);
    padding: 40px;
    border-radius: 22px;
    border: 1px solid var(--border);
}

.essay h3 {
    color: var(--cyan);
    margin: 28px 0 10px;
    font-size: 20px;
}

.essay h3:first-of-type { margin-top: 10px; }

.essay p {
    color: var(--muted);
    margin-bottom: 14px;
    text-align: justify;
    font-size: 14px;
}

.essay ul {
    color: var(--muted);
    padding-left: 25px;
    margin-bottom: 15px;
    font-size: 14px;
}

.essay li { margin: 7px 0; }

table {
    width: 100%;
    border-collapse: collapse;
    margin: 25px 0;
    font-size: 13px;
}

th,td {
    padding: 14px;
    border: 1px solid var(--border);
    text-align: left;
}

th {
    background: var(--card2);
    color: var(--cyan);
}

td { color: var(--muted); }

.conclusion {
    border-left: 4px solid var(--cyan);
    padding: 20px;
    background: var(--card2);
    border-radius: 0 13px 13px 0;
    margin-top: 25px;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 35px 20px;
    background: var(--card);
    color: var(--muted);
    border-top: 1px solid var(--border);
    font-size: 13px;
}

.top-btn {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: var(--accent);
    color: white;
    border: none;
    width: 45px;
    height: 45px;
    border-radius: 13px;
    font-size: 22px;
    z-index: 99;
}

@media(max-width:800px) {
    .hero { grid-template-columns: 1fr; padding-top: 65px; }
    .grid { grid-template-columns: 1fr 1fr; }
    .nav-links { display: none; }
    .comparison { grid-template-columns: 1fr; }
    .icon-grid { grid-template-columns: repeat(2,1fr); }
}

@media(max-width:520px) {
    .grid, .info-grid { grid-template-columns: 1fr; }
    .hero h1 { font-size: 39px; }
    .essay { padding: 20px; }
    .section-title { font-size: 26px; }
    table { font-size: 11px; }
    th,td { padding: 8px; }
}
</style>
</head>

<body>

<header>
<nav class="nav">
    <div class="logo">WEB<span>GRAPHIC.</span></div>

    <ul class="nav-links">
        <li><a href="#home">Bosh sahifa</a></li>
        <li><a href="#formats">Grafika</a></li>
        <li><a href="#icons">Ikonalar</a></li>
        <li><a href="#animation">Animatsiya</a></li>
        <li><a href="#essay">Analitik esse</a></li>
    </ul>

    <button class="theme-btn" id="themeBtn">☀️ / 🌙</button>
</nav>
</header>

<!-- HERO -->

<div class="hero" id="home">
    <div>
        <span class="tag">WEB DESIGN • SVG • CSS • JAVASCRIPT</span>

        <h1>
            WEB GRAFIKA VA
            <span class="gradient">ANIMATSIYALAR</span>
        </h1>

        <p>
            Zamonaviy web texnologiyalari yordamida vektor grafikalar,
            SVG ikonalar, raster tasvirlar va GPU tezlashtirilgan
            animatsiyalar dunyosini o‘rganing.
        </p>

        <a href="#formats" class="primary-btn">Loyihani ko‘rish →</a>
    </div>

    <div class="hero-art">
        <div class="orbit">
            <div class="orbit-core">SVG</div>
        </div>
        <div class="float-icon one">✦</div>
        <div class="float-icon two">◈</div>
        <div class="float-icon three">⚡</div>
    </div>
</div>

<!-- FORMATLAR -->

<section id="formats">
    <h2 class="section-title">01. Grafik formatlar</h2>
    <p class="section-desc">
        Web grafikada eng ko‘p ishlatiladigan ikki asosiy tasvir
        turi: SVG vektor grafikasi va Raster grafikasi.
    </p>

    <div class="comparison">
        <div class="visual-box">
            <h3>SVG — Vektor grafika</h3>

            <div class="visual-stage">
                <svg class="svg-art" viewBox="0 0 150 150"
                     xmlns="http://www.w3.org/2000/svg">
                    <defs>
                        <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#657fff"/>
                            <stop offset="100%" stop-color="#37e3d0"/>
                        </linearGradient>
                    </defs>
                    <path d="M75 5 L140 75 L75 145 L10 75 Z"
                          fill="url(#g)" stroke="#ffffff" stroke-width="3"/>
                    <circle cx="75" cy="75" r="30" fill="#111a2b"/>
                    <circle cx="75" cy="75" r="15" fill="#37e3d0"/>
                </svg>
            </div>

            <p class="note">
                SVG tasvirlar matematik formulalar va geometrik
                shakllar yordamida yaratiladi.
            </p>
        </div>

        <div class="visual-box">
            <h3>Raster — Piksel grafika</h3>

            <div class="visual-stage">
                <img class="pixel-art"
                     alt="Raster uslubidagi rangli tasvir"
                     src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=400&q=80">
            </div>

            <p class="note">
                Raster tasvirlar piksellardan tashkil topadi.
                Kattalashtirilganda sifat pasayishi mumkin.
            </p>
        </div>
    </div>

    <div class="grid" style="margin-top:22px">
        <div class="card">
            <div class="card-icon">◇</div>
            <h3>SVG xususiyatlari</h3>
            <p>Masshtablanganda sifat yo‘qolmaydi, XML asosida yaratiladi,
               CSS va JavaScript bilan boshqariladi.</p>
        </div>

        <div class="card">
            <div class="card-icon">▦</div>
            <h3>Raster xususiyatlari</h3>
            <p>Fotosuratlar, murakkab teksturalar va realistik
               tasvirlarni saqlashda juda qulay.</p>
        </div>

        <div class="card">
            <div class="card-icon">⚡</div>
            <h3>Optimallashtirish</h3>
            <p>Web sahifalarda tasvir hajmini kamaytirish
               va yuklanish tezligini oshirish muhim.</p>
        </div>
    </div>
</section>

<!-- SVG ICONS -->

<section id="icons">
    <h2 class="section-title">02. SVG ikonalar galereyasi</h2>
    <p class="section-desc">
        SVG yordamida yaratilgan ikonalar turli ekranlarda
        sifatini saqlaydi va CSS orqali bezatiladi.
    </p>

    <div class="icon-grid">

        <div class="icon-card">
            <svg viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="9"/>
                <path d="M12 7v5l4 2"/>
            </svg>
            <p>Vaqt</p>
        </div>

        <div class="icon-card">
            <svg viewBox="0 0 24 24">
                <path d="M12 2L3 13h8l-1 9 11-13h-8z"/>
            </svg>
            <p>Tezlik</p>
        </div>

        <div class="icon-card">
            <svg viewBox="0 0 24 24">
                <path d="M12 3l9 5-9 5-9-5z"/>
                <path d="M3 12l9 5 9-5"/>
                <path d="M3 16l9 5 9-5"/>
            </svg>
            <p>Qatlamlar</p>
        </div>

        <div class="icon-card">
            <svg viewBox="0 0 24 24">
                <path d="M12 3v18M3 12h18"/>
                <circle cx="12" cy="12" r="8"/>
            </svg>
            <p>Grafika</p>
        </div>

        <div class="icon-card">
            <svg viewBox="0 0 24 24">
                <rect x="3" y="3" width="18" height="18" rx="4"/>
                <circle cx="8" cy="8" r="1"/>
                <path d="M21 15l-5-5L5 21"/>
            </svg>
            <p>Rasm</p>
        </div>

        <div class="icon-card">
            <svg viewBox="0 0 24 24">
                <path d="M4 18V6l8-3 8 3v12l-8 3z"/>
                <path d="M8 12h8M12 8v8"/>
            </svg>
            <p>Vektor</p>
        </div>

        <div class="icon-card">
            <svg viewBox="0 0 24 24">
                <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
            <p>Harakat</p>
        </div>

        <div class="icon-card">
            <svg viewBox="0 0 24 24">
                <path d="M12 2v20M2 12h20"/>
                <path d="M5 5l14 14M19 5L5 19"/>
            </svg>
            <p>Interaktivlik</p>
        </div>

    </div>
</section>

<!-- ANIMATION -->

<section id="animation">
    <h2 class="section-title">03. CSS / JavaScript animatsiyalar</h2>

    <p class="section-desc">
        Quyidagi obyekt CSS Keyframes va JavaScript orqali
        harakatlantiriladi. Tugmalar yordamida animatsiyani boshqarish mumkin.
    </p>

    <div class="animation-area">
        <h3>GPU-accelerated Animation Demo</h3>

        <div class="animation-stage">
            <div class="moving-object" id="movingObject">⚡</div>
        </div>

        <div class="controls">
            <button class="control-btn" id="playBtn">▶ Boshlash</button>
            <button class="control-btn" id="pauseBtn">Ⅱ To‘xtatish</button>
            <button class="control-btn" id="resetBtn">↺ Qayta boshlash</button>
        </div>

        <div class="info-grid">
            <div class="info-box">
                <h3>CSS Animation</h3>
                <p>@keyframes orqali obyektning joylashuvi,
                   aylanishi va o‘lchami o‘zgartiriladi.</p>
            </div>

            <div class="info-box">
                <h3>GPU acceleration</h3>
                <p>Transform va opacity kabi xususiyatlar
                   brauzerga animatsiyani samarali bajarishga yordam beradi.</p>
            </div>
        </div>
    </div>
</section>

<!-- ESSAY -->

<section id="essay">
    <h2 class="section-title">04. ANALITIK ESSE</h2>
    <p class="section-desc">
        SVG vs Raster grafika formatlari va GPU-accelerated
        animatsiya mexanizmlari bo‘yicha nazariy tahlil.
    </p>

    <article class="essay">

        <h2>SVG va Raster grafika formatlari hamda
        GPU-accelerated animatsiya mexanizmlari</h2>

        <p><b>Kirish.</b> Zamonaviy axborot texnologiyalarining
        rivojlanishi web grafikaga bo‘lgan talabni sezilarli
        darajada oshirdi. Bugungi kunda internet sahifalari
        nafaqat matn va oddiy rasmlardan, balki murakkab
        grafik obyektlar, animatsiyalar, interaktiv ikonalar
        va vizual effektlardan ham tashkil topmoqda.
        Web dizaynning asosiy vazifalaridan biri axborotni
        foydalanuvchiga tushunarli, jozibador va qulay
        ko‘rinishda taqdim etishdir.</p>

        <p>Web grafikada SVG va Raster formatlari muhim
        o‘rin egallaydi. Ularning tuzilishi, ishlash prinsipi
        va qo‘llanilish sohalari bir-biridan farq qiladi.
        Shuningdek, zamonaviy brauzerlarda GPU
        tezlashtirilgan animatsiyalar yordamida sahifalarning
        ishlash samaradorligini oshirish mumkin.</p>

        <h3>1. SVG vektor grafika formati</h3>

        <p>SVG (Scalable Vector Graphics) — ikki o‘lchamli
        vektor grafikalarni ifodalash uchun mo‘ljallangan
        XML asosidagi grafik formatdir. SVG tasvirlar
        piksellardan emas, balki geometrik shakllar,
        chiziqlar, egri chiziqlar, koordinatalar va matematik
        ifodalardan tashkil topadi.</p>

        <p>SVG formatida circle, rect, line, path, polygon
        va boshqa elementlar orqali turli shakllarni hosil
        qilish mumkin. Masalan, aylana yaratish uchun
        circle elementi, murakkab egri chiziqlar uchun
        esa path elementidan foydalaniladi.</p>

        <p>SVG formatining eng muhim afzalligi uning
        masshtablanuvchanligidir. Tasvirni kattalashtirish
        yoki kichraytirish jarayonida uning aniqligi
        saqlanib qoladi. Shu sababli SVG logotiplar,
        ikonalar, diagrammalar, xaritalar va interfeys
        elementlarini yaratishda keng qo‘llaniladi.</p>

        <p>SVG grafikalarni CSS yordamida ranglash,
        animatsiyalash va JavaScript orqali boshqarish
        mumkin. Bu xususiyatlar undan interaktiv web
        interfeyslar yaratishda foydalanish imkonini beradi.</p>

        <h3>2. Raster grafika formati</h3>

        <p>Raster grafika — tasvirni rangli piksellar
        to‘plami sifatida saqlaydigan grafik formatdir.
        Har bir piksel ma'lum rang qiymatiga ega bo‘ladi.
        Raster tasvirning sifati uning o‘lchami va
        piksel zichligiga bog‘liq.</p>

        <p>PNG, JPEG, GIF va WebP raster formatlariga
        misol bo‘la oladi. JPEG fotosuratlarni saqlashda,
        PNG shaffof fonli grafikalarni tasvirlashda,
        GIF oddiy animatsiyalarda, WebP esa sifat va
        fayl hajmi o‘rtasidagi muvozanatni ta'minlashda
        ishlatiladi.</p>

        <p>Raster grafikaning asosiy afzalligi murakkab
        rang o‘tishlari, tabiiy teksturalar va realistik
        fotosuratlarni aniq tasvirlay olishidir. Biroq
        tasvir asl o‘lchamidan ancha kattalashtirilganda
        piksellar ko‘rinib qolishi va sifat pasayishi mumkin.</p>

        <h3>3. SVG va Raster formatlarining qiyosiy tahlili</h3>

        <p>SVG va Raster formatlari o‘zining texnik
        imkoniyatlari bilan farqlanadi. SVG geometrik
        ma'lumotlarni saqlasa, Raster formatlari
        piksel qiymatlarini saqlaydi. Shu sababli
        ularni qo‘llash sohasi loyihaning maqsadiga
        qarab tanlanishi kerak.</p>

        <table>
            <tr>
                <th>Mezon</th>
                <th>SVG</th>
                <th>Raster</th>
            </tr>
            <tr>
                <td>Tuzilishi</td>
                <td>Vektor obyektlar</td>
                <td>Piksellar</td>
            </tr>
            <tr>
                <td>Masshtablash</td>
                <td>Sifat saqlanadi</td>
                <td>Sifat pasayishi mumkin</td>
            </tr>
            <tr>
                <td>Animatsiya</td>
                <td>CSS va JS bilan</td>
                <td>CSS va JS bilan</td>
            </tr>
            <tr>
                <td>Qo‘llanilishi</td>
                <td>Logo, ikonalar, diagrammalar</td>
                <td>Foto, tekstura, tasvirlar</td>
            </tr>
            <tr>
                <td>Tahrirlash</td>
                <td>Elementlar bo‘yicha</td>
                <td>Piksel darajasida</td>
            </tr>
            <tr>
                <td>Asosiy cheklov</td>
                <td>Murakkab fototasvirlar uchun noqulay</td>
                <td>Kattalashtirishda sifat yo‘qolishi mumkin</td>
            </tr>
        </table>

        <p>Taqqoslashdan ko‘rinadiki, SVG va Raster
        formatlari bir-birini to‘liq almashtirmaydi.
        Aksincha, ularning birgalikda ishlatilishi
        web loyihalarning vizual sifatini oshiradi.
        Masalan, web sayt logotipi SVG formatida,
        fotosuratlar esa WebP yoki JPEG formatida
        joylashtirilishi maqsadga muvofiq.</p>

        <h3>4. GPU-accelerated animatsiya mexanizmlari</h3>

        <p>GPU (Graphics Processing Unit) — grafik
        ma'lumotlarni qayta ishlashga mo‘ljallangan
        maxsus protsessor hisoblanadi. GPU grafik
        obyektlarni tasvirlash, murakkab vizual
        effektlarni bajarish va animatsiyalarni
        hisoblash jarayonlarida muhim rol o‘ynaydi.</p>

        <p>GPU-accelerated animation tushunchasi
        animatsiya jarayonining ayrim qismlarini
        grafik protsessor yordamida bajarish
        imkoniyatini anglatadi. Bu yondashuv
        animatsiyalarning ravonligini oshirishga
        yordam berishi mumkin.</p>

        <p>Web brauzerlarda CSS transform va opacity
        kabi xususiyatlar ko‘pincha samarali
        kompozitsiyalash jarayonidan foydalanadi.
        Masalan, transform: translate(), scale()
        va rotate() yordamida obyektning joylashuvi,
        o‘lchami va aylanishi boshqariladi.</p>

        <p>GPU tezlashtirish har doim ham avtomatik
        ravishda barcha animatsiyalarni GPUda
        bajaradi degani emas. Brauzerning renderlash
        mexanizmi, qurilma imkoniyatlari, animatsiya
        xususiyatlari va sahifadagi qatlamlar soni
        natijaga ta'sir qiladi.</p>

        <h3>5. CSS va JavaScript animatsiyalarining roli</h3>

        <p>CSS animatsiyalari web sahifalarga
        harakat va vizual joziba berish uchun
        ishlatiladi. @keyframes qoidasi yordamida
        animatsiyaning boshlang‘ich, oraliq va
        yakuniy holatlari belgilanadi.</p>

        <p>Transition xususiyati elementlarning
        bir holatdan ikkinchi holatga silliq
        o‘tishini ta'minlaydi. Animation xususiyati
        esa takrorlanuvchi yoki murakkabroq
        harakatlarni yaratishga imkon beradi.</p>

        <p>JavaScript animatsiyalarni dinamik
        boshqarishda muhim ahamiyatga ega.
        Masalan, foydalanuvchi tugmani bosganda
        animatsiyani boshlash, to‘xtatish yoki
        qayta ishga tushirish mumkin. requestAnimationFrame()
        funksiyasi esa brauzerning chizish sikliga
        mos ravishda animatsiyalarni yangilash
        uchun ishlatiladi.</p>

        <h3>6. Animatsiya samaradorligini oshirish</h3>

        <p>Web sahifalarda animatsiyalarning tezligi
        va ravonligi foydalanuvchi tajribasiga
        bevosita ta'sir ko‘rsatadi. Samarali
        animatsiya yaratishda quyidagi jihatlarga
        e'tibor berish kerak:</p>

        <ul>
            <li>Imkon qadar transform va opacity
            xususiyatlaridan foydalanish.</li>
            <li>Keraksiz DOM o‘zgarishlarini kamaytirish.</li>
            <li>Katta hajmdagi raster rasmlarni optimallashtirish.</li>
            <li>SVG kodini soddalashtirish va ortiqcha
            elementlarni kamaytirish.</li>
            <li>Animatsiya jarayonida qurilma
            unumdorligini hisobga olish.</li>
            <li>will-change xususiyatidan faqat
            zarur holatlarda foydalanish.</li>
        </ul>

        <h3>7. Amaliy qo‘llanilish sohalari</h3>

        <p>SVG, Raster va GPU-accelerated animatsiyalar
        zamonaviy web texnologiyalarning ko‘plab
        yo‘nalishlarida qo‘llaniladi. Elektron
        tijorat saytlarida mahsulot tasvirlari,
        interaktiv tugmalar va vizual effektlar
        foydalanuvchi e'tiborini jalb qilishga
        xizmat qiladi.</p>

        <p>Ta'lim platformalarida animatsion
        diagrammalar va infografikalar murakkab
        ma'lumotlarni tushuntirishni osonlashtiradi.
        Grafik dizayn va arxitektura yo‘nalishlarida
        esa vektor tasvirlar, chizmalar va
        interaktiv modellar muhim ahamiyatga ega.</p>

        <p>Shuningdek, SVG grafikalar zargarlik
        buyumlari dizaynida geometrik naqshlar,
        konturlar va ornamentlarni raqamli
        ifodalash uchun ham foydali bo‘lishi mumkin.</p>

        <h3>8. Xulosa</h3>

        <div class="conclusion">
            <p>O‘tkazilgan tahlil natijasida SVG va
            Raster grafik formatlari zamonaviy web
            dizaynning muhim tarkibiy qismlari
            ekanligi aniqlandi. SVG formatining
            masshtablanuvchanligi va interaktivligi
            uni ikonalar, logotiplar va diagrammalar
            uchun samarali vositaga aylantiradi.
            Raster grafika esa fotosuratlar va
            murakkab teksturalarni ifodalashda
            ustunlikka ega.</p>

            <p>GPU-accelerated animatsiya
            mexanizmlari, CSS va JavaScript
            imkoniyatlaridan to‘g‘ri foydalanish
            web sahifalarning vizual sifatini va
            foydalanuvchi tajribasini yaxshilaydi.
            Demak, ushbu texnologiyalarni birgalikda
            qo‘llash zamonaviy, tezkor va interaktiv
            web ilovalar yaratishning muhim shartidir.</p>
        </div>

        <h3>Foydalanilgan adabiyotlar va manbalar</h3>

        <ul>
            <li>MDN Web Docs — SVG: https://developer.mozilla.org/en-US/docs/Web/SVG</li>
            <li>MDN Web Docs — CSS Animations: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations</li>
            <li>W3C — Scalable Vector Graphics (SVG): https://www.w3.org/TR/SVG2/</li>
            <li>web.dev — Rendering performance: https://web.dev/articles/rendering-performance</li>
            <li>MDN Web Docs — CSS transform: https://developer.mozilla.org/en-US/docs/Web/CSS/transform</li>
        </ul>

    </article>
</section>

<footer>
    <h3>WEB GRAPHIC & ANIMATION</h3>
    <p>SVG • RASTER • CSS • JAVASCRIPT • GPU</p>
    <p>© 2026 | Web grafika va animatsiyalar bo‘yicha amaliy loyiha</p>
</footer>

<button class="top-btn" id="topBtn" title="Yuqoriga">↑</button>

<script>

// DARK / LIGHT MODE

const themeBtn = document.getElementById("themeBtn");

themeBtn.addEventListener("click", () => {
    document.body.classList.toggle("light");
});

// ANIMATION CONTROLS

const object = document.getElementById("movingObject");

document.getElementById("playBtn").addEventListener("click", () => {
    object.classList.remove("play");
    void object.offsetWidth;
    object.classList.add("play");
    object.style.animationPlayState = "running";
});

document.getElementById("pauseBtn").addEventListener("click", () => {
    object.style.animationPlayState = "paused";
});

document.getElementById("resetBtn").addEventListener("click", () => {
    object.classList.remove("play");
    object.style.animation = "none";
    object.style.transform = "translateX(0)";
    object.style.animationPlayState = "running";
});

// BACK TO TOP

document.getElementById("topBtn").addEventListener("click", () => {
    window.scrollTo({
        top: 0,
        behavior: "smooth"
    });
});

// SCROLL ANIMATION

const cards = document.querySelectorAll(".card, .icon-card");

const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.style.opacity = "1";
            entry.target.style.transform = "translateY(0)";
            observer.unobserve(entry.target);
        }
    });
}, {threshold: 0.15});

cards.forEach(card => {
    card.style.opacity = "0";
    card.style.transform = "translateY(25px)";
    card.style.transition = "opacity .6s, transform .6s";
    observer.observe(card);
});

</script>

</body>
</html>
