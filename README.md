# Ex.05 Complex Problem: Restaurant Website
## Date:09-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
~~~

index.html

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#173c31">
  <title>மண் வாசனை | Mann Vaasனை — Tamil Kitchen</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a class="brand" href="#home"><span class="brand-mark">ம</span><span>மண் வாசனை<small>MANN VAASANAI · TAMIL KITCHEN</small></span></a>
    <nav aria-label="Main navigation"><a href="#home">Home</a><a href="#menu">Our Menu</a><a href="#story">Our Story</a><a href="#team">Our People</a><a href="#contact">Contact</a></nav>
    <a class="header-cta" href="#contact">Reserve a table <span>↗</span></a>
  </header>
  <main>
    <section class="hero" id="home">
      <div class="hero-copy"><p class="eyebrow">தமிழ்நாட்டின் சுவை · FLAVOURS OF TAMIL NADU</p><h1>Rooted in the<br><em>soil of the south.</em></h1><p class="intro">From a slow-simmered Chettinad curry to a crisp dosa at dawn, every plate carries the warmth of a Tamil home.</p><a class="button" href="#menu">Discover our menu <span>↓</span></a><div class="hero-note"><span>✳</span> Cooked with patience. Served with love.</div></div>
      <div class="hero-art" role="img" aria-label="Illustration of banana-leaf meal with dosa, sambar and chutneys"><div class="sun-disc"></div><div class="leaf"><div class="leaf-vein"></div><div class="meal"><div class="dosa"></div><div class="bowl bowl-one"><i></i></div><div class="bowl bowl-two"><i></i></div><div class="bowl bowl-three"><i></i></div><div class="rice"></div><span class="meal-label">வாழை இலையில் விருந்து</span></div></div><span class="art-caption">A FEAST, THE TAMIL WAY</span><span class="art-stamp">சுவை<br>மணம்<br>மரபு</span></div>
    </section>
    <section class="welcome" id="story"><p class="eyebrow">FROM OUR FAMILY TO YOURS</p><h2>Good food has a <em>long memory.</em></h2><p>Our recipes travel from the spice markets of Madurai to the kitchens of Chettinad, shaped by seasonal produce, stone-ground masalas and the generous spirit of Tamil Nadu.</p><a class="text-link" href="#team">Meet the makers <span>→</span></a></section>
    <section class="menu-section section-pad" id="menu"><div class="section-heading"><div><p class="eyebrow">FRESH FROM OUR KITCHEN</p><h2>A table full of <em>tradition.</em></h2></div><p>Vegetarian favourites and family recipes, made fresh every day.</p></div><div class="menu-grid">
      <article class="dish"><span class="dish-icon">🥞</span><div><h3>Madras Masala Dosa</h3><p>Golden rice crepe, spiced potato, coconut chutney</p></div><b>₹240</b></article>
      <article class="dish"><span class="dish-icon">🍚</span><div><h3>Chettinad Chicken</h3><p>Roasted spices, curry leaves, soft kal dosa</p></div><b>₹390</b></article>
      <article class="dish"><span class="dish-icon">🥘</span><div><h3>Thalapakatti Biryani</h3><p>Seeraga samba rice, herbs, house masala</p></div><b>₹360</b></article>
      <article class="dish"><span class="dish-icon">🥬</span><div><h3>Vazhai Ilai Meals</h3><p>Rice, sambar, kootu, poriyal, appalam, pickle</p></div><b>₹290</b></article>
      <article class="dish"><span class="dish-icon">🍲</span><div><h3>Madurai Mutton Chukka</h3><p>Slow cooked with pepper, fennel and shallots</p></div><b>₹430</b></article>
      <article class="dish"><span class="dish-icon">🥣</span><div><h3>Ragi Koozh Bowl</h3><p>Cool finger-millet porridge, shallots, green chilli</p></div><b>₹180</b></article>
      <article class="dish"><span class="dish-icon">🫓</span><div><h3>Parotta & Salna</h3><p>Flaky layered parotta with our warming gravy</p></div><b>₹220</b></article>
      <article class="dish"><span class="dish-icon">🍛</span><div><h3>Pongal & Gothsu</h3><p>Ghee-rich ven pongal, ginger and brinjal gothsu</p></div><b>₹210</b></article>
      <article class="dish"><span class="dish-icon">🥥</span><div><h3>Kongunadu Veg Curry</h3><p>Market vegetables, coconut and freshly milled spice</p></div><b>₹280</b></article>
      <article class="dish"><span class="dish-icon">🦐</span><div><h3>Thoothukudi Prawn Masala</h3><p>Tamarind, tomato and coastal curry leaves</p></div><b>₹420</b></article>
      <article class="dish"><span class="dish-icon">🍮</span><div><h3>Jigarthanda</h3><p>Madurai classic with badam pisin and nannari</p></div><b>₹160</b></article>
      <article class="dish"><span class="dish-icon">🍯</span><div><h3>Sweet Adhirasam</h3><p>Jaggery, rice flour and a touch of cardamom</p></div><b>₹140</b></article>
    </div></section>
    <section class="people-section section-pad" id="team"><div class="section-heading"><div><p class="eyebrow">THE PEOPLE WHO MAKE IT HOME</p><h2>Meet our <em>kitchen family.</em></h2></div><p>Recipes are only as good as the hands that make them.</p></div><div class="people-grid">
      <article class="person"><div class="portrait p1" role="img" aria-label="Portrait illustration of chef Meenakshi"><span>👩🏽‍🍳</span></div><h3>Meenakshi</h3><p>Head Chef · Madurai</p></article>
      <article class="person"><div class="portrait p2" role="img" aria-label="Portrait illustration of chef Arul"><span>👨🏽‍🍳</span></div><h3>Arul</h3><p>Chettinad Specialist</p></article>
      <article class="person"><div class="portrait p3" role="img" aria-label="Portrait illustration of chef Kavitha"><span>👩🏾‍🍳</span></div><h3>Kavitha</h3><p>Dosa & Tiffin Chef</p></article>
      <article class="person"><div class="portrait p4" role="img" aria-label="Portrait illustration of chef Senthil"><span>🧑🏽‍🍳</span></div><h3>Senthil</h3><p>Grill & Curry Chef</p></article>
      <article class="person"><div class="portrait p5" role="img" aria-label="Portrait illustration of chef Nila"><span>👩🏽‍🍳</span></div><h3>Nila</h3><p>Sweets & Desserts</p></article>
      <article class="person"><div class="portrait p6" role="img" aria-label="Portrait illustration of host Karthik"><span>👨🏾‍💼</span></div><h3>Karthik</h3><p>Guest Host · Coimbatore</p></article>
    </div></section>
    <section class="contact-section" id="contact"><div><p class="eyebrow">COME AS YOU ARE</p><h2>There’s always<br><em>room at our table.</em></h2></div><div class="contact-card"><p><b>FIND US</b><br>24 Bazaar Road, Mylapore<br>Chennai, Tamil Nadu 600004</p><p><b>CALL OR WRITE</b><br>+91 44 4567 2323<br><a href="mailto:vanakkam@mannvaasanai.in">vanakkam@mannvaasanai.in</a></p><p><b>OPEN DAILY</b><br>Lunch 12–3 · Dinner 6:30–10:30</p><a class="button button-light" href="tel:+914445672323">Call to reserve <span>↗</span></a></div></section>
  </main>
  <footer><a class="brand footer-brand" href="#home"><span class="brand-mark">ம</span><span>மண் வாசனை<small>MANN VAASANAI · TAMIL KITCHEN</small></span></a><span>Made with care by Prakash · சென்னை</span><a href="#home">Back to top ↑</a></footer>
