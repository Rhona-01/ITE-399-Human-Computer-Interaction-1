HTML:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Gourmet Haven | Premium Catering</title>
    <link rel="stylesheet" href="Landingpage.css">
</head>
<body>

<nav class="nav-chan">
    <div class="logo">🍽️ Gourmet Haven</div>
    <div class="burger" onclick="toggleMenu()">
        <div></div>
        <div></div>
        <div></div>
    </div>
    <div class="nav-links" id="navLinks">
        <a onclick="scrollToHome()">🏠 Home</a>
        <a onclick="scrollToAbout()">📖 About</a>
        <a onclick="scrollToMenu()">✨ Menu</a>
    </div>
</nav>

<!-- HERO / LANDING SECTION -->
<section class="hero" id="homeSection">
    <img class="hero-bg" src="https://otbcatering.co.za/wp-content/uploads/2023/09/buffet-food-catering-food-party-restaurant-mini-canapes-snacks-appetizers-made-by-aiartificial-intelligence_41969-11904.jpg" alt="catering spread">
    <div class="hero-overlay"></div>
    <div class="hero-content">
        <h1>Gourmet Haven Catering</h1>
        <p>Exquisite flavors, crafted for your special moments</p>
        <a href="order.html" class="order-now-btn">✨ Order Now ✨</a>
    </div>
</section>

<!-- ABOUT SECTION -->
<section class="section" id="aboutSection">
    <div class="section-title"><span>✦ Our Culinary Story ✦</span></div>
    <div class="about-grid">
        <div class="about-text">
            <p>Founded with a passion for authentic Filipino feast & modern elegance, Gourmet Haven brings together time-honored recipes and premium ingredients. Every platter is curated by master chefs who believe that food is love served warm.</p>
            <p>From intimate gatherings to grand celebrations, our catering transforms moments into memories. We prioritize fresh produce, traditional cooking methods, and an unforgettable taste that speaks heritage.</p>
            <p><strong>📍 CDO's premium catering service — we deliver excellence.</strong></p>
        </div>
        <div class="about-img">
            <img src="https://images.pexels.com/photos/4394612/pexels-photo-4394612.jpeg?auto=compress&cs=tinysrgb&w=600" alt="chef preparing gourmet food">
        </div>
    </div>
</section>

<!-- MENU SECTION - Fixed Dish Images (Non-Editable) -->
<section class="section" id="menuSection">
    <div class="section-title"><span>🍛 Our Signature Menu</span></div>
    
    <div class="menu-cards" id="menuCardsContainer">
        <!-- Menu cards will be populated by JavaScript with fixed images -->
    </div>
    
    <div class="order-redirect">
        <p>Ready to place your order?</p>
        <a href="order.html" class="redirect-order-btn">📝 Go to Order Page →</a>
    </div>
    
    <footer>✨ Freshly prepared • Authentic recipes • Premium service ✨</footer>
</section>

