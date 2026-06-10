# Sareh-Art
Website for a gallary 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Sareh Art Gallery | Contemporary Art</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Three.js CDN -->
    <script type="importmap">
        {
            "imports": {
                "three": "https://unpkg.com/three@0.128.0/build/three.module.js"
            }
        }
    </script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #090F15;
            color: #D3D1CE;
            line-height: 1.5;
            transition: background-color 0.3s, color 0.3s;
            overflow-x: hidden;
        }

        /* Light mode (optional) */
        body.light-mode {
            background-color: #f5f5f0;
            color: #1a1a1a;
        }
        body.light-mode .card, body.light-mode .sidebar, body.light-mode .admin-panel {
            background-color: #ffffff;
            color: #1a1a1a;
        }
        body.light-mode .footer {
            background-color: #e8e8e0;
        }

        /* Main container */
        .app {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            position: relative;
            z-index: 1;
        }

        /* Canvas for Three.js background */
        #bg-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none;
        }

        /* Header */
        .header {
            position: fixed;
            top: 0;
            right: 0;
            left: 0;
            padding: 1.5rem 2rem;
            display: flex;
            justify-content: flex-end;
            gap: 1rem;
            z-index: 20;
            background: transparent;
        }
        .menu-btn, .lang-btn, .theme-toggle {
            background: rgba(38, 46, 54, 0.8);
            backdrop-filter: blur(8px);
            border: none;
            color: #D3D1CE;
            font-size: 1.2rem;
            cursor: pointer;
            padding: 0.5rem 1rem;
            border-radius: 30px;
            transition: 0.2s;
            font-family: 'Inter', sans-serif;
        }
        .menu-btn:hover, .lang-btn:hover, .theme-toggle:hover {
            background: #6C6D74;
            color: #090F15;
        }

        /* Sidebar Drawer */
        .sidebar {
            position: fixed;
            top: 0;
            right: -320px;
            width: 280px;
            height: 100%;
            background: #262E36;
            backdrop-filter: blur(12px);
            z-index: 30;
            transition: right 0.3s ease;
            padding: 2rem 1.5rem;
            box-shadow: -5px 0 20px rgba(0,0,0,0.3);
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }
        .sidebar.open {
            right: 0;
        }
        .sidebar a {
            color: #D3D1CE;
            text-decoration: none;
            font-size: 1.1rem;
            font-weight: 500;
            padding: 0.5rem 0;
            border-bottom: 1px solid rgba(211, 209, 206, 0.2);
            transition: 0.2s;
        }
        .sidebar a:hover {
            color: #B3B7BA;
            padding-left: 0.5rem;
        }
        .close-sidebar {
            background: none;
            border: none;
            color: #D3D1CE;
            font-size: 1.8rem;
            cursor: pointer;
            align-self: flex-end;
        }

        /* Main content */
        .main-content {
            flex: 1;
            padding: 6rem 2rem 4rem;
            max-width: 1300px;
            margin: 0 auto;
            width: 100%;
            position: relative;
            z-index: 10;
        }
        .hero {
            text-align: center;
            margin: 4rem 0 3rem;
        }
        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 3.8rem;
            font-weight: 600;
            letter-spacing: -0.02em;
            color: #FFFFFF;
        }
        .hero p {
            font-size: 1.2rem;
            margin-top: 1rem;
            color: #B3B7BA;
        }
        .page {
            display: none;
            animation: fadeIn 0.4s ease;
        }
        .page.active-page {
            display: block;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px);}
            to { opacity: 1; transform: translateY(0);}
        }

        /* Cards */
        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 2rem;
            margin: 2rem 0;
        }
        .card {
            background: rgba(179, 183, 186, 0.1);
            backdrop-filter: blur(4px);
            border-radius: 16px;
            padding: 1.2rem;
            transition: 0.2s;
            border: 1px solid rgba(211, 209, 206, 0.2);
        }
        .card:hover {
            transform: translateY(-5px);
            background: rgba(38, 46, 54, 0.6);
        }
        .product-card, .artist-card {
            background: #262E36;
        }
        button {
            background: #6C6D74;
            border: none;
            padding: 0.6rem 1.2rem;
            border-radius: 40px;
            font-family: 'Inter', sans-serif;
            font-weight: 500;
            cursor: pointer;
            transition: 0.2s;
            color: #FFFFFF;
        }
        button:hover {
            background: #B3B7BA;
            color: #090F15;
        }
        input, textarea, select {
            background: #262E36;
            border: 1px solid #B3B7BA;
            padding: 0.7rem;
            border-radius: 12px;
            color: #D3D1CE;
            width: 100%;
            margin-bottom: 1rem;
        }
        .footer {
            background: #090F15;
            border-top: 1px solid #262E36;
            padding: 2rem;
            text-align: center;
            font-size: 0.85rem;
            color: #6C6D74;
            z-index: 10;
            position: relative;
        }
        /* Cat canvas (2D) */
        #catCanvas {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 100px;
            height: 100px;
            cursor: pointer;
            z-index: 25;
            pointer-events: auto;
        }
        @media (max-width: 700px) {
            .hero h1 { font-size: 2.2rem; }
            .main-content { padding: 5rem 1rem 2rem; }
            #catCanvas { width: 70px; height: 70px; }
        }
        .back-to-top {
            position: fixed;
            bottom: 20px;
            left: 20px;
            background: #6C6D74;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            z-index: 25;
            opacity: 0;
            transition: 0.2s;
        }
        .admin-hidden {
            display: inline-block;
            margin-top: 1rem;
            font-size: 0.7rem;
            color: #6C6D74;
            cursor: pointer;
        }
    </style>
