<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ma. Elaine Gay E. Viason - Virtual Assistant</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: #333;
            overflow-x: hidden;
        }

        /* Header/Hero Section */
        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 120px 0 80px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 100" fill="%23ffffff15"><polygon points="0,100 1000,0 1000,100"/></svg>');
            background-size: cover;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 800px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 3.5rem;
            font-weight: 700;
            margin-bottom: 20px;
            opacity: 0;
            animation: fadeInUp 1s ease forwards;
        }

        .hero .contact-info {
            font-size: 1.2rem;
            margin-bottom: 30px;
            opacity: 0;
            animation: fadeInUp 1s ease 0.3s forwards;
        }

        .hero .portfolio-link {
            display: inline-block;
            background: rgba(255,255,255,0.2);
            color: white;
            padding: 15px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
            opacity: 0;
            animation: fadeInUp 1s ease 0.6s forwards;
        }

        .hero .portfolio-link:hover {
            background: rgba(255,255,255,0.3);
            transform: translateY(-3px);
        }

        /* Main Content */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        section {
            padding: 80px 0;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            font-weight: 600;
            margin-bottom: 60px;
            color: #2c3e50;
        }

        /* Professional Summary */
        .summary {
            background: #f8f9fa;
        }

        .summary-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
            font-size: 1.1rem;
            line-height: 1.8;
        }

        /* Work Experience */
        .experience {
            background: white;
        }

        .job {
            margin-bottom: 50px;
            padding-left: 30px;
            position: relative;
        }

        .job::before {
            content: '';
            position: absolute;
            left: 0;
            top: 10px;
            width: 12px;
            height: 12px;
            background: #667eea;
            border-radius: 50%;
        }

        .job-title {
            font-size: 1.5rem;
            font-weight: 600;
            color: #2c3e50;
            margin-bottom: 5px;
        }

        .job-company {
            color: #667eea;
            font-weight: 500;
            margin-bottom: 15px;
        }

        .job-period {
            color: #7f8c8d;
            font-size: 0.95rem;
            margin-bottom: 20px;
        }

        .job-responsibilities {
            list-style: none;
        }

        .job-responsibilities li {
            padding: 8px 0;
            padding-left: 25px;
            position: relative;
            color: #555;
        }

        .job-responsibilities li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: #27ae60;
            font-weight: bold;
        }

        /* Skills */
        .skills {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .skill-category {
            background: rgba(255,255,255,0.1);
            padding: 30px;
            border-radius: 15px;
            backdrop-filter: blur(10px);
        }

        .skill-category h3 {
            font-size: 1.3rem;
            margin-bottom: 20px;
            color: #fff;
        }

        .skill-list {
            list-style: none;
        }

        .skill-list li {
            padding: 8px 0;
            padding-left: 25px;
            position: relative;
        }

        .skill-list li::before {
            content: '→';
            position: absolute;
            left: 0;
            color: #fff;
        }

        /* Certifications */
        .certifications {
            background: white;
        }

        .cert-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 40px;
        }

        .cert-item {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 12px;
            text-align: center;
            border-left: 4px solid #667eea;
            transition: transform 0.3s ease;
        }

        .cert-item:hover {
            transform: translateY(-5px);
        }

        .cert-item i {
            font-size: 2rem;
            color: #667eea;
            margin-bottom: 15px;
        }

        /* CTA Section */
        .cta {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: white;
            text-align: center;
        }

        .cta h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .cta p {
            font-size: 1.2rem;
            margin-bottom: 40px;
            opacity: 0.9;
        }

        .btn-primary {
            display: inline-block;
            background: #667eea;
            color: white;
            padding: 18px 40px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(102, 126, 234, 0.6);
        }

        /* Footer */
        .footer {
            background: #2c3e50;
            color: white;
            text-align: center;
            padding: 40px 0;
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

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .job {
                padding-left: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Hero Section -->
    <header class="hero">
        <div class="hero-content">
            <h1>Ma. Elaine Gay E. Viason</h1>
            <div class="contact-info">
                <div>Valencia City, Bukidnon, Philippines</div>
                <div><i class="fas fa-phone"></i> +63 948 168 0177</div>
                <div><i class="fas fa-envelope"></i> elaineviason08.va@gmail.com</div>
            </div>
            <a href="https://elaineviason.my.canva.site/va-portfolio" class="portfolio-link" target="_blank">
                <i class="fas fa-external-link-alt"></i> View Full Portfolio
            </a>
        </div>
    </header>

    <!-- Professional Summary -->
    <section class="summary">
        <div class="container">
            <h2 class="section-title">Professional Summary</h2>
            <div class="summary-content">
                Results-oriented Virtual Assistant with a proven track record of improving workflow efficiency and supporting business operations. Skilled in administrative management, data organization, and communication coordination. Dedicated to helping clients and teams stay organized, meet deadlines, and achieve their goals through reliable and high-quality virtual support.
            </div>
        </div>
    </section>

    <!-- Work Experience -->
    <section class="experience">
        <div class="container">
            <h2 class="section-title">Work Experience</h2>
            
            <div class="job">
                <div class="job-title">Utilization Analyst</div>
                <div class="job-company">M. Montesclaros Enterprises Inc., Valencia City, Bukidnon, Philippines</div>
                <div class="job-period">February 2020 – December 2025</div>
                <ul class="job-responsibilities">
                    <li>Collected and organized data to track performance trends and improve day-to-day operations.</li>
                    <li>Prepared and presented clear reports and dashboards using Excel and Google Sheets to support management decisions.</li>
                    <li>Collaborated with cross-functional teams to ensure data accuracy, smooth communication, and well-coordinated reporting.</li>
                </ul>
            </div>

            <div class="job">
                <div class="job-title">I.T. Support Specialist</div>
                <div class="job-company">M. Montesclaros Enterprises Inc., Valencia City, Bukidnon, Philippines</div>
                <div class="job-period">March 2018 – January 2020</div>
                <ul class="job-responsibilities">
                    <li>Provided daily technical support, troubleshooting issues, and updating systems across departments.</li>
                    <li>Maintained secure computer systems by managing user access and performing regular data backups.</li>
                    <li>Ensured equipment databases were accurate and up-to-date to support smooth operations and reliable reporting.</li>
                </ul>
            </div>

            <div class="job">
                <div class="job-title">Accounting Data Entry Specialist</div>
                <div class="job-company">Centro Supersales Inc., Valencia City, Bukidnon, Philippines</div>
                <div class="job-period">October 2017 – February 2018</div>
                <ul class="job-responsibilities">
                    <li>Processed purchase orders, sales invoices, and delivery receipts with high accuracy and attention to detail.</li>
                    <li>Verified pricing and supplier details, ensuring correct entry into the accounting system.</li>
                    <li>Maintained organized financial records and supported the finance team during monthly reporting and audits.</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Skills -->
    <section class="skills">
        <div class="container">
            <h2 class="section-title" style="color: white;">Skills & Expertise</h2>
            <div class="skills-grid">
                <div class="skill-category">
                    <h3><i class="fas fa-laptop-code"></i> Technical Skills</h3>
                    <ul class="skill-list">
                        <li>Microsoft Excel (Advanced formulas & charts)</li>
                        <li>Data Reporting & Visualization</li>
                        <li>Google Workspace (Docs, Sheets, Gmail, Drive)</li>
                        <li>Microsoft Office (Word, Excel, Outlook)</li>
                    </ul>
                </div>
                <div class="skill-category">
                    <h3><i class="fas fa-tasks"></i> Administrative Skills</h3>
                    <ul class="skill-list">
                        <li>Time & Email Management</li>
                        <li>Data Entry and Record Management</li>
                        <li>Basic Graphic Design in Canva</li>
                    </ul>
                </div>
                <div class="skill-category">
                    <h3><i class="fas fa-bullhorn"></i> Other Skills</h3>
                    <ul class="skill-list">
                        <li>Social Media Management</li>
                        <li>Lead Generation</li>
                        <li>Email Marketing</li>
                        <li>Appointment Setting</li>
                        <li>Calendar Management</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Certifications & Awards -->
    <section class="certifications">
        <div class="container">
            <h2 class="section-title">Training, Certifications & Awards</h2>
            <div class="cert-grid">
                <div class="cert-item">
                    <i class="fas fa-certificate"></i>
                    <h4>Training & Certifications</h4>
                    <ul style="text-align: left; font-size: 0.95rem; margin-top: 10px;">
                        <li>✓ Basic Excel Training</li>
                        <li>✓ Excel for Financial Reporting</li>
                        <li>✓ Time Management & Organizational Skills</li>
                        <li>✓ Google Workspace</li>
                        <li>✓ Social Media Management</li>
                    </ul>
                </div>
                <div class="cert-item">
                    <i class="fas fa-trophy"></i>
                    <h4>Awards & Activities</h4>
                    <ul style="text-align: left; font-size: 0.95rem; margin-top: 10px;">
                        <li>✓ Best in Capstone Project</li>
                        <li>✓ Outstanding Intern Award</li>
                        <li>✓ Event Organizer</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Education -->
    <section class="experience">
        <div class="container">
            <h2 class="section-title">Education</h2>
            <div class="job">
                <div class="job-title">Bachelor of Science in Information Technology</div>
                <div class="job-company">Irene B. Antonio College of Mindanao, Valencia City, Bukidnon, Philippines</div>
                <div class="job-period">June 2013 – April 2017</div>
                <div style="margin-top: 15px; color: #555;">
                    Developed practical skills in data management, programming, and technical support through hands-on coursework and projects. Led a group capstone project that improved record-keeping efficiency for a local business.
                </div>
            </div>
        </div>
    </section>

    <!-- CTA -->
    <section class="cta">
        <div class="container">
            <h2>Ready to Boost Your Productivity?</h2>
            <p>Let's work together to streamline your operations and achieve your business goals.</p>
            <a href="mailto:elaineviason08.va@gmail.com?subject=Virtual%20Assistant%20Inquiry" class="btn-primary">
                <i class="fas fa-envelope"></i> Get In Touch
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2024 Ma. Elaine Gay E. Viason. All rights reserved. | Valencia City, Bukidnon, Philippines</p>
        </div>
    </footer>
</body>
</html>
