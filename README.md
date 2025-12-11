# task2
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Professional Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, Helvetica, sans-serif;
        }

        body {
            background: #f4f6fb;
            color: #222;
            line-height: 1.6;
        }

        /* Header */
        header {
            background: #0a0f24;
            color: #fff;
            padding: 20px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        header h1 {
            font-size: 26px;
        }

        nav a {
            color: #fff;
            margin-left: 20px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: #4e8cff;
        }

        /* Hero Section */
        .hero {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 60px 40px;
            background: #fff;
        }

        .hero-text h2 {
            font-size: 42px;
            margin-bottom: 20px;
        }

        .hero-text p {
            font-size: 18px;
            max-width: 500px;
        }

        .hero img {
            width: 330px;
            height: 330px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #0a0f24;
        }

        /* About Section */
        .about {
            padding: 60px 40px;
            background: #f9fafc;
        }

        .about h2 {
            font-size: 32px;
            margin-bottom: 20px;
        }

        .about p {
            max-width: 700px;
        }

        /* Skills */
        .skills {
            padding: 60px 40px;
        }

        .skills h2 {
            margin-bottom: 20px;
        }

        .skill-box {
            margin-bottom: 18px;
        }

        .skill-box span {
            font-weight: bold;
        }

        .bar {
            width: 100%;
            height: 10px;
            background: #ddd;
            margin-top: 6px;
            border-radius: 5px;
            overflow: hidden;
        }

        .bar div {
            height: 100%;
            background: #4e8cff;
        }

        /* Projects */
        .projects {
            padding: 60px 40px;
            background: #f9fafc;
        }

        .projects h2 {
            margin-bottom: 20px;
        }

        .project-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .project {
            padding: 20px;
            background: #fff;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .project h3 {
            margin-bottom: 10px;
        }

        /* Contact */
        .contact {
            padding: 60px 40px;
        }

        .contact form {
            max-width: 500px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        input, textarea {
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 16px;
        }

        button {
            padding: 12px;
            background: #0a0f24;
            color: #fff;
            border: none;
            cursor: pointer;
            border-radius: 6px;
            font-size: 18px;
        }

        button:hover {
            background: #4e8cff;
        }

        footer {
            background: #0a0f24;
            color: #fff;
            text-align: center;
            padding: 20px;
            margin-top: 30px;
        }

        @media(max-width: 900px) {
            .hero {
                flex-direction: column;
                text-align: center;
            }

            .hero img {
                margin-top: 30px;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>Your Name</h1>
        <nav>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-text">
            <h2>Hi, I'm a Web Developer</h2>
            <p>I create modern, responsive and high‑quality websites. I am passionate about UI/UX design and clean frontend development.</p>
        </div>
        <img src="https://via.placeholder.com/350" alt="Profile Picture" />
    </section>

    <!-- About Section -->
    <section id="about" class="about">
        <h2>About Me</h2>
        <p>I am a professional web developer specializing in frontend development. I build websites that are visually appealing, responsive, and user‑friendly. I constantly learn new technologies to improve my skills and deliver high‑quality work.</p>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="skills">
        <h2>Skills</h2>

        <div class="skill-box">
            <span>HTML</span>
            <div class="bar"><div style="width: 95%"></div></div>
        </div>

        <div class="skill-box">
            <span>CSS</span>
            <div class="bar"><div style="width: 90%"></div></div>
        </div>

        <div class="skill-box">
            <span>JavaScript</span>
            <div class="bar"><div style="width: 85%"></div></div>
        </div>

        <div class="skill-box">
            <span>React</span>
            <div class="bar"><div style="width: 80%"></div></div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="projects">
        <h2>Projects</h2>

        <div class="project-grid">
            <div class="project">
                <h3>Project One</h3>
                <p>Responsive website built with HTML, CSS, and JavaScript.</p>
            </div>

            <div class="project">
                <h3>Project Two</h3>
                <p>Modern dashboard interface created using React.</p>
            </div>

            <div class="project">
                <h3>Project Three</h3>
                <p>E‑commerce layout with product filters and UI design.</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <h2>Contact Me</h2>
        <form>
            <input type="text" placeholder="Your Name" required />
            <input type="email" placeholder="Your Email" required />
            <textarea placeholder="Message" rows="5" required></textarea>
            <button type="submit">Send Message</button>
        </form>
    </section>

    <footer>
        <p>© 2025 Your Name | All Rights Reserved</p>
    </footer>

</body>
</html