</head>
<body>

<div id="bg-canvas"></div>

<div class="app">
    <div class="header">
        <button class="theme-toggle" id="themeToggle">🌓</button>
        <button class="lang-btn" id="langToggle">EN / RU</button>
        <button class="menu-btn" id="menuBtn">☰</button>
    </div>

    <div class="sidebar" id="sidebar">
        <button class="close-sidebar" id="closeSidebar">✕</button>
        <a href="#" data-page="about">About</a>
        <a href="#" data-page="artists">Our Artists</a>
        <a href="#" data-page="jurors">Our Jurors</a>
        <a href="#" data-page="projects">Projects</a>
        <a href="#" data-page="auctions">Auctions</a>
        <a href="#" data-page="director">Gallery Director</a>
        <a href="#" data-page="register">Register</a>
        <a href="#" data-page="store">Handicrafts Store</a>
        <a href="#" data-page="requests">Requests</a>
        <div class="admin-hidden" id="adminLink">🔐 Admin</div>
    </div>

    <div class="main-content">
        <!-- HERO always visible -->
        <div class="hero" id="heroArea">
            <h1 id="galleryTitle">Sareh Art Gallery</h1>
            <p id="tagline">Where art meets soul</p>
        </div>

        <!-- PAGES -->
        <div id="about" class="page"><h2>About</h2><p>Sareh Art Gallery is an international space bridging contemporary art with traditional Iranian craftsmanship. Located in Moscow, we represent visionary artists.</p></div>
        <div id="artists" class="page"><h2>Our Artists</h2><div class="card-grid"><div class="card artist-card"><h3>Anna Petrova</h3><p>Mixed media, abstract expressionist.</p></div><div class="card artist-card"><h3>Dmitry Volkov</h3><p>Sculpture and installation.</p></div></div></div>
        <div id="jurors" class="page"><h2>Our Jurors</h2><div class="card-grid"><div class="card"><h3>Elena Sorokina</h3><p>Curator, GES-2</p></div><div class="card"><h3>Ivan Morozov</h3><p>Art critic, Pushkin Museum</p></div></div></div>
        <div id="projects" class="page"><h2>Projects</h2><p>Past: "Silk Road Echoes" (2025), "Modern Miniatures" (2024).</p></div>
        <div id="auctions" class="page"><h2>Live Auction</h2><div id="auctionItems"></div><div id="bidStatus"></div><h3>Test payment</h3><input type="text" id="cardNum" placeholder="Card number"><input type="text" id="cardExp" placeholder="MM/YY"><input type="text" id="cardCvv" placeholder="CVV"><button id="payBtn">Pay & win</button></div>
        <div id="director" class="page"><h2>Director</h2><p>Sareh Alavi – founder and curator, with 15 years in international art scene.</p></div>
        <div id="register" class="page"><h2>Register / Login</h2><input type="text" id="regName" placeholder="Name"><input type="email" id="regEmail" placeholder="Email"><input type="password" id="regPass" placeholder="Password"><button id="doReg">Register</button><hr><input type="email" id="loginEmail" placeholder="Email"><input type="password" id="loginPass" placeholder="Password"><button id="doLogin">Login</button><div id="userStatus"></div></div>
        <div id="store" class="page"><h2>Iranian Handicrafts</h2><div id="productsGrid" class="card-grid"></div><button id="viewCartBtn">🛒 View Cart</button><div id="cartDetails"></div></div>
        <div id="requests" class="page"><h2>Request forms</h2><h3>Masterclass</h3><input id="mcName" placeholder="Name"><input id="mcEmail" placeholder="Email"><input id="mcPhone" placeholder="Phone"><select id="mcType"><option>Masterclass</option><option>Exhibition</option></select><textarea id="mcMsg" placeholder="Message"></textarea><button id="submitReq">Submit request</button></div>
        <div id="adminPanel" class="page"><h2>Admin Panel</h2><input type="password" id="adminPass" placeholder="Password"><button id="adminLoginBtn">Login</button><div id="adminData"></div></div>
    </div>

    <div class="footer" id="footer">
        Москва, Луков переулок, 8 | +79671182030 , +79030166610 | info@sarehartgallery.com
    </div>
