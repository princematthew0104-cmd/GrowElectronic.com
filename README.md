
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grow Electronic Inc.</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        * { margin:0; padding:0; box-sizing:border-box; }
        body { font-family:'Poppins', sans-serif; background:#f4f7fb; color:#1e293b; }
        header { background:#0f172a; color:white; padding:20px 40px; display:flex; justify-content:space-between; align-items:center; }
        header img { height:60px; }
        nav a { color:white; margin:0 15px; text-decoration:none; font-weight:500; }
        nav a:hover { color:#22c55e; }
        .hero { background:linear-gradient(120deg,#16a34a,#22c55e); color:white; text-align:center; padding:100px 20px; }
        .hero h1 { font-size:48px; margin-bottom:20px; }
        .hero p { font-size:18px; margin-bottom:30px; }
        .btn { background:#0f172a; color:white; padding:14px 30px; border-radius:30px; text-decoration:none; font-weight:600; }
        .section { padding:80px 20px; max-width:1100px; margin:auto; }
        .section h2 { text-align:center; margin-bottom:40px; font-size:32px; }
        .grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:25px; }
        .card { background:white; padding:30px; border-radius:20px; box-shadow:0 10px 25px rgba(0,0,0,0.08); text-align:center; }
        .card img { max-width:220px; margin-bottom:20px; }
        .pricing { background:#e2fbe8; }
        .price-box { background:white; padding:40px; border-radius:20px; text-align:center; box-shadow:0 10px 25px rgba(0,0,0,0.1); }
        .price { font-size:36px; font-weight:700; color:#16a34a; margin:20px 0; }
        form { display:flex; flex-direction:column; gap:15px; max-width:500px; margin:auto; }
        input, textarea { padding:12px; border-radius:10px; border:1px solid #ccc; font-family:'Poppins'; }
        button { padding:12px; border:none; border-radius:25px; background:#16a34a; color:white; font-weight:600; cursor:pointer; }
        button:hover { background:#15803d; }
        footer { background:#0f172a; color:white; text-align:center; padding:30px; margin-top:50px; }
    </style>
</head>
<body>

<header>
    <img src="logo.png" alt="Grow Electronic Logo">
    <nav>
        <a href="#about">About</a>
        <a href="#features">Features</a>
        <a href="#pricing">Pricing</a>
        <a href="#team">Team</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero">
    <h1>Kuryentipid Smart Power Strip</h1>
    <p>Save Energy. Save Money. Protect Your Home.</p>
    <a href="#pricing" class="btn">Order Now</a>
</section>

<section id="about" class="section">
    <h2>About Grow Electronic Inc.</h2>
    <p style="text-align:center; max-width:800px; margin:auto;">Grow Electronic Inc. is a purpose-driven electronics company promoting energy efficiency, safety, and sustainability. We create innovative electrical solutions designed for Filipino households, students, schools, and small businesses.</p>
</section>

<section id="features" class="section">
    <h2>Product Features</h2>
    <div class="grid">
        <div class="card">
            <img src="product.png" alt="Product Image">
            <h3>Auto Cut-Off</h3>
            <p>Automatically turns off unused devices to prevent energy waste.</p>
        </div>
        <div class="card">
            <h3>Timer Settings</h3>
            <p>30 minutes, 1 hour, and 2 hour timer options for smart control.</p>
        </div>
        <div class="card">
            <h3>Overheat Protection</h3>
            <p>Prevents overheating and protects appliances from damage.</p>
        </div>
        <div class="card">
            <h3>Surge Protection</h3>
            <p>Guards devices against voltage spikes and power surges.</p>
        </div>
    </div>
</section>

<section id="pricing" class="section pricing">
    <h2>Affordable Pricing</h2>
    <div class="price-box">
        <p>Energy-saving technology at a budget-friendly price</p>
        <div class="price">₱400 – ₱600</div>
        <a href="#contact" class="btn">Inquire Now</a>
    </div>
</section>

<section id="team" class="section">
    <h2>Our Team</h2>
    <div class="grid">
        <div class="card"><h3>Prince Matthew L. Jakosalem</h3></div>
        <div class="card"><h3>Derick John D. Sanchez</h3></div>
        <div class="card"><h3>Rex Andrew Tacliad</h3></div>
        <div class="card"><h3>Justin Oxina</h3></div>
        <div class="card"><h3>John Dave Sioco</h3></div>
    </div>
</section>

<section id="contact" class="section">
    <h2>Contact Us</h2>
    <form>
        <input type="text" placeholder="Full Name" required>
        <input type="email" placeholder="Email Address" required>
        <textarea rows="4" placeholder="Your Message"></textarea>
        <button type="submit">Send Inquiry</button>
    </form>
</section>

<footer>
    <p>© 2026 Grow Electronic Inc. | Powering a Greener Future</p>
</footer>

</body>
</html>

Pwede mo ba to gawan ng website pre
