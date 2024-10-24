<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Welcome to Guardian Response V2.0 - Realistic Roleplay Experience.">
    <title>Guardian Response V2.0</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            background-color: #121212;
            color: #ffffff;
        }

        header {
            background: #0f0f0f;
            padding: 20px;
            text-align: center;
        }

        .logo img {
            width: 150px;
        }

        nav ul {
            list-style: none;
            margin: 0;
            padding: 0;
        }

        nav ul li {
            display: inline;
            margin: 0 10px;
        }

        nav ul li a {
            color: #ffffff;
            text-decoration: none;
            font-size: 18px;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: #ff6347;
        }

        .hero {
            background: url('hero-image.jpg') no-repeat center center/cover;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .hero-text {
            max-width: 600px;
            color: #ffffff;
            background-color: rgba(0, 0, 0, 0.5);
            padding: 20px;
            border-radius: 10px;
        }

        .hero-text h1 {
            font-size: 48px;
            margin-bottom: 20px;
        }

        .hero-text p {
            font-size: 18px;
            margin-bottom: 30px;
        }

        .btn {
            background-color: #ff6347;
            color: #ffffff;
            padding: 10px 20px;
            text-decoration: none;
            font-size: 18px;
            border-radius: 5px;
            transition: background-color 0.3s;
        }

        .btn:hover {
            background-color: #ff4500;
        }

        section {
            padding: 50px 20px;
            text-align: center;
        }

        section h2 {
            margin-bottom: 20px;
            font-size: 36px;
        }

        section p {
            font-size: 18px;
            max-width: 800px;
            margin: 0 auto;
        }

        footer {
            background-color: #0f0f0f;
            padding: 20px;
            text-align: center;
            color: #ffffff;
            margin-top: 50px;
        }

        footer p {
            font-size: 14px;
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">
            <img src="logo.png" alt="Guardian Response V2.0 Logo">
        </div>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#features">Features</a></li>
                <li><a href="#join">Join Us</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section id="home" class="hero">
        <div class="hero-text">
            <h1>Welcome to Guardian Response V2.0</h1>
            <p>Experience the ultimate realistic roleplay server in the heart of the UK.</p>
            <a href="#join" class="btn">Join Now</a>
        </div>
    </section>

    <section id="about">
        <h2>About Us</h2>
        <p>Guardian Response V2.0 is a FiveM roleplay server designed to deliver a fully immersive and realistic experience. Our community is built on teamwork, realism, and fun, with custom scripts, jobs, and vehicles that make it unique.</p>
    </section>

    <section id="features">
        <h2>Server Features</h2>
        <p>Our server includes custom UK vehicles, an immersive call sign menu, realistic banking systems, Universal Credit integration, and more. Whether you're a civilian or on the force, Guardian Response offers a deeply engaging RP experience.</p>
    </section>

    <section id="join">
        <h2>Join Guardian Response V2.0</h2>
        <p>Ready to get started? Click the button below to join our community and dive into the world of realistic roleplay.</p>
        <a href="#contact" class="btn">Contact Us to Join</a>
    </section>

    <footer>
        <p>&copy; 2024 Guardian Response V2.0 | All Rights Reserved</p>
    </footer>

    <script>
        // Smooth scrolling for internal links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>