<script>
    // Food data
    const food_names = ["Chicken Adobo Platter", "Lechon Kawali", "Fried Rice Bilao", "Mixed Vegetables", "Fruit Salad Bowl"];
    const food_prices = [2500, 3000, 1200, 800, 1000];
    
    // Fixed dish images (pre-loaded, non-editable)
    const dishImages = [
        "https://recipetineats.com/wp-content/uploads/2015/02/Filipino-Chicken-Adobo_6.jpg",
        "https://almostnordic.com/wp-content/uploads/2022/09/lechon-kawali-recipe.jpg",
        "https://cdn.shopify.com/s/files/1/0557/5390/0228/products/inasal-rice_1024x1024.png?v=1659108234",
        "https://kalabashcuisine.com/wp-content/uploads/2022/10/mixed-vegetables.jpg",
        "https://www.shelovesbiscotti.com/wp-content/uploads/2020/06/Healthy-Fruit-Salad-Recipe-5.jpg"
    ];
    
    // Descriptions for each dish
    const descriptions = [
        "Tender chicken marinated in soy, vinegar, and garlic, slow-cooked to perfection. A classic Filipino comfort food.",
        "Crispy deep-fried pork belly with golden crackling, served with signature liver sauce. Crunchy on the outside, juicy inside.",
        "Garlicky fried rice mixed with scrambled eggs and green peas, perfect for sharing. Aromatic and flavorful.",
        "Fresh seasonal vegetables stir-fried in savory oyster sauce with tofu. Healthy and delicious.",
        "Assorted fresh fruits with creamy coconut dressing and cheese toppings. A refreshing end to your feast."
    ];
    
    // Render menu cards with fixed images (no editable inputs)
    function renderMenu() {
        const container = document.getElementById('menuCardsContainer');
        if (!container) return;
        
        let cardsHtml = '';
        for (let i = 0; i < food_names.length; i++) {
            cardsHtml += `
                <div class="food-card">
                    <div class="food-image-container">
                        <img class="food-dish-img" src="${dishImages[i]}" alt="${food_names[i]}" onerror="this.src='https://placehold.co/300x200?text=🍽️+Image+Not+Found'">
                    </div>
                    <h3>${food_names[i]}</h3>
                    <div class="price">₱${food_prices[i].toLocaleString()}</div>
                    <div class="menu-description">${descriptions[i]}</div>
                    <div class="dish-tags">
                        <span class="tag">⭐ Premium</span>
                        <span class="tag">🔥 Best Seller</span>
                    </div>
                </div>
            `;
        }
        container.innerHTML = cardsHtml;
    }
    
    // Scroll functions
    function scrollToHome() {
        document.getElementById('homeSection').scrollIntoView({ behavior: 'smooth' });
        closeMobileMenu();
    }
    
    function scrollToAbout() {
        document.getElementById('aboutSection').scrollIntoView({ behavior: 'smooth' });
        closeMobileMenu();
    }
    
    function scrollToMenu() {
        document.getElementById('menuSection').scrollIntoView({ behavior: 'smooth' });
        closeMobileMenu();
    }
    
    // Mobile menu functions
    function toggleMenu() {
        const navLinks = document.getElementById('navLinks');
        navLinks.classList.toggle('active');
        const burger = document.querySelector('.burger');
        const lines = document.querySelectorAll('.burger div');
        if (navLinks.classList.contains('active')) {
            if (lines.length === 3) {
                lines[0].style.transform = 'rotate(45deg) translate(5px, 6px)';
                lines[1].style.opacity = '0';
                lines[2].style.transform = 'rotate(-45deg) translate(5px, -6px)';
            }
        } else {
            lines.forEach(l => { l.style.transform = ''; l.style.opacity = '1'; });
        }
    }
    
    function closeMobileMenu() {
        const navLinks = document.getElementById('navLinks');
        if (navLinks.classList.contains('active')) {
            navLinks.classList.remove('active');
            const lines = document.querySelectorAll('.burger div');
            lines.forEach(l => { l.style.transform = ''; l.style.opacity = '1'; });
        }
    }
    
    // Make functions global
    window.scrollToMenu = scrollToMenu;
    window.scrollToAbout = scrollToAbout;
    window.scrollToHome = scrollToHome;
    window.toggleMenu = toggleMenu;
    
    // Initialize page
    renderMenu();
</script>
</body>
</html>

CSS:

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
    background: #0f0e0a;
    overflow-x: hidden;
    color: #f5f0e6;
}

::-webkit-scrollbar {
    width: 8px;
}
::-webkit-scrollbar-track {
    background: #1e1c16;
}
::-webkit-scrollbar-thumb {
    background: #c9a03d;
    border-radius: 10px;
}

/* Navigation */
.nav-chan {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 18px 48px;
    z-index: 100;
    background: rgba(0, 0, 0, 0.75);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(255, 215, 120, 0.2);
}

