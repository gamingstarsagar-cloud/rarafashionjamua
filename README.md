<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rara Fashion Sports - Premium Sports & Fashion Store | Giridih</title>
    <meta name="description" content="Rara Fashion Sports in Jamua, Giridih - Your one-stop shop for premium sports wear, fashion apparel, fitness equipment & accessories. Rated 4.5⭐ | Call/WhatsApp Now!">
    <meta name="keywords" content="Rara Fashion Sports, Giridih, Jamua, sports wear, fashion store, fitness equipment">
    <meta name="author" content="Rara Fashion Sports">
    
    <!-- Open Graph Meta Tags -->
    <meta property="og:title" content="Rara Fashion Sports - Jamua, Giridih">
    <meta property="og:description" content="Premium Sports & Fashion Store in Giridih">
    <meta property="og:type" content="business">
    <meta property="og:url" content="https://rarafashionsports.com">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --secondary-gradient: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --dark-bg: #0a0a0a;
            --glass-bg: rgba(255, 255, 255, 0.1);
            --glass-border: rgba(255, 255, 255, 0.2);
            --text-primary: #ffffff;
            --text-secondary: #b0b0b0;
            --accent-gold: #ffd700;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text-primary);
            background: var(--dark-bg);
            overflow-x: hidden;
        }

        /* Header */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            background: var(--glass-bg);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--glass-border);
            transition: all 0.3s ease;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: var(--text-primary);
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent-gold);
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
        }

        .btn {
            padding: 0.8rem 1.5rem;
            border: none;
            border-radius: 50px;
            font-weight: 600;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            transition: all 0.3s ease;
            cursor: pointer;
            font-size: 0.9rem;
        }

        .btn-primary {
            background: var(--primary-gradient);
            color: white;
            box-shadow: 0 8px 32px rgba(102, 126, 234, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 40px rgba(102, 126, 234, 0.4);
        }

        .btn-secondary {
            background: transparent;
            color: var(--text-primary);
            border: 2px solid var(--glass-border);
        }

        .btn-secondary:hover {
            background: var(--glass-bg);
            border-color: var(--accent-gold);
        }

        .mobile-menu {
            display: none;
            flex-direction: column;
            cursor: pointer;
        }

        .mobile-menu span {
            width: 25px;
            height: 3px;
            background: var(--text-primary);
            margin: 3px 0;
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 800"><rect fill="%230a0a0a" width="1200" height="800"/><path fill="%23667eea" opacity="0.3" d="M0 400Q300 200 600 400T1200 400V800H0z"/><circle fill="%23f5576c" opacity="0.2" cx="400" cy="300" r="150"/><circle fill="%23ffd700" opacity="0.1" cx="900" cy="500" r="100"/></svg>');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
        }

        .hero-content {
            max-width: 800px;
            padding: 0 2rem;
            animation: fadeInUp 1s ease;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 5vw, 4rem);
            margin-bottom: 1rem;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            color: var(--text-secondary);
        }

        .hero-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
            justify-content: center;
        }

        /* Sections */
        section {
            padding: 100px 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 3rem;
            margin-bottom: 3rem;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        /* About Section */
        .about {
            background: var(--glass-bg);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            margin: 2rem;
            padding: 3rem;
            border: 1px solid var(--glass-border);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }

        .about-text h3 {
            font-size: 1.8rem;
            margin-bottom: 1rem;
            color: var(--accent-gold);
        }

        .business-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 2rem;
        }

        .info-card {
            background: var(--glass-bg);
            padding: 1.5rem;
            border-radius: 15px;
            border: 1px solid var(--glass-border);
            transition: all 0.3s ease;
        }

        .info-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        /* Services Section */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: var(--glass-bg);
            backdrop-filter: blur(10px);
            padding: 2rem;
            border-radius: 20px;
            border: 1px solid var(--glass-border);
            transition: all 0.4s ease;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: var(--primary-gradient);
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        .service-card:hover::before {
            transform: scaleX(1);
        }

        .service-card:hover {
            transform: translateY(-10px) scale(1.02);
            box-shadow: 0 25px 50px rgba(0,0,0,0.4);
        }

        .service-icon {
            width: 60px;
            height: 60px;
            background: var(--primary-gradient);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }

        /* Gallery */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }

        .gallery-item {
            height: 250px;
            background: var(--primary-gradient);
            border-radius: 15px;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
        }

        .gallery-item::after {
            content: '👀';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 2rem;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .gallery-item:hover {
            transform: scale(1.05);
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .gallery-item:hover::after {
            opacity: 1;
        }

        /* Contact Section */
        .contact {
            background: var(--glass-bg);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            margin: 2rem;
            padding: 3rem;
            border: 1px solid var(--glass-border);
        }

        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        }

        .map-container {
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        /* Footer */
        footer {
            background: var(--dark-bg);
            padding: 3rem 5% 1rem;
            text-align: center;
            border-top: 1px solid var(--glass-border);
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .social-links a {
            width: 50px;
            height: 50px;
            background: var(--glass-bg);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-primary);
            transition: all 0.3s ease;
        }

        .social-links a:hover {
            background: var(--primary-gradient);
            transform: translateY(-3px);
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .mobile-menu {
                display: flex;
            }

            .cta-buttons {
                display: none;
            }

            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }

            .about-content,
            .contact-grid {
                grid-template-columns: 1fr;
                gap: 2rem;
            }

            section {
                padding: 60px 5%;
            }

            .section-title {
                font-size: 2rem;
            }
        }

        @media (max-width: 480px) {
            nav {
                padding: 1rem 3%;
            }

            .hero h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <div class="logo">Rara Fashion Sports</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#gallery">Gallery</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="cta-buttons">
                <a href="tel:+919431111111" class="btn btn-primary">📞 Call Now</a>
                <a href="https://wa.me/919431111111" class="btn btn-secondary">💬 WhatsApp</a>
            </div>
            <div class="mobile-menu">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Rara Fashion Sports</h1>
            <p>Premium Sports Wear & Fashion Store in Jamua, Giridih<br><strong>4.5⭐ Rated | 10+ Years Experience</strong></p>
            <div class="hero-buttons">
                <a href="tel:+919431111111" class="btn btn-primary">📞 Call Now</a>
                <a href="https://wa.me/919431111111" class="btn btn-primary">💬 WhatsApp</a>
                <a href="#contact" class="btn btn-secondary">📍 Get Location</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="fade-in">
        <h2 class="section-title">About Rara Fashion Sports</h2>
        <div class="about">
            <div class="about-content">
                <div class="about-text">
                    <h3>🏆 Your Trusted Sports & Fashion Destination</h3>
                    <p>Rara Fashion Sports is a premier destination for sports enthusiasts and fashion lovers in Giridih. Established in Jamua, we offer the finest collection of sports wear, fitness equipment, and trendy fashion apparel for all ages.</p>
                    <p>With over 10 years of experience and 4.5⭐ customer rating, we pride ourselves on quality products, excellent service, and competitive prices. Whether you're a professional athlete or casual fitness enthusiast, we've got you covered!</p>
                </div>
                <div class="business-info">
                    <div class="info-card">
                        <h4>📍 Address</h4>
                        <p>Main Road, Jamua<br>Giridih, Jharkhand 825412</p>
                    </div>
                    <div class="info-card">
                        <h4>📞 Phone</h4>
                        <p><strong>+91 94311 11111</strong></p>
                    </div>
                    <div class="info-card">
                        <h4>🕒 Hours</h4>
                        <p>Mon-Sat: 9AM - 9PM<br>Sunday: 10AM - 8PM</p>
                    </div>
                    <div class="info-card">
                        <h4>⭐ Rating</h4>
                        <p><strong>4.5⭐</strong> (500+ Reviews)</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="fade-in">
        <h2 class="section-title">Our Products & Services</h2>
        <div class="services-grid">
            <div class="service-card">
                <div class="service-icon">👟</div>
                <h3>Sports Footwear</h3>
                <p>Premium running shoes, football boots, basketball shoes, gym trainers from top brands.</p>
            </div>
            <div class="service-card">
                <div class="service-icon">👕</div>
                <h3>Sports Apparel</h3>
                <p>T-Shirts, track pants, jerseys, hoodies, gym wear for men, women & kids.</p>
            </div>
            <div class="service-card">
                <div class="service-icon">🏋️</div>
                <h3>Fitness Equipment</h3>
                <p>Protein supplements, resistance bands, yoga mats, dumbbells & home gym essentials.</p>
            </div>
            <div class="service-card">
                <div class="service-icon">⚽</div>
                <h3>Sports Accessories</h3
