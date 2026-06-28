<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alan's Hygiene Services & Cleaning</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f4f7f6;
            color: #333;
            line-height: 1.6;
        }
        header {
            background: linear-gradient(135deg, #0284c7, #0369a1);
            color: white;
            text-align: center;
            padding: 3rem 1rem;
        }
        header h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }
        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }
        .container {
            max-width: 1000px;
            margin: 2rem auto;
            padding: 0 1rem;
        }
        .section-title {
            text-align: center;
            color: #0369a1;
            margin: 2rem 0 1rem;
            font-size: 1.8rem;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
            margin-bottom: 2rem;
        }
        .card {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border-top: 4px solid #0284c7;
        }
        .card h3 {
            color: #0369a1;
            margin-bottom: 0.5rem;
        }
        .details-list {
            list-style: none;
        }
        .details-list li {
            margin-bottom: 0.8rem;
            padding-left: 1.5rem;
            position: relative;
        }
        .details-list li::before {
            content: "📍";
            position: absolute;
            left: 0;
        }
        .details-list li.phone::before { content: "📞"; }
        .details-list li.clock::before { content: "🕒"; }
        .details-list li.policy::before { content: "📋"; }
        
        .cta-container {
            text-align: center;
            margin: 3rem 0;
        }
        .whatsapp-btn {
            display: inline-block;
            background-color: #25D366;
            color: white;
            text-decoration: none;
            padding: 1rem 2rem;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 50px;
            box-shadow: 0 4px 10px rgba(37, 211, 102, 0.3);
            transition: transform 0.2s;
        }
        .whatsapp-btn:hover {
            transform: scale(1.05);
        }
        footer {
            text-align: center;
            padding: 2rem;
            background-color: #1e293b;
            color: #cbd5e1;
            margin-top: 4rem;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Alan's Hygiene Services & Cleaning</h1>
        <p>Top-Rated Professional Cleaning & Pest Control in Tzaneen and Surrounding Areas</p>
    </header>

    <div class="container">
        
        <h2 class="section-title">Our Services</h2>
        <div class="grid">
            <div class="card">
                <h3>Deep Cleaning</h3>
                <p>Thorough interior structural sanitization for homes and office buildings.</p>
            </div>
            <div class="card">
                <h3>Move-In / Move-Out Cleans</h3>
                <p>Comprehensive turnaround sanitation for shifting tenants and landlords.</p>
            </div>
            <div class="card">
                <h3>Commercial Cleaning</h3>
                <p>Scheduled maintenance routines tailored specifically for corporate workspaces.</p>
            </div>
            <div class="card">
                <h3>Pest Control</h3>
                <p>Professional eradication and prevention treatments managed safely alongside cleaning routines.</p>
            </div>
        </div>

        <h2 class="section-title">Business Information</h2>
        <div class="grid">
            <div class="card" style="grid-column: span 1;">
                <h3>Essential Details</h3>
                <ul class="details-list">
                    <li><strong>Address:</strong> Stand no 19, Dan, 0870</li>
                    <li class="phone"><strong>Phone / WhatsApp:</strong> +27 81 756 0978</li>
                    <li class="policy"><strong>Booking:</strong> Appointment required</li>
                </ul>
            </div>
            <div class="card">
                <h3>Operating Hours</h3>
                <ul class="details-list">
                    <li class="clock"><strong>Mon - Fri:</strong> 07:00 – 17:00</li>
                    <li class="clock"><strong>Saturday:</strong> 07:00 – 16:00</li>
                    <li class="clock"><strong>Sunday:</strong> 13:00 – 18:00</li>
                </ul>
            </div>
        </div>

        <div class="cta-container">
            <a href="https://wa.me." class="whatsapp-btn" target="_blank">
                💬 Chat on WhatsApp for a Free Quote
            </a>
        </div>

    </div>

    <footer>
        <p>&copy; 2026 Alan's Hygiene Services & Cleaning. All rights reserved.</p>
    </footer>

</body>
</html>

