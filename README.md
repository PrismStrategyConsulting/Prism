<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prism Strategy Consulting</title>
    <style>
        :root {
            --primary: #2e1035; /* Deep plum matching the logo */
            --secondary: #632b6c; /* Rich amethyst */
            --accent: #b184b9; /* Light orchid */
            --text: #334155;
            --light: #fdfbfe; /* Hint of purple tint in background */
            --white: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            color: var(--text);
            background-color: var(--light);
            line-height: 1.6;
        }

        header {
            background: var(--white);
            padding: 0.5rem 5%;
            position: sticky;
            top: 0;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 100;
        }

        .logo-area {
            display: flex;
            align-items: center;
        }

        /* Iframe styling optimized to act cleanly as a responsive logo image container */
        .logo-frame {
            border: none;
            overflow: hidden;
            width: 250px;
            height: 140px;
            display: block;
            margin: -25px 0; /* Adjust vertical margins to crop excess iframe whitespace if needed */
        }

        nav a {
            color: var(--text);
            text-decoration: none;
            margin-left: 2rem;
            font-weight: 500;
            transition: color 0.2s;
        }

        nav a:hover {
            color: var(--secondary);
        }

        section {
            padding: 5rem 5%;
        }

        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, #1a0521 100%);
            color: var(--white);
            text-align: center;
            padding: 6rem 5%;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            letter-spacing: -0.025em;
        }

        .hero h2 {
            font-size: 1.25rem;
            color: var(--accent);
            margin-bottom: 1.5rem;
            font-weight: 600;
        }

        .hero p {
            font-size: 1.15rem;
            color: #d8b4fe;
            max-width: 800px;
            margin: 0 auto 1.5rem auto;
        }

        .section-title {
            font-size: 2rem;
            color: var(--primary);
            text-align: center;
            margin-bottom: 3rem;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .card {
            background: var(--white);
            padding: 2.5rem;
            border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.03);
            transition: transform 0.2s;
            border-left: 4px solid var(--accent);
        }

        .card:hover {
            transform: translateY(-4px);
        }

        .card h3 {
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .why-prism {
            background: var(--white);
        }

        .why-list {
            list-style: none;
            max-width: 600px;
            margin: 0 auto;
        }

        .why-list li {
            font-size: 1.1rem;
            margin-bottom: 1rem;
            padding-left: 2rem;
            position: relative;
        }

        .why-list li::before {
            content: "✓";
            position: absolute;
            left: 0;
            color: var(--secondary);
            font-weight: bold;
        }

        .faq-item {
            background: var(--white);
            padding: 1.5rem;
            border-radius: 8px;
            margin-bottom: 1rem;
            box-shadow: 0 2px 4px rgba(0,0,0,0.01);
        }

        .faq-item h3 {
            font-size: 1.1rem;
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
            text-align: center;
            background: var(--white);
            padding: 3rem;
            border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.03);
            border-top: 5px solid var(--secondary);
        }

        .contact-meta {
            margin-top: 1.5rem;
            font-size: 1.1rem;
        }

        .contact-meta p {
            margin-bottom: 0.5rem;
        }

        .contact-meta a {
            color: var(--secondary);
            text-decoration: none;
            font-weight: 500;
        }

        .contact-meta a:hover {
            text-decoration: underline;
        }

        footer {
            background: var(--primary);
            color: #a21caf;
            text-align: center;
            padding: 2rem;
            font-size: 0.875rem;
            border-top: 1px solid #2e1035;
        }

        @media (max-width: 768px) {
            header { flex-direction: column; gap: 1rem; }
            nav a { margin: 0 1rem; }
            .hero h1 { font-size: 2rem; }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo-area">
            <!-- Embedded SharePoint logo container synced cleanly into the brand header bar -->
            <iframe src="https://prismstrategyconsulting-my.sharepoint.com/personal/sgaskill_prismstrategyconsulting_onmicrosoft_com/_layouts/15/embed.aspx?UniqueId=678181c8-2933-4c04-9681-5f256983eaf8" 
                    class="logo-frame" 
                    scrolling="no" 
                    allowfullscreen 
                    title="Prism Strategy Consulting Logo">
            </iframe>
        </div>
        <nav>
            <a href="#about">About</a>
            <a href="#services">Services</a>
            <a href="#why">Why Us</a>
            <a href="#faq">FAQ</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section class="hero" id="about">
        <h1>Clarity from every angle!</h1>
        <h2>Prism Strategy Consulting LLC</h2>
        <p>We help businesses gain clarity, unlock opportunity, and execute with confidence through multi-dimensional strategic insight.</p>
        <p style="font-size: 1rem; color: #e9d5ff;">We are a specialized consultancy that helps non-profits with their scaling and pipelining needs by breaking through administrative bottlenecks.</p>
    </section>

    <section id="services">
        <h2 class="section-title">Our Services</h2>
        <div class="grid">
            <div class="card">
                <h3>Strategic Planning</h3>
                <p>Long-term roadmaps designed to align your team and scale operations efficiently.</p>
            </div>
            <div class="card">
                <h3>Operational Excellence</h3>
                <p>Streamlining processes and optimizing workflows to eliminate waste and boost productivity.</p>
            </div>
            <div class="card">
                <h3>Growth Strategy</h3>
                <p>Identifying new market opportunities and revenue streams to expand your footprint.</p>
            </div>
            <div class="card">
                <h3>Executive Advisory</h3>
                <p>High-level guidance and decision support for leadership teams steering vital transitions.</p>
            </div>
            <div class="card">
                <h3>Strategy & Compliance Audits</h3>
                <p>Thorough evaluations to minimize operational risks and safeguard regulatory standing.</p>
            </div>
            <div class="card">
                <h3>Grant Pipelining</h3>
                <p>Sourcing and strategic mapping of funding opportunities aligned with your roadmap.</p>
            </div>
            <div class="card">
                <h3>Grant Writing</h3>
                <p>Compelling, precise proposals built to maximize your probability of securing funding.</p>
            </div>
            <div class="card">
                <h3>Growth Retainer Packages</h3>
                <p>Ongoing, dedicated strategic support to ensure long-term execution and agility.</p>
            </div>
        </div>
    </section>

    <section class="why-prism" id="why">
        <h2 class="section-title">Why Prism?</h2>
        <ul class="why-list">
            <li><strong>Clear, actionable strategy:</strong> No fluff. Just practical plans built for immediate execution.</li>
            <li><strong>Data-driven decisions:</strong> Moving past guesswork with analytical frameworks.</li>
            <li><strong>Tailored solutions:</strong> Strategies custom-built for your specific market dynamics.</li>
            <li><strong>Measurable results:</strong> Defined metrics to track growth and return on investment.</li>
        </ul>
    </section>

    <section id="faq">
        <h2 class="section-title">Frequently Asked Questions</h2>
        <div style="max-width: 800px; margin: 0 auto;">
            <div class="faq-item">
                <h3>What is Prism Strategy Consulting?</h3>
                <p>We are a strategic advisory firm providing multi-dimensional insight to help organizations optimize their operations, manage risk, and secure critical funding.</p>
            </div>
            <div class="faq-item">
                <h3>Who do we help?</h3>
                <p>We help businesses and non-profit organizations look past the immediate horizon, clear administrative roadblocks, and establish sustainable scaling paths.</p>
            </div>
            <div class="faq-item">
                <h3>How do we help non profits maximize and streamline their funding pipelines?</h3>
