<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pure & Golden Jaggery Factory</title>
    <style>
        /* Modern & Warm Color Palette */
        :root {
            --primary: #8B4513; /* Rich Molasses Brown */
            --accent: #FFB300;  /* Golden Jaggery Yellow */
            --bg-light: #FFFDF6; /* Soft Cream */
            --text-dark: #3E2723; /* Dark Earthy Brown */
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
        }

        /* Header & Navigation */
        header {
            background-color: white;
            padding: 20px 10%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary);
        }

        .logo span {
            color: var(--accent);
        }

        nav a {
            text-decoration: none;
            color: var(--text-dark);
            margin-left: 20px;
            font-weight: 600;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('hero-jaggery.jpg') no-repeat center center/cover;
            height: 70vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.6);
        }

        .hero p {
            font-size: 20px;
            max-width: 600px;
            margin-bottom: 30px;
        }

        .btn {
            background-color: var(--accent);
            color: var(--text-dark);
            padding: 12px 30px;
            text-decoration: none;
            font-weight: bold;
            border-radius: 30px;
            box-shadow: 0 4px 15px rgba(255, 179, 0, 0.4);
            transition: transform 0.3s, background-color 0.3s;
        }

        .btn:hover {
            transform: translateY(-3px);
            background-color: #FFA000;
        }

        /* Content Sections */
        section {
            padding: 80px 10%;
        }

        .section-title {
            text-align: center;
            font-size: 36px;
            margin-bottom: 40px;
            color: var(--primary);
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background-color: var(--accent);
            margin: 10px auto 0;
            border-radius: 2px;
        }

        /* About Section */
        .about-container {
            display: flex;
            align-items: center;
            gap: 50px;
        }

        .about-text {
            flex: 1;
        }

        .about-img {
            flex: 1;
            width: 100%;
            border-radius: 15px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }

        /* Products/Gallery Section */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .product-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        .product-img {
            width: 100%;
            height: 220px;
            object-fit: cover;
            background-color: #ddd; /* Placeholder color */
        }

        .product-info {
            padding: 20px;
        }

        .product-info h3 {
            color: var(--primary);
            margin-bottom: 10px;
        }

        /* Contact Section */
        .contact {
            background-color: #EFEBE9;
            text-align: center;
        }

        .contact-info {
            margin-top: 30px;
            font-size: 18px;
        }

        /* Footer */
        footer {
            background-color: var(--primary);
            color: white;
            text-align: center;
            padding: 20px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">Golden<span>Delight</span></div>
        <nav>
            <a href="#home">Home</a>
            <a href="#about">Our Story</a>
            <a href="#products">Our Jaggery</a>
            <a href="#contact">Contact Us</a>
        </nav>
    </header>

    <section id="home" class="hero">
        <h1>100% Organic & Traditional Jaggery</h1>
        <p>From the heart of our sugarcane fields directly to your kitchen. Pure, chemical-free, and packed with natural goodness.</p>
        <a href="#products" class="btn">Explore Products</a>
    </section>

    <section id="about">
        <h2 class="section-title">Our Story & Process</h2>
        <div class="about-container">
            <div class="about-text">
                <p>Welcome to <strong>[Your Factory Name]</strong>! For generations, we have perfected the art of traditional jaggery making. We source the finest, juicy sugarcanes to create completely unrefined, chemical-free golden jaggery.</p>
                <br>
                <p>Our process retains all the natural vitamins and minerals, ensuring that you get a healthy, delicious alternative to white sugar. Taste the tradition in every single bite!</p>
            </div>
            <img class="about-img" src="factory-photo.jpg" alt="Our Traditional Jaggery Making Process">
        </div>
    </section>

    <section id="products">
        <h2 class="section-title">Our Premium Products</h2>
        <div class="product-grid">
            
            <div class="product-card">
                <img class="product-img" src="jaggery-blocks.jpg" alt="Solid Jaggery Blocks">
                <div class="product-info">
                    <h3>Solid Jaggery Blocks</h3>
                    <p>Traditional, rich blocks perfect for authentic cooking, sweets, and daily consumption.</p>
                </div>
            </div>

            <div class="product-card">
                <img class="product-img" src="jaggery-powder.jpg" alt="Organic Jaggery Powder">
                <div class="product-info">
                    <h3>Organic Jaggery Powder</h3>
                    <p>Finely crushed and easy to dissolve. The perfect healthy sweetener for your daily tea and coffee!</p>
                </div>
            </div>

            <div class="product-card">
                <img class="product-img" src="liquid-jaggery.jpg" alt="Liquid Jaggery / Kakvi">
                <div class="product-info">
                    <h3>Liquid Jaggery (Kakvi)</h3>
                    <p>Pure, golden syrup. Absolutely delicious poured over pancakes, rotis, or ice cream.</p>
                </div>
            </div>

        </div>
    </section>

    <section id="contact" class="contact">
        <h2 class="section-title">Get In Touch</h2>
        <p>Want to place a bulk order or visit our factory? Reach out to us today!</p>
        <div class="contact-info">
            <p>📍 <strong>Factory Address:</strong> [Insert your actual address here]</p>
            <p>📞 <strong>Phone:</strong> +91 XXXXX XXXXX</p>
            <p>✉️ <strong>Email:</strong> info@yourjaggeryfactory.com</p>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 [Your Factory Name]. Crafted with love & sweetness.</p>
    </footer>

</body>
</html>