.nav-chan .logo {
    font-size: 1.7rem;
    font-weight: 800;
    background: linear-gradient(135deg, #FFEFC0, #F5CD6D);
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
}

.nav-links {
    display: flex;
    gap: 38px;
}

.nav-links a {
    color: #faf3e0;
    text-decoration: none;
    font-size: 1.05rem;
    font-weight: 500;
    transition: 0.2s;
    padding: 6px 0;
    border-bottom: 2px solid transparent;
    cursor: pointer;
}

.nav-links a:hover {
    color: #ffdf8c;
    border-bottom-color: #ffd966;
}

.burger {
    display: none;
    flex-direction: column;
    gap: 5px;
    cursor: pointer;
}

.burger div {
    width: 28px;
    height: 3px;
    background-color: #f9eec1;
    border-radius: 4px;
    transition: 0.3s;
}

/* Hero Section */
.hero {
    position: relative;
    width: 100%;
    height: 100vh;
    overflow: hidden;
}

.hero-bg {
    width: 100%;
    height: 100%;
    object-fit: cover;
    filter: brightness(0.7);
}

.hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(0, 0, 0, 0.55), rgba(0, 0, 0, 0.3));
    z-index: 2;
}

.hero-content {
    position: absolute;
    bottom: 18%;
    left: 0;
    right: 0;
    text-align: center;
    z-index: 12;
}

