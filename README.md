<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Julius Mumo | Land & Engineering Surveyor Portfolio</title>
    <style>
        /* Base Reset & Variables */
        :root {
            --primary-color: #f39c12; /* Surveyor Safety Orange/Yellow */
            --dark-color: #2c3e50;
            --light-color: #f8f9fa;
            --text-color: #333;
            --gray-color: #7f8c8d;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            color: var(--text-color);
            line-height: 1.6;
            background-color: #ffffff;
        }

        /* Navigation */
        header {
            background-color: var(--dark-color);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 1rem 2rem;
        }

        .logo {
            color: #fff;
            font-size: 1.5rem;
            font-weight: bold;
        }

        .logo span {
            color: var(--primary-color);
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 2rem;
        }

        .nav-links a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary-color);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(44, 62, 80, 0.8), rgba(44, 62, 80, 0.9)), 
                        url('https://images.unsplash.com/photo-1541888946425-d81bb19240f5?auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: #fff;
            padding: 0 1rem;
            margin-top: 60px;
        }

        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
        }

        .hero-content p {
            font-size: 1.5rem;
            margin-bottom: 2rem;
            color: #bdc3c7;
        }

        .btn {
            display: inline-block;
            background-color: var(--primary-color);
            color: #fff;
            padding: 0.8rem 2rem;
            text-decoration: none;
            border-radius: 4px;
            font-weight: bold;
            transition: background 0.3s;
        }

        .btn:hover {
            background-color: #e67e22;
        }

        /* Section Global Styling */
        section {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            position: relative;
            color: var(--dark-color);
        }

        .section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 4px;
            background-color: var(--primary-color);
            margin: 10px auto 0;
        }

        /* Services / Expertise */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background-color: var(--light-color);
            padding: 2rem;
            border-radius: 8px;
            border-top: 5px solid var(--primary-color);
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .service-card h3 {
            margin-bottom: 1rem;
            color: var(--dark-color);
        }

        /* Projects Grid */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .project-card {
            background: #fff;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .project-img {
            height: 220px;
            background-color: #ddd;
            background-size: cover;
            background-position: center;
        }

        .project-info {
            padding: 1.5rem;
        }

        .project-info h3 {
            margin-bottom: 0.5rem;
            color: var(--dark-color);
        }

        .project-tag {
            display: inline-block;
            background-color: #e2e8f0;
            padding: 0.2rem 0.6rem;
            border-radius: 4px;
            font-size: 0.8rem;
            margin-bottom: 1rem;
        }

        /* Toolkit & Software Section */
        .toolkit-section {
            background-color: var(--light-color);
            max-width: 100%;
            padding: 5rem 2rem;
        }

        .toolkit-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
        }

        .toolkit-box h3 {
            margin-bottom: 1.5rem;
            color: var(--dark-color);
        }

        .toolkit-list {
            list-style: none;
        }

        .toolkit-list li {
            padding: 0.5rem 0;
            border-bottom: 1px solid #ddd;
            display: flex;
            justify-content: space-between;
        }

        /* Contact Section */
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        }

        .contact-info h3 {
            margin-bottom: 1rem;
        }

        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 0.8rem;
            margin-bottom: 1rem;
            border: 1px solid #ccc;
            border-radius: 4px;
        }

        /* Footer */
        footer {
            background-color: var(--dark-color);
            color: #fff;
            text-align: center;
            padding: 2rem;
            margin-top: 3rem;
        }

        /* Responsive Breakpoints */
        @media (max-width: 768px) {
            .nav-links { display: none; }
            .hero-content h1 { font-size: 2.5rem; }
            .toolkit-container, .contact-container { grid-template-columns: 1fr; gap: 2rem; }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <header>
        <div class="nav-container">
            <div class="logo">Julius<span>Mumo</span></div>
            <ul class="nav-links">
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#toolkit">Tools</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <h1>Julius Mumo</h1>
            <p>Professional Land & Engineering Surveyor</p>
            <a href="#projects" class="btn">View My Work</a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about">
        <h2 class="section-title">About Me</h2>
        <p style="text-align: center; max-width: 800px; margin: 0 auto; font-size: 1.1rem; color: var(--gray-color);">
            With over 5 years of field and office experience, I specialize in precision engineering surveys,topographical surveys, sectional property, cadastral surveys, boundary re-establishment, and high-accuracy construction layouts and setting outs. Licensed Professional Surveyor (PLS) dedicated to delivering millimeter-accurate spatial data for infrastructure, commercial, and residential developments.
        </p>
    </section>

    <!-- Services Section -->
    <section id="services">
        <h2 class="section-title">Core Expertise</h2>
        <div class="services-grid">
            <div class="service-card">
                <h3>Engineering & Construction Layout</h3>
                <p>High-precision staking for roads, high-rise buildings, utilities, and major infrastructure installations.</p>
            </div>
            <div class="service-card">
                <h3>Topographic Surveys</h3>
                <p>Detailed digital terrain modeling (DTM) and features mapping for architects, engineers, and city planners.</p>
            </div>
            <div class="service-card">
                <h3>Boundary & Cadastral</h3>
                <p>Legal boundary re-establishment, subdivision design, title surveys, and easement identification.</p>
            </div>
            <div class="service-card">
                <h3>UAV Drone Mapping</h3>
                <p>Aerial photogrammetry, volumetric calculations, and orthomosaic generation for large-scale sites.</p>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <h2 class="section-title">Featured Projects</h2>
        <div class="projects-grid">
            <!-- Project 1 -->
            <div class="project-card">
                <!-- Replace with your project image URL -->
                <div class="project-img" style="background-image: url('https://images.unsplash.com/photo-1581094288338-2314dddb7ece?auto=format&fit=crop&w=600&q=80')"></div>
                <div class="project-info">
                    <span class="project-tag">Infrastructure</span>
                    <h3>Metro Highway Extension Layout</h3>
                    <p>Lead surveyor responsible for establishing the primary control network and executing structural alignment staking across a 12km highway expanse.</p>
                </div>
            </div>
            <!-- Project 2 -->
            <div class="project-card">
                <div class="project-img" style="background-image: url('https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&w=600&q=80')"></div>
                <div class="project-info">
                    <span class="project-tag">Commercial</span>
                    <h3>Apex Tower Construction Control</h3>
                    <p>Provided high-rise vertical alignment monitoring and concrete slab monitoring using 3D laser scanning tech to ensure strict compliance to structural tolerances.</p>
                </div>
            </div>
            <!-- Project 3 -->
            <div class="project-card">
                <div class="project-img" style="background-image: url('https://images.unsplash.com/photo-1508514177221-188b1cf16e9d?auto=format&fit=crop&w=600&q=80')"></div>
                <div class="project-info">
                    <span class="project-tag">UAV Mapping</span>
                    <h3>Volumetric Survey: Quarry Site</h3>
                    <p>Executed regular autonomous drone flights to monitor stockpile variations, producing accurate 3D meshes and volume calculation reports monthly.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Toolkit & Equipment Section -->
    <div class="toolkit-section" id="toolkit">
        <h2 class="section-title">Instruments & Software</h2>
        <div class="toolkit-container">
            <div class="toolkit-box">
                <h3>Field Hardware</h3>
                <ul class="toolkit-list">
                    <li><span>Leica TS16 Robotic, South, Stonex, Total Station</span> <span>High Precision</span></li>
                    <li><span>Trimble R12i GNSS Receiver</span> <span>RTK / Network</span></li>
                    <li><span>DJI Matrice 300 RTK (UAV)</span> <span>Photogrammetry</span></li>
                    <li><span>FARO Focus Premium Laser Scanner</span> <span>3D Scanning</span></li>
                    <li><span>Hi Target V500 GNSS RTK</span> <span>High precision Data collection and delivery</span><li>
                </ul>
            </div>
            <div class="toolkit-box">
                <h3>Office & Processing Software</h3>
                <ul class="toolkit-list">
                    <li><span>Autodesk AutoCAD Civil 3D</span> <span>Advanced Drafting</span></li>
                    <li><span>ARC GIS PRO</span> <span>Data Processing</span></li>
                    <li><span>Pix4Dmapper / DJI Terra</span> <span>Drone Processing</span></li>
                    <li><span>Leica Infinity</span> <span>Network Adjustment</span></li>
                </ul>
            </div>
        </div>
    </div>

    <!-- Contact Section -->
    <section id="contact">
        <h2 class="section-title">Get In Touch</h2>
        <div class="contact-container">
            <div class="contact-info">
                <h3>Let's collaborate on your next project.</h3>
                <p style="margin-bottom: 1.5rem; color: var(--gray-color);">Available for freelance consulting, legal boundary verifications, and major contract engineering layouts.</p>
                <p><strong>Email:</strong> juliusmumo@gmail.com</p>
                <p><strong>Phone:</strong> +254 713 128 470</p>
                <p><strong>Location:</strong> Nairobi, KE (Available for travel)</p>
            </div>
            <form class="contact-form" onsubmit="event.preventDefault(); alert('Message sent successfully! (Demo)');">
                <input type="text" placeholder="Your Name" required>
                <input type="email" placeholder="Your Email" required>
                <input type="text" placeholder="Project Type (e.g., Topographic Survey)" required>
                <textarea rows="5" placeholder="Project Details..." required></textarea>
                <button type="submit" class="btn" style="border: none; cursor: pointer;">Send Message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Julius Mumo Surveying. All rights reserved.</p>
    </footer>

</body>
</html>
