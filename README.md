# Perry-dairy.website
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Perry Dairy | पेरी डेरी</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

header {
    background: #1e90ff;
    color: white;
    padding: 15px;
    text-align: center;
}

nav {
    background: #ffffff;
    text-align: center;
    padding: 10px;
}

nav a {
    margin: 15px;
    text-decoration: none;
    color: #1e90ff;
    font-weight: bold;
}

.hero {
    background: url('https://images.unsplash.com/photo-1582719478250-c89cae4dc85b') no-repeat center center/cover;
    color: white;
    text-align: center;
    padding: 100px 20px;
}

.hero h1 {
    font-size: 40px;
}

.btn {
    display: inline-block;
    padding: 10px 20px;
    background: white;
    color: #1e90ff;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;
    margin-top: 20px;
}

.section {
    padding: 50px 20px;
    text-align: center;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
    padding: 20px;
}

.product-card {
    border: 1px solid #ddd;
    padding: 20px;
    border-radius: 10px;
    background: #f9f9f9;
}

footer {
    background: #1e90ff;
    color: white;
    text-align: center;
    padding: 15px;
}

.contact-form input, .contact-form textarea {
    width: 80%;
    padding: 10px;
    margin: 10px 0;
}

.contact-form button {
    padding: 10px 20px;
    background: #1e90ff;
    color: white;
    border: none;
    border-radius: 5px;
}
</style>
</head>

<body>

<header>
    <h2>Perry Dairy (पेरी डेरी)</h2>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#products">Products</a>
    <a href="#contact">Contact</a>
</nav>

<section class="hero" id="home">
    <h1>Fresh & Pure Dairy Products Every Day</h1>
    <p>ताजा र गुणस्तरीय दुग्धजन्य उत्पादनहरू</p>
    <a href="tel:+9779851047054" class="btn">Call Now</a>
</section>

<section class="section" id="about">
    <h2>About Us</h2>
    <p>Perry Dairy is located at Saras Marg, Ward No. 29, Kathmandu.  
    We provide fresh, hygienic, and high-quality dairy products daily.  
    ग्राहक सन्तुष्टि हाम्रो पहिलो प्राथमिकता हो।</p>
</section>

<section class="section" id="products">
    <h2>Our Products</h2>
    <div class="products">
        <div class="product-card">Fresh Milk</div>
        <div class="product-card">Curd (Dahi)</div>
        <div class="product-card">Paneer</div>
        <div class="product-card">Butter</div>
        <div class="product-card">Ghee</div>
        <div class="product-card">Cheese</div>
        <div class="product-card">Lassi</div>
        <div class="product-card">Yogurt</div>
    </div>
</section>

<section class="section" id="contact">
    <h2>Contact Us</h2>
    <p>📍 Saras Marg, Ward 29, Kathmandu</p>
    <p>📞 +977 985 104 70 54</p>

    <div class="contact-form">
        <input type="text" placeholder="Your Name"><br>
        <input type="text" placeholder="Phone Number"><br>
        <textarea rows="4" placeholder="Your Message"></textarea><br>
        <button>Send Message</button>
    </div>
</section>

<footer>
    © 2026 Perry Dairy | All Rights Reserved
</footer>
<a href="https://wa.me/9779851047054" 
   style="position:fixed;bottom:20px;right:20px;
   background:#25D366;color:white;
   padding:15px 18px;border-radius:50%;
   text-decoration:none;font-size:20px;">
   💬
</a>
<iframe 
src="https://www.google.com/maps?q=Saras+Marg+Kathmandu&output=embed"
width="100%" height="300" style="border:0;" 
allowfullscreen="" loading="lazy">
</iframe>
</body>
</html>