.hero-content h1 {
    font-size: 3.5rem;
    font-weight: 800;
    background: linear-gradient(135deg, #FFF8E7, #F5D98F);
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
}

.hero-content p {
    font-size: 1.2rem;
    margin-top: 12px;
    color: #f8efda;
}

.order-now-btn {
    display: inline-block;
    margin-top: 28px;
    background: linear-gradient(105deg, #e4a022, #d48a1a);
    padding: 14px 42px;
    font-size: 1.4rem;
    font-weight: 700;
    color: #1f1b0e;
    border-radius: 60px;
    text-decoration: none;
    transition: all 0.25s;
    border: 1px solid rgba(255, 215, 100, 0.6);
}

.order-now-btn:hover {
    transform: scale(1.02);
    background: linear-gradient(105deg, #f5b42b, #e09a20);
}

/* Sections */
.section {
    padding: 90px 10%;
    max-width: 1400px;
    margin: 0 auto;
}

.section-title {
    font-size: 2.5rem;
    font-weight: 700;
    text-align: center;
    margin-bottom: 48px;
}

.section-title span {
    background: linear-gradient(120deg, #F5D98F, #E6BC5E);
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
    border-bottom: 3px solid #e6b13e;
    padding-bottom: 8px;
}

/* About Section */
.about-grid {
    display: flex;
    gap: 50px;
    align-items: center;
    flex-wrap: wrap;
    background: rgba(30, 27, 20, 0.6);
    backdrop-filter: blur(4px);
    border-radius: 48px;
    padding: 40px;
    border: 1px solid rgba(210, 170, 70, 0.3);
}

.about-text {
    flex: 1;
}

.about-text p {
    font-size: 1.2rem;
    line-height: 1.5;
    margin-bottom: 20px;
    color: #ece3d4;
}

.about-img {
    flex: 1;
    border-radius: 32px;
    overflow: hidden;
}

.about-img img {
    width: 100%;
    height: auto;
    display: block;
}

/* Menu Cards */
.menu-cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
    margin-top: 20px;
}

.food-card {
    background: rgba(20, 18, 14, 0.9);
    backdrop-filter: blur(4px);
    border-radius: 32px;
    padding: 20px;
    width: 280px;
    text-align: center;
    transition: all 0.25s;
    border: 1px solid rgba(230, 180, 70, 0.4);
}

.food-card:hover {
    transform: translateY(-6px);
    border-color: #e6b13e;
}

.food-image-container {
    width: 100%;
    height: 180px;
    overflow: hidden;
    border-radius: 20px;
    margin-bottom: 15px;
}

.food-dish-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.food-card h3 {
    font-size: 1.3rem;
    margin: 10px 0;
    color: #f7e5bf;
}

.price {
    font-size: 1.6rem;
    font-weight: 700;
    color: #f5bc5c;
    margin: 10px 0;
}

.menu-description {
    font-size: 0.85rem;
    color: #bcab85;
    margin: 10px 0;
    line-height: 1.4;
}

.dish-tags {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-top: 10px;
}

.tag {
    background: #e6b13e33;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 0.7rem;
    color: #f5cd6d;
}

/* Image URL Panel */
.image-url-panel {
    background: rgba(30, 27, 20, 0.7);
    border-radius: 28px;
    padding: 24px;
    margin-bottom: 40px;
    border: 1px solid #e6b13e55;
}

.image-url-panel h3 {
    color: #f5cd6d;
    margin-bottom: 8px;
}

.url-inputs {
    display: flex;
    flex-direction: column;
    gap: 15px;
    margin: 20px 0;
}

.url-input-group {
    display: flex;
    align-items: center;
    gap: 15px;
    flex-wrap: wrap;
    background: #1a1710;
    padding: 12px 16px;
    border-radius: 16px;
}

.url-input-group label {
    min-width: 180px;
    font-weight: 500;
    color: #f0e2c5;
}

.url-input-group input {
    flex: 1;
    padding: 10px 14px;
    background: #2c271e;
    border: 1px solid #5f4e2e;
    border-radius: 30px;
    color: #f5f0e6;
    font-size: 0.9rem;
}

.url-input-group input:focus {
    outline: none;
    border-color: #e6b13e;
}

.preview-thumb {
    width: 50px;
    height: 50px;
    background: #2c271e;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
}

.apply-images-btn, .reset-images-btn, .redirect-order-btn {
    background: #e6b13e;
    border: none;
    padding: 10px 24px;
    border-radius: 40px;
    font-weight: bold;
    cursor: pointer;
    margin-right: 12px;
    transition: 0.2s;
}

.reset-images-btn {
    background: #4a3720;
    color: #f5cd6d;
}

.redirect-order-btn {
    display: inline-block;
    text-decoration: none;
    background: linear-gradient(105deg, #e4a022, #d48a1a);
    color: #1f1b0e;
    margin-top: 20px;
}

.order-redirect {
    text-align: center;
    margin-top: 50px;
    padding: 30px;
    background: rgba(230, 177, 62, 0.1);
    border-radius: 40px;
}

.order-redirect p {
    font-size: 1.2rem;
    margin-bottom: 15px;
    color: #f5cd6d;
}

.qty-control {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 14px;
    margin: 14px 0;
}

.qty-control button {
    background: #2c271e;
    border: none;
    color: #ffda88;
    font-size: 1.5rem;
    width: 36px;
    height: 36px;
    border-radius: 30px;
    cursor: pointer;
}

.qty-control button:hover {
    background: #e6b13e;
    color: #1f1b10;
}

.qty-num {
    font-size: 1.3rem;
    font-weight: 600;
    min-width: 40px;
}

.add-to-cart {
    background: #e6b13e;
    border: none;
    padding: 10px 0;
    width: 100%;
    border-radius: 60px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.2s;
}

.add-to-cart:hover {
    background: #ffcd6b;
    transform: scale(0.97);
}

footer {
    text-align: center;
    padding: 32px;
    color: #aa9f86;
}

/* Mobile Responsive */
@media screen and (max-width: 768px) {
    .nav-chan {
        padding: 14px 24px;
    }
    
    .burger {
        display: flex;
    }
    
    .nav-links {
        display: none;
        flex-direction: column;
        position: absolute;
        top: 70px;
        left: 0;
        width: 100%;
        background: rgba(0, 0, 0, 0.95);
        padding: 28px;
        text-align: center;
        gap: 20px;
    }
    
    .nav-links.active {
        display: flex;
    }
    
    .hero-content h1 {
        font-size: 2.3rem;
    }
    
    .order-now-btn {
        font-size: 1.2rem;
        padding: 10px 28px;
    }
    
    .section {
        padding: 50px 5%;
    }
    
    .section-title {
        font-size: 1.8rem;
    }
    
    .about-grid {
        flex-direction: column;
        padding: 24px;
    }
    
    .url-input-group {
        flex-direction: column;
        align-items: stretch;
    }
    
    .url-input-group label {
        min-width: auto;
    }
}