</body>
</html>


style.css

:root {
  --forest: #173c31;
  --leaf: #315b43;
  --cream: #f7f3e9;
  --paper: #fffdf7;
  --terra: #c96c45;
  --ink: #23382d;
  --muted: #737b6b;
  --line: #e6dfd0;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  background: var(--cream);
  color: var(--ink);
  font-family: Georgia, "Times New Roman", serif;
}

a {
  color: inherit;
}

.site-header {
  height: 88px;
  padding: 0 7%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid var(--line);
  background: #f7f3e9;
  gap: 24px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 11px;
  text-decoration: none;
  color: var(--forest);
  font-size: 19px;
  font-weight: bold;
  white-space: nowrap;
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 39px;
  height: 39px;
  border-radius: 50%;
  background: var(--forest);
  color: #f5d69c;
  font-size: 22px;
}

.brand small {
  display: block;
  font: 8px Arial, sans-serif;
  letter-spacing: .15em;
  margin-top: 4px;
  color: #777;
}

.site-header nav {
  display: flex;
  gap: 30px;
}

.site-header nav a,
.header-cta {
  font: 13px Arial, sans-serif;
  text-decoration: none;
}

.site-header nav a:hover,
.text-link:hover {
  color: var(--terra);
}

.header-cta,
.button {
  background: var(--forest);
  color: #fff;
  text-decoration: none;
  padding: 14px 18px;
  font: 12px Arial, sans-serif;
  letter-spacing: .03em;
}

.header-cta span,
.button span {
  margin-left: 12px;
  color: #f0c982;
}

.hero {
  min-height: 600px;
  padding: 74px 10%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 7%;
}

.eyebrow {
  font: 700 10px Arial, sans-serif;
  letter-spacing: .19em;
  color: var(--terra);
}

