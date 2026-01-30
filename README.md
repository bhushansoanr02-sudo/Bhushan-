<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Strom Agency - Digital Services for Business Growth</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #ffffff 0%, #e0f7ff 50%, #000000 100%);
            color: #333;
            line-height: 1.6;
        }
        header {
            background: linear-gradient(135deg, #007bff, #0056b3);
            color: white;
            padding: 50px 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><defs><pattern id="hologram" patternUnits="userSpaceOnUse" width="20" height="20"><rect width="20" height="20" fill="none"/><circle cx="10" cy="10" r="2" fill="rgba(255,255,255,0.1)"/></pattern></defs><rect width="100" height="100" fill="url(%23hologram)"/></svg>');
            opacity: 0.3;
        }
        header h1 {
            font-size: 3em;
            margin: 0;
            text-shadow: 0 0 10px rgba(255,255,255,0.5);
        }
        header p {
            font-size: 1.2em;
            margin: 10px 0;
        }
        .cta-button {
            background: #007bff;
            color: white;
            padding: 15px 30px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            display: inline-block;
            margin: 10px;
            transition: background 0.3s;
        }
        .cta-button:hover {
            background: #0056b3;
        }
        section {
            padding: 60px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }
        .section-title {
            font-size: 2.5em;
            text-align: center;
            margin-bottom: 40px;
            color: #007bff;
            text-shadow: 0 0 5px rgba(0,123,255,0.3);
        }
        .services, .results {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
        }
        .service, .result {
            background: white;
            border-radius: 10px;
            padding: 20px;
            margin: 10px;
            width: 300px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s;
        }
        .service:hover, .result:hover {
            transform: translateY(-5px);
        }
        .before-after {
            display: flex;
            justify-content: space-between;
            margin: 20px 0;
        }
        .before-after div {
            width: 45%;
            padding: 10px;
            background: #f8f9fa;
            border-radius: 5px;
        }
        .contact {
            background: linear-gradient(135deg, #000000, #333);
            color: white;
            text-align: center;
            padding: 60px 20px;
        }
        .contact a {
            color: #007bff;
            text-decoration: none;
        }
        .contact a:hover {
            text-decoration: underline;
        }
        footer {
            text-align: center;
            padding: 20px;
            background: #007bff;
            color: white;
        }
    </style>
</head>
<body>
    <header>
        <h1>Strom Agency</h1>
        <p>Boost Your Online Presence and Grow Your Business</p>
        <a href="#contact" class="cta-button">Grow Your Business With Us</a>
        <a href="#contact" class="cta-button">Boost Your Online Presence</a>
        <a href="#contact" class="cta-button">Get More Customers Today</a>
    </header>

    <section id="why-choose">
        <h2 class="section-title">Why Choose Strom Agency</h2>
        <p>At Strom Agency, we specialize in driving real, measurable growth for your business. Our expert team uses cutting-edge strategies to enhance your online visibility, attract more customers, and build a strong digital brand. With a focus on results, we ensure your success in the competitive digital landscape.</p>
    </section>

    <section id="services">
        <h2 class="section-title">Our Digital Services</h2>
        <div class="services">
            <div class="service">
                <h3>Google My Business (GMB) Creation</h3>
                <p>Optimize your GMB profile to dominate local search results and attract nearby customers.</p>
            </div>
            <div class="service">
                <h3>Google Map Reviews</h3>
                <p>Generate authentic reviews to boost your credibility and improve your Google Maps ranking.</p>
            </div>
            <div class="service">
                <h3>Instagram Growth Services</h3>
                <p>Increase followers, engagement, and reach with targeted strategies tailored to your brand.</p>
            </div>
            <div class="service">
                <h3>Online Brand Promotion</h3>
                <p>Promote your brand across digital platforms to build awareness and drive conversions.</p>
            </div>
        </div>
    </section>

    <section id="results">
        <h2 class="section-title">Proven Growth Results</h2>
        <div class="results">
            <div class="result">
                <h3>Google Maps Review Growth</h3>
                <div class="before-after">
                    <div>
                        <strong>Before:</strong><br>
                        5 Reviews<br>
                        <img src="placeholder-before.png" alt="Before" style="width:100%; max-width:150px;"> <!-- Replace with actual image -->
                    </div>
                    <div>
                        <strong>After:</strong><br>
                        150 Reviews<br>
                        <img src="placeholder-after.png" alt="After" style="width:100%; max-width:150px;"> <!-- Replace with actual image -->
                    </div>
                </div>
                <p>Real client result: Increased reviews by 3000% in 3 months.</p>
            </div>
            <div class="result">
                <h3>Instagram Follower & Engagement Growth</h3>
                <div class="before-after">
                    <div>
                        <strong>Before:</strong><br>
                        500 Followers<br>
                        10% Engagement<br>
                        <img src="placeholder-before.png" alt="Before" style="width:100%; max-width:150px;"> <!-- Replace with actual image -->
                    </div>
                    <div>
                        <strong>After:</strong><br>
                        10,000 Followers<br>
                        25% Engagement<br>
                        <img src="placeholder-after.png" alt="After" style="width:100%; max-width:150px;"> <!-- Replace with actual image -->
                    </div>
                </div>
                <p>Real client result: 2000% follower increase and doubled engagement in 2 months.</p>
            </div>
        </div>
    </section>

    <section id="support">
        <h2 class="section-title">Fast Support & Reliable Service</h2>
        <p>We pride ourselves on providing fast, reliable support to all our clients. Our team is available to assist you every step of the way, ensuring your digital growth journey is smooth and successful. Contact us today for personalized solutions.</p>
    </section>

    <section id="contact" class="contact">
        <h2>Contact Us</h2>
        <p>Ready to grow your business? Get in touch today!</p>
        <p>Phone: <a href="tel:8830849122">8830849122</a></p>
        <p>Email: <a href="mailto:digistrom52@gmail.com">digistrom52@gmail.com</a></