</div>

<canvas id="catCanvas" width="200" height="200"></canvas>
<div class="back-to-top" id="backToTop">↑</div>

<script type="module">
    import * as THREE from 'three';

    // ---------- Three.js background ----------
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    const renderer = new THREE.WebGLRenderer({ alpha: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.getElementById('bg-canvas').appendChild(renderer.domElement);

    const geometry = new THREE.TorusKnotGeometry(1.2, 0.3, 128, 16);
    const material = new THREE.MeshStandardMaterial({ color: 0x6C6D74, roughness: 0.3, metalness: 0.7 });
    const knot = new THREE.Mesh(geometry, material);
    scene.add(knot);
    const ambientLight = new THREE.AmbientLight(0x404060);
    scene.add(ambientLight);
    const dirLight = new THREE.DirectionalLight(0xffffff, 1);
    dirLight.position.set(1, 2, 1);
    scene.add(dirLight);
    camera.position.z = 4;
    function animateBg() {
        requestAnimationFrame(animateBg);
        knot.rotation.x += 0.005;
        knot.rotation.y += 0.01;
        renderer.render(scene, camera);
    }
    animateBg();

    // menu click changes color
    const menuLinks = document.querySelectorAll('.sidebar a');
    menuLinks.forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            const newColor = new THREE.Color().setHSL(Math.random(), 0.7, 0.5);
            material.color = newColor;
        });
    });

    // ---------- Simple state & localization ----------
    let currentLang = 'en';
    const translations = {
        en: {
            title: "Sareh Art Gallery", tagline: "Where art meets soul", about: "About", artists: "Our Artists", jurors: "Our Jurors",
            projects: "Projects", auctions: "Auctions", director: "Gallery Director", register: "Register", store: "Handicrafts Store",
            requests: "Requests", admin: "Admin"
        },
        ru: {
            title: "Галерея Сарех", tagline: "Где искусство встречает душу", about: "О нас", artists: "Наши художники",
            jurors: "Наши жюри", projects: "Проекты", auctions: "Аукционы", director: "Директор", register: "Регистрация",
            store: "Магазин", requests: "Заявки", admin: "Админ"
        }
    };
    function updateLanguage() {
        const t = translations[currentLang];
        document.getElementById('galleryTitle').innerText = t.title;
        document.getElementById('tagline').innerText = t.tagline;
        document.querySelectorAll('.sidebar a').forEach((a, idx) => {
            const keys = ['about', 'artists', 'jurors', 'projects', 'auctions', 'director', 'register', 'store', 'requests'];
            if (a.dataset.page && keys.includes(a.dataset.page)) a.innerText = t[a.dataset.page] || a.dataset.page;
        });
    }
    document.getElementById('langToggle').onclick = () => {
        currentLang = currentLang === 'en' ? 'ru' : 'en';
        updateLanguage();
    };
    updateLanguage();

    // ---------- Sidebar logic ----------
    const sidebar = document.getElementById('sidebar');
    document.getElementById('menuBtn').onclick = () => sidebar.classList.add('open');
    document.getElementById('closeSidebar').onclick = () => sidebar.classList.remove('open');
    const pages = document.querySelectorAll('.page');
    function showPage(pageId) {
        pages.forEach(p => p.classList.remove('active-page'));
        const target = document.getElementById(pageId);
        if (target) target.classList.add('active-page');
        sidebar.classList.remove('open');
    }
    document.querySelectorAll('.sidebar a').forEach(a => {
        a.addEventListener('click', (e) => {
            e.preventDefault();
            const pageId = a.getAttribute('data-page');
            if (pageId) showPage(pageId);
        });
    });
    // default home (hero only, but also show empty? Actually we keep hero + no page? show about as default)
    showPage('about');

    // ---------- Store logic (localStorage) ----------
    let products = [
        { id: 1, name_en: "Miniature", name_ru: "Миниатюра", price: 120, img: "🎨" },
        { id: 2, name_en: "Pottery", name_ru: "Керамика", price: 85, img: "🏺" },
        { id: 3, name_en: "Textile", name_ru: "Текстиль", price: 150, img: "🧵" },
        { id: 4, name_en: "Jewelry", name_ru: "Ювелирка", price: 220, img: "💍" }
    ];
    let cart = JSON.parse(localStorage.getItem('cart')) || [];
    function renderStore() {
        const grid = document.getElementById('productsGrid');
        grid.innerHTML = '';
        products.forEach(p => {
            const card = document.createElement('div');
            card.className = 'card product-card';
            card.innerHTML = `<div style="font-size:2rem">${p.img}</div><h3>${currentLang === 'en' ? p.name_en : p.name_ru}</h3><p>${p.price} USD</p><button data-id="${p.id}">Add to Cart</button>`;
            grid.appendChild(card);
        });
        document.querySelectorAll('#productsGrid button').forEach(btn => {
            btn.onclick = () => {
                const id = parseInt(btn.dataset.id);
                cart.push(products.find(p => p.id === id));
                localStorage.setItem('cart', JSON.stringify(cart));
                alert('Added to cart');
            };
        });
    }
    renderStore();
    document.getElementById('viewCartBtn').onclick = () => {
        let total = cart.reduce((s, i) => s + i.price, 0);
        document.getElementById('cartDetails').innerHTML = `<h4>Cart (${cart.length} items) total $${total}</h4><button id="checkoutBtn">Checkout</button>`;
        document.getElementById('checkoutBtn')?.addEventListener('click', () => {
            localStorage.removeItem('cart');
            cart = [];
            document.getElementById('cartDetails').innerHTML = '<p>Order placed (simulated).</p>';
        });
    };
    // auction
    let auctionItems = [{ name: "Abstract No.1", startBid: 500, currentBid: 500, timer: 60 }];
    function renderAuction() {
        const container = document.getElementById('auctionItems');
        if(!container) return;
        container.innerHTML = `<div><strong>${auctionItems[0].name}</strong> | Current bid: $${auctionItems[0].currentBid} | <span id="timer">${auctionItems[0].timer}s</span><br><input id="bidAmount" placeholder="Your bid"><button id="placeBid">Bid</button></div>`;
        document.getElementById('placeBid')?.addEventListener('click', () => {
            let bid = parseInt(document.getElementById('bidAmount').value);
            if(bid > auctionItems[0].currentBid) {
                auctionItems[0].currentBid = bid;
                localStorage.setItem('lastBid', bid);
                document.getElementById('bidStatus').innerHTML = 'Bid placed!';
            } else alert('Bid too low');
        });
        setInterval(() => {
            if(auctionItems[0].timer > 0) auctionItems[0].timer--;
            document.getElementById('timer') && (document.getElementById('timer').innerText = auctionItems[0].timer);
        }, 1000);
    }
    renderAuction();
    document.getElementById('payBtn')?.addEventListener('click', () => {
        let card = document.getElementById('cardNum').value;
        if(card.length > 10) alert('Payment simulated! Artwork won.');
        else alert('Invalid card');
    });
    // registration
    let users = JSON.parse(localStorage.getItem('users')) || [];
    document.getElementById('doReg')?.addEventListener('click', () => {
        let name = document.getElementById('regName').value;
        let email = document.getElementById('regEmail').value;
        let pass = document.getElementById('regPass').value;
        if(email && pass) {
            users.push({ name, email, password: pass });
            localStorage.setItem('users', JSON.stringify(users));
            alert('Registered');
        }
    });
    document.getElementById('doLogin')?.addEventListener('click', () => {
        let email = document.getElementById('loginEmail').value;
        let pass = document.getElementById('loginPass').value;
        let user = users.find(u => u.email === email && u.password === pass);
        if(user) {
            localStorage.setItem('loggedIn', email);
            document.getElementById('userStatus').innerHTML = `Logged as ${email}`;
        } else alert('Invalid');
    });
    // requests
    document.getElementById('submitReq')?.addEventListener('click', () => {
        let reqs = JSON.parse(localStorage.getItem('requests')) || [];
        reqs.push({ name: document.getElementById('mcName').value, email: document.getElementById('mcEmail').value, phone: document.getElementById('mcPhone').value, type: document.getElementById('mcType').value, msg: document.getElementById('mcMsg').value });
        localStorage.setItem('requests', JSON.stringify(reqs));
        alert('Request sent');
    });
    // admin
    document.getElementById('adminLoginBtn')?.addEventListener('click', () => {
        let pass = document.getElementById('adminPass').value;
        if(pass === 'admin123') {
            let reqs = JSON.parse(localStorage.getItem('requests')) || [];
            let usersList = JSON.parse(localStorage.getItem('users')) || [];
            let cartData = JSON.parse(localStorage.getItem('cart')) || [];
            document.getElementById('adminData').innerHTML = `<h3>Requests</h3><pre>${JSON.stringify(reqs,null,2)}</pre><h3>Users</h3><pre>${JSON.stringify(usersList,null,2)}</pre><h3>Cart</h3><pre>${JSON.stringify(cartData,null,2)}</pre>`;
        } else alert('Wrong password');
    });
    document.getElementById('adminLink').onclick = () => { showPage('adminPanel'); };
    // dark/light
    document.getElementById('themeToggle').onclick = () => {
        document.body.classList.toggle('light-mode');
    };
    // back to top
    window.onscroll = () => {
        let btn = document.getElementById('backToTop');
        if(window.scrollY > 300) btn.style.opacity = '1'; else btn.style.opacity = '0';
    };
    document.getElementById('backToTop').onclick = () => window.scrollTo({top:0, behavior:'smooth'});

    // ---------- 2D Cat Mascot (derpy, fluffy, artistic) ----------
    const catCanvas = document.getElementById('catCanvas');
    const ctx = catCanvas.getContext('2d');
    let catFrame = 0;
    let mouseX = 0, mouseY = 0;
    let eyeOffset = 0;
    catCanvas.width = 200; catCanvas.height = 200;
    function drawCat(xOffset = 0, yOffset = 0, blink = false, eyeWander = 0) {
        ctx.clearRect(0, 0, 200, 200);
        // fluffy body
        ctx.save();
        ctx.shadowBlur = 0;
        ctx.beginPath();
        ctx.ellipse(100 + xOffset*5, 110 + yOffset*3, 55, 50, 0, 0, Math.PI*2);
        ctx.fillStyle = '#E8DDD0';
        ctx.fill();
        for(let i=0;i<12;i++) { // fluff tufts
            ctx.beginPath();
            ctx.moveTo(80 + Math.random()*40, 70);
            ctx.lineTo(85 + Math.random()*30, 55);
            ctx.lineTo(100 + Math.random()*20, 72);
            ctx.fillStyle = '#DBC8A8';
            ctx.fill();
        }
        // head
        ctx.beginPath();
        ctx.ellipse(100 + xOffset*3, 80 + yOffset*2, 45, 40, 0, 0, Math.PI*2);
        ctx.fillStyle = '#F2E6D8';
        ctx.fill();
        // ears (folded)
        ctx.beginPath(); ctx.moveTo(65, 55); ctx.quadraticCurveTo(75, 35, 85, 55); ctx.fillStyle = '#C9B69A'; ctx.fill();
        ctx.beginPath(); ctx.moveTo(135, 55); ctx.quadraticCurveTo(125, 35, 115, 55); ctx.fill();
        // eyes (derpy asymmetric)
        let leftEyeX = 80 + eyeWander*3;
        let rightEyeX = 120 + eyeWander*2;
        let leftEyeY = 70 + (eyeWander*1.5);
        let rightEyeY = 68 - (eyeWander*0.5);
        ctx.fillStyle = '#FFFFFF';
        ctx.beginPath(); ctx.ellipse(leftEyeX, leftEyeY, 12, 14, 0, 0, Math.PI*2); ctx.fill();
        ctx.beginPath(); ctx.ellipse(rightEyeX, rightEyeY, 12, 14, 0, 0, Math.PI*2); ctx.fill();
        // huge pupils
        ctx.fillStyle = '#00A896';
        ctx.beginPath(); ctx.ellipse(leftEyeX + (blink?0:2), leftEyeY + (blink?0:1), 9, 10, 0, 0, Math.PI*2); ctx.fill();
        ctx.beginPath(); ctx.ellipse(rightEyeX + (blink?0:-1), rightEyeY + (blink?0:2), 9, 10, 0, 0, Math.PI*2); ctx.fill();
        ctx.fillStyle = '#000000';
        ctx.beginPath(); ctx.arc(leftEyeX+2, leftEyeY+1, 6, 0, Math.PI*2); ctx.fill();
        ctx.beginPath(); ctx.arc(rightEyeX+1, rightEyeY+2, 6, 0, Math.PI*2); ctx.fill();
        // eye sparkle
        ctx.fillStyle = 'white';
        ctx.beginPath(); ctx.arc(leftEyeX-2, leftEyeY-2, 2, 0, Math.PI*2); ctx.fill();
        ctx.beginPath(); ctx.arc(rightEyeX-3, rightEyeY-1, 2, 0, Math.PI*2); ctx.fill();
        // crooked nose
        ctx.fillStyle = '#FFB7B2';
        ctx.beginPath(); ctx.ellipse(100 + xOffset*2, 90, 5, 4, 0.2, 0, Math.PI*2); ctx.fill();
        // whiskers messy
        ctx.beginPath(); ctx.moveTo(70, 85); ctx.lineTo(45, 80); ctx.lineTo(48, 88); ctx.fillStyle = '#D3D1CE'; ctx.fill();
        ctx.beginPath(); ctx.moveTo(130, 82); ctx.lineTo(155, 78); ctx.lineTo(152, 86); ctx.fill();
        // hat (patchwork beret)
        ctx.fillStyle = '#D4A5A5'; ctx.beginPath(); ctx.ellipse(100, 45, 30, 20, 0.2, 0, Math.PI*2); ctx.fill();
        ctx.fillStyle = '#9BBF9B'; ctx.beginPath(); ctx.ellipse(85, 42, 12, 8, 0, 0, Math.PI*2); ctx.fill();
        // scarf
        ctx.fillStyle = '#E25822'; ctx.fillRect(75, 100, 50, 15);
        ctx.fillStyle = '#F4C542'; ctx.fillRect(80, 105, 40, 8);
        // palette and brush
        ctx.fillStyle = '#8B5A2B'; ctx.beginPath(); ctx.ellipse(140, 130, 15, 10, 0.5, 0, Math.PI*2); ctx.fill();
        ctx.fillStyle = '#FF5733'; ctx.beginPath(); ctx.arc(147, 128, 3, 0, Math.PI*2); ctx.fill();
        ctx.beginPath(); ctx.moveTo(155, 125); ctx.lineTo(165, 115); ctx.lineWidth = 3; ctx.strokeStyle = '#5C4033'; ctx.stroke();
        ctx.restore();
    }
    let blink = false;
    setInterval(() => { blink = !blink; }, 3000);
    let wander = 0;
    function animateCat() {
        wander = Math.sin(Date.now() / 1200) * 2;
        drawCat(0, 0, blink, wander);
        requestAnimationFrame(animateCat);
    }
    animateCat();
    catCanvas.addEventListener('click', () => {
        const utterance = new SpeechSynthesisUtterance(currentLang === 'en' ? 'Meow! Welcome to Sareh Art Gallery' : 'Мяу! Добро пожаловать в галерею Сарех');
        window.speechSynthesis.cancel();
        window.speechSynthesis.speak(utterance);
    });
    document.addEventListener('mousemove', (e) => {
        let rect = catCanvas.getBoundingClientRect();
        let cx = rect.left + rect.width/2;
        let cy = rect.top + rect.height/2;
        let dx = (e.clientX - cx) / 30;
        let dy = (e.clientY - cy) / 30;
        // head follow (subtle)
        drawCat(dx*0.3, dy*0.2, blink, wander);
    });
</script>
</body>
</html>