h1,
h2 {
  font: normal clamp(44px, 6vw, 76px)/1.07 Georgia, "Times New Roman", serif;
  letter-spacing: -.035em;
  margin: 18px 0 22px;
  color: var(--forest);
}

h1 em,
h2 em {
  color: var(--terra);
  font-style: italic;
}

.intro {
  max-width: 430px;
  color: #606c60;
  font: 16px/1.8 Arial, sans-serif;
  margin: 0 0 28px;
}

.hero-note {
  margin-top: 29px;
  color: var(--muted);
  font: 12px Arial, sans-serif;
}

.hero-note span {
  color: var(--terra);
  font-size: 19px;
  vertical-align: middle;
  margin-right: 8px;
}

.hero-art {
  height: 420px;
  position: relative;
  display: grid;
  place-items: center;
  background: #d8bd85;
  overflow: hidden;
}

.sun-disc {
  position: absolute;
  width: 245px;
  height: 245px;
  border-radius: 50%;
  background: #e7d39c;
  top: 30px;
  right: 45px;
}

.leaf {
  position: relative;
  width: 84%;
  height: 67%;
  border-radius: 50% 10% 50% 10%;
  transform: rotate(-8deg);
  background: linear-gradient(145deg, #5b8657, #2b5b40 70%);
  box-shadow: 0 20px 40px #21442d45;
  display: grid;
  place-items: center;
}

.leaf:before {
  content: "";
  position: absolute;
  left: 8%;
  right: 8%;
  top: 50%;
  height: 2px;
  background: #b1c482;
  transform: rotate(-5deg);
}

.leaf-vein {
  position: absolute;
  inset: 15% 0 15% 50%;
  width: 1px;
  background: #a6be7c;
  transform: rotate(82deg);
}

.meal {
  width: 74%;
  height: 70%;
  position: relative;
  background: #f3e3bd;
  border-radius: 50%;
  transform: rotate(8deg);
  box-shadow: 0 4px 12px #142e2340;
}

.dosa {
  position: absolute;
  width: 44%;
  height: 58%;
  left: 12%;
  top: 20%;
  border-radius: 50% 50% 42% 45%;
  background: linear-gradient(120deg, #d69743, #f2c773 55%, #ca8138);
  transform: rotate(-24deg);
  box-shadow: inset -7px -6px 0 #a96c35;
}

.bowl {
  position: absolute;
  width: 21%;
  aspect-ratio: 1;
  border-radius: 50%;
  background: #ddd2ba;
  box-shadow: inset 0 0 0 5px #f7f1de;
}

.bowl i {
  position: absolute;
  inset: 21%;
  border-radius: 50%;
  background: #e4a13d;
}

.bowl-one {
  right: 18%;
  top: 17%;
}

.bowl-two {
  right: 21%;
  bottom: 15%;
}

.bowl-two i {
  background: #9d583f;
}

.bowl-three {
  left: 43%;
  bottom: 11%;
}

.bowl-three i {
  background: #78914e;
}

.rice {
  position: absolute;
  left: 32%;
  top: 33%;
  width: 27%;
  height: 25%;
  background: radial-gradient(ellipse, #fff9e8 0 57%, transparent 60%);
  border-radius: 50%;
  transform: rotate(18deg);
}

.meal-label {
  position: absolute;
  bottom: 6%;
  left: 30%;
  font: 10px Arial, sans-serif;
  color: var(--forest);
}

.art-caption {
  position: absolute;
  bottom: 16px;
  left: 20px;
  font: 9px Arial, sans-serif;
  letter-spacing: .15em;
  color: #334531;
}

.art-stamp {
  position: absolute;
  right: 20px;
  bottom: 20px;
  border: 1px solid #f7f3e999;
  border-radius: 50%;
  width: 60px;
  height: 60px;
  display: grid;
  place-content: center;
  text-align: center;
  color: #fff8df;
  font-size: 11px;
  line-height: 1.3;
  transform: rotate(10deg);
}

.welcome {
  text-align: center;
  padding: 76px 20px 88px;
  background: var(--forest);
  color: #f8f3e8;
}

.welcome .eyebrow {
  color: #e8b77b;
}

.welcome h2 {
  font-size: clamp(39px, 5vw, 58px);
  color: #fff8e8;
}

.welcome h2 em {
  color: #e5a572;
}

.welcome > p:not(.eyebrow) {
  max-width: 650px;
  margin: 0 auto 22px;
  font: 15px/1.8 Arial, sans-serif;
  color: #d6ded0;
}

.text-link {
  color: #f2d6a2;
  font: 13px Arial, sans-serif;
  text-decoration: none;
  border-bottom: 1px solid #e5c78a;
  padding-bottom: 5px;
}

.text-link span {
  padding-left: 8px;
}

.section-pad {
  padding: 85px 9%;
}

.section-heading {
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 25px;
  margin-bottom: 34px;
}

.section-heading h2 {
  font-size: clamp(39px, 5vw, 58px);
  margin: 12px 0 0;
}

.section-heading > p {
  max-width: 270px;
  font: 13px/1.7 Arial, sans-serif;
  color: var(--muted);
}

.menu-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0 32px;
}

.dish {
  display: grid;
  grid-template-columns: 46px 1fr auto;
  align-items: center;
  gap: 14px;
  padding: 19px 0;
  border-top: 1px solid var(--line);
}

.dish-icon {
  width: 42px;
  height: 42px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #eee5d1;
  font-size: 22px;
}

.dish h3 {
  font: 19px Georgia, serif;
  margin: 0 0 5px;
  color: var(--forest);
}

.dish p {
  margin: 0;
  color: var(--muted);
  font: 11px/1.5 Arial, sans-serif;
}

.dish > b {
  font: bold 13px Arial, sans-serif;
  color: var(--terra);
}

.people-section {
  background: #ece8dc;
}

.people-grid {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 18px;
}

.person {
  text-align: center;
}

.portrait {
  height: 150px;
  display: grid;
  place-items: center;
  overflow: hidden;
  background: #d8bd9c;
  position: relative;
}

.portrait:before {
  content: "";
  position: absolute;
  width: 93px;
  height: 93px;
  border-radius: 50%;
  background: #edcfaa;
  top: 24px;
}

.portrait span {
  z-index: 1;
  font-size: 70px;
  margin-top: 23px;
}

.p2 {
  background: #bfcaa7;
}

.p3 {
  background: #d7b8ab;
}

.p4 {
  background: #c4cbb4;
}

.p5 {
  background: #e2cba0;
}

.p6 {
  background: #bec8c0;
}

.person h3 {
  margin: 13px 0 4px;
  font: 18px Georgia, serif;
  color: var(--forest);
}

.person p {
  margin: 0;
  font: 10px Arial, sans-serif;
  color: var(--muted);
}

.contact-section {
  padding: 78px 10%;
  background: var(--forest);
  color: #fff8e8;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
}

.contact-section .eyebrow {
  color: #e4ae78;
}

.contact-section h2 {
  color: #fff8e8;
}

.contact-section h2 em {
  color: #e5a572;
}

.contact-card {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px 24px;
  align-content: center;
}

.contact-card p {
  font: 13px/1.8 Arial, sans-serif;
  color: #e0e6d9;
}

.contact-card b {
  font-size: 9px;
  letter-spacing: .14em;
  color: #e9bd83;
}

.contact-card a:not(.button) {
  color: #f3d59f;
}

.button-light {
  display: inline-block;
  background: #f3e8ce;
  color: var(--forest);
  width: max-content;
}

.button-light span {
  color: var(--terra);
}

footer {
  min-height: 82px;
  padding: 18px 7%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  color: #6d7468;
  font: 11px Arial, sans-serif;
}

.footer-brand {
  font: 16px Georgia, serif;
}

footer > a:last-child {
  text-decoration: none;
}

@media (max-width: 850px) {
  .site-header {
    padding: 15px 5%;
    height: auto;
    flex-wrap: wrap;
  }

  .site-header nav {
    order: 3;
    width: 100%;
    justify-content: space-between;
    gap: 10px;
    padding: 8px 0;
  }

  .site-header nav a {
    font-size: 11px;
  }

  .hero {
    padding: 55px 7%;
    gap: 5%;
  }

  .hero-art {
    height: 350px;
  }

  .people-grid {
    grid-template-columns: repeat(3, 1fr);
    row-gap: 26px;
  }

  .section-pad {
    padding: 65px 7%;
  }

  .contact-section {
    padding: 65px 7%;
  }
}

@media (max-width: 600px) {
  .brand {
    font-size: 16px;
  }

  .header-cta {
    padding: 11px;
  }

  .hero {
    grid-template-columns: 1fr;
  }

  .hero-art {
    height: 300px;
  }

  .hero-copy h1 {
    font-size: 52px;
  }

  .section-heading {
    align-items: start;
    flex-direction: column;
    gap: 8px;
  }

  .menu-grid {
    grid-template-columns: 1fr;
  }

  .people-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 22px 14px;
  }

  .portrait {
    height: 140px;
  }

  .contact-section {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .contact-card {
    grid-template-columns: 1fr 1fr;
  }

  .contact-card .button {
    grid-column: 1 / -1;
  }

  footer {
    flex-wrap: wrap;
    padding: 18px 5%;
  }

  footer > span {
    order: 3;
    width: 100%;
  }
}

~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-09 200953.png>)

![alt text](<Screenshot 2026-12-09 201018.png>)

![alt text](<Screenshot 2026-12-09 201040.png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
