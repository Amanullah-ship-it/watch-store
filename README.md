watch-store/
├── index.html      ← Home Page
├── products.html   ← Products Page
├── about.html      ← About Page
├── contact.html    ← Contact Page
├── css/
│   └── style.css   ← Stylesheet
├── images/
│   └── (your watch images here)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Timeless Watches</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <header>
    <nav>
      <div class="logo">Timeless Watches</div>
      <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="products.html">Products</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="contact.html">Contact</a></li>
      </ul>
    </nav>
  </header>

  <section class="hero">
    <div class="hero-text">
      <h1>Timeless Elegance</h1>
      <p>Premium Watches for Every Style</p>
      <a href="products.html" class="btn">Shop Now</a>
    </div>
  </section>

  <section class="featured-products">
    <h2>Featured Watches</h2>
    <div class="products-container">
      <div class="product-card">
        <img src="images/watch1.jpg" alt="Classic Leather Watch">
        <h3>Classic Leather Watch</h3>
        <p>Rs. 5,500</p>
        <a href="contact.html" class="btn">Order Now</a>
      </div>
      <div class="product-card">
        <img src="images/watch2.jpg" alt="Sport Chronograph">
        <h3>Sport Chronograph</h3>
        <p>Rs. 7,200</p>
        <a href="contact.html" class="btn">Order Now</a>
      </div>
      <div class="product-card">
        <img src="images/watch3.jpg" alt="Elegant Gold Edition">
        <h3>Elegant Gold Edition</h3>
        <p>Rs. 9,800</p>
        <a href="contact.html" class="btn">Order Now</a>
      </div>
    </div>
  </section>

  <footer>
    <p>&copy; 2025 Timeless Watches. All rights reserved.</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Products - Timeless Watches</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <header>
    <nav>
      <div class="logo">Timeless Watches</div>
      <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="products.html">Products</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="contact.html">Contact</a></li>
      </ul>
    </nav>
  </header>

  <section class="products-page">
    <h1>Our Collection</h1>
    <div class="products-container">
      <!-- Repeat product cards -->
      <div class="product-card">
        <img src="images/watch1.jpg" alt="Classic Leather Watch">
        <h3>Classic Leather Watch</h3>
        <p>Rs. 5,500</p>
        <a href="contact.html" class="btn">Order Now</a>
      </div>
      <div class="product-card">
        <img src="images/watch2.jpg" alt="Sport Chronograph">
        <h3>Sport Chronograph</h3>
        <p>Rs. 7,200</p>
        <a href="contact.html" class="btn">Order Now</a>
      </div>
      <div class="product-card">
        <img src="images/watch3.jpg" alt="Elegant Gold Edition">
        <h3>Elegant Gold Edition</h3>
        <p>Rs. 9,800</p>
        <a href="contact.html" class="btn">Order Now</a>
      </div>
    </div>
  </section>

  <footer>
    <p>&copy; 2025 Timeless Watches. All rights reserved.</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>About Us - Timeless Watches</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <header>
    <nav>
      <div class="logo">Timeless Watches</div>
      <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="products.html">Products</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="contact.html">Contact</a></li>
      </ul>
    </nav>
  </header>

  <section class="about-page">
    <h1>About Us</h1>
    <p>At <strong>Timeless Watches</strong>, we believe every moment deserves a touch of elegance. Since 2025, we’ve been offering premium-quality watches at fair prices. Every watch is hand-picked for craftsmanship, design, and reliability.</p>
    <img src="images/about.jpg" alt="Our Store">
  </section>

  <footer>
    <p>&copy; 2025 Timeless Watches. All rights reserved.</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact - Timeless Watches</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <header>
    <nav>
      <div class="logo">Timeless Watches</div>
      <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="products.html">Products</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="contact.html">Contact</a></li>
      </ul>
    </nav>
  </header>

  <section class="contact-page">
    <h1>Place Your Order</h1>
    <p>Fill out the form below or order via WhatsApp.</p>

    <form action="https://formsubmit.co/your-email@example.com" method="POST">
      <input type="text" name="name" placeholder="Full Name" required>
      <input type="text" name="product" placeholder="Product Name" required>
      <input type="text" name="address" placeholder="Delivery Address" required>
      <input type="email" name="email" placeholder="Email" required>
      <input type="tel" name="phone" placeholder="Phone Number" required>
      <button type="submit" class="btn">Submit Order</button>
    </form>

    <a href="https://wa.me/1234567890?text=Hi!%20I%20want%20to%20order%20a%20watch" class="btn wa-btn">Order via WhatsApp</a>
  </section>

  <footer>
    <p>&copy; 2025 Timeless Watches. All rights reserved.</p>
  </footer>
</body>
</html>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Open Sans', sans-serif;
}

body {
  line-height: 1.6;
  color: #333;
}

header {
  background: #000;
  color: #fff;
  padding: 15px 0;
}

nav {
  display: flex;
  justify-content: space-between;
  width: 90%;
  margin: auto;
  align-items: center;
}

nav .logo {
  font-size: 1.5rem;
  font-weight: bold;
}

nav ul {
  list-style: none;
  display: flex;
  gap: 20px;
}

nav ul li a {
  color: #fff;
  text-decoration: none;
  font-weight: bold;
}

.hero {
  background: url('../images/hero.jpg') no-repeat center center/cover;
  height: 80vh;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  text-align: center;
}

.hero .btn {
  display: inline-block;
  margin-top: 20px;
  padding: 10px 25px;
  background: #ffd700;
  color: #000;
  text-decoration: none;
  font-weight: bold;
  border-radius: 5px;
}

.featured-products, .products-page, .about-page, .contact-page {
  padding: 50px 10%;
  text-align: center;
}

.products-container {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 30px;
  margin-top: 30px;
}

.product-card {
  border: 1px solid #ddd;
  border-radius: 5px;
  padding: 15px;
  width: 250px;
  text-align: center;
}

.product-card img {
  width: 100%;
  border-radius: 5px;
}

.product-card .btn {
  margin-top: 10px;
  display: inline-block;
  padding: 8px 20px;
  background: #000;
  color: #fff;
  text-decoration: none;
  border-radius: 5px;
}

form {
  display: flex;
  flex-direction: column;
  gap: 15px;
  max-width: 400px;
  margin: 20px auto;
}

form input {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

form button {
  padding: 10px;
  border: none;
  background: #000;
  color: #fff;
  font-weight: bold;
  cursor: pointer;
  border-radius: 5px;
}

.wa-btn {
  display: inline-block;
  margin-top: 15px;
  background: #25D366;
  color: #fff;
}

footer {
  background: #000;
  color: #fff;
  padding: 20px 0;
  text-align: center;
}
