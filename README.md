# week-2-web-development
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Learn about web accessibility and SEO best practices for creating inclusive and discoverable websites.">
    <title>Accessible Web Design Guide | SEO & A11y Best Practices</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        :root {
            --primary-color: #2563eb;
            --secondary-color: #4f46e5;
            --accent-color: #ec4899;
            --text-color: #1f2937;
            --light-bg: #f9fafb;
            --dark-bg: #111827;
            --spacing: 1rem;
            --border-radius: 8px;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text-color);
            background-color: var(--light-bg);
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }
        
        /* Typography */
        h1, h2, h3, h4 {
            margin-bottom: var(--spacing);
            line-height: 1.2;
            color: var(--dark-bg);
        }
        
        h1 {
            font-size: 2.5rem;
        }
        
        h2 {
            font-size: 2rem;
            color: var(--primary-color);
        }
        
        h3 {
            font-size: 1.5rem;
            color: var(--secondary-color);
        }
        
        p {
            margin-bottom: var(--spacing);
        }
        
        a {
            color: var(--primary-color);
            text-decoration: none;
            transition: color 0.3s ease;
        }
        
        a:hover, a:focus {
            color: var(--accent-color);
            text-decoration: underline;
        }
        
        /* Layout */
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 var(--spacing);
        }
        
        /* Header */
        header {
            background-color: var(--dark-bg);
            color: white;
            padding: 1.5rem 0;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            margin-right: 0.5rem;
            color: var(--accent-color);
        }
        
        /* Navigation */
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav li {
            margin-left: 1.5rem;
        }
        
        nav a {
            color: white;
            font-weight: 500;
            padding: 0.5rem;
            border-radius: var(--border-radius);
        }
        
        nav a:hover, nav a:focus {
            background-color: rgba(255, 255, 255, 0.1);
            text-decoration: none;
        }
        
        /* Main Content */
        main {
            flex: 1;
            padding: 2rem 0;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 3rem;
            border-radius: var(--border-radius);
            margin-bottom: 2rem;
            text-align: center;
        }
        
        .hero h1 {
            color: white;
            font-size: 2.8rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 800px;
            margin: 0 auto 1.5rem;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--accent-color);
            color: white;
            padding: 0.8rem 1.5rem;
            border-radius: var(--border-radius);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: transform 0.3s ease, background-color 0.3s ease;
        }
        
        .btn:hover, .btn:focus {
            background-color: #db2777;
            transform: translateY(-2px);
            text-decoration: none;
        }
        
        /* Content Sections */
        section {
            margin-bottom: 3rem;
            padding: 2rem;
            background-color: white;
            border-radius: var(--border-radius);
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
        }
        
        .section-header {
            text-align: center;
            margin-bottom: 2rem;
        }
        
        /* Card Layout */
        .card-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
            margin-top: 1.5rem;
        }
        
        .card {
            background-color: var(--light-bg);
            border-radius: var(--border-radius);
            padding: 1.5rem;
            transition: transform 0.3s ease;
        }
        
        .card:hover {
            transform: translateY(-5px);
        }
        
        .card i {
            font-size: 2.5rem;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }
        
        /* Lists */
        ul, ol {
            margin-left: 1.5rem;
            margin-bottom: var(--spacing);
        }
        
        li {
            margin-bottom: 0.5rem;
        }
        
        /* Footer */
        footer {
            background-color: var(--dark-bg);
            color: white;
            padding: 2rem 0;
            text-align: center;
        }
        
        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .social-links {
            margin: 1rem 0;
        }
        
        .social-links a {
            color: white;
            margin: 0 0.5rem;
            font-size: 1.5rem;
        }
        
        /* Skip Link (Accessibility) */
        .skip-link {
            position: absolute;
            top: -40px;
            left: 0;
            background: var(--accent-color);
            color: white;
            padding: 8px;
            z-index: 100;
            transition: top 0.3s;
        }
        
        .skip-link:focus {
            top: 0;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 1rem;
                justify-content: center;
            }
            
            nav li {
                margin: 0 0.5rem;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
        }
        
        @media (max-width: 480px) {
            nav ul {
                flex-direction: column;
                align-items: center;
            }
            
            nav li {
                margin: 0.5rem 0;
            }
            
            .hero {
                padding: 1.5rem;
            }
            
            .hero h1 {
                font-size: 1.8rem;
            }
        }
        
        /* Focus Styles for Accessibility */
        a:focus, button:focus, input:focus, textarea:focus {
            outline: 3px solid var(--accent-color);
            outline-offset: 2px;
        }
    </style>
</head>
<body>
    <!-- Skip link for keyboard users -->
    <a href="#main-content" class="skip-link">Skip to main content</a>
    
    <header role="banner">
        <div class="container header-content">
            <div class="logo">
                <i class="fas fa-universal-access"></i>
                <span>AccessibleWeb</span>
            </div>
            <nav role="navigation" aria-label="Main navigation">
                <ul>
                    <li><a href="#home">Home</a></li>
                    <li><a href="#principles">Principles</a></li>
                    <li><a href="#seo">SEO Tips</a></li>
                    <li><a href="#resources">Resources</a></li>
                </ul>
            </nav>
        </div>
    </header>
    
    <main id="main-content" role="main" tabindex="-1">
        <div class="container">
            <section class="hero" id="home">
                <h1>Creating Accessible & SEO-Friendly Websites</h1>
                <p>Learn how to build websites that are inclusive for all users and optimized for search engines with these beginner-friendly best practices.</p>
                <a href="#principles" class="btn">Get Started</a>
            </section>
            
            <section id="principles">
                <div class="section-header">
                    <h2>Web Accessibility Principles</h2>
                    <p>Follow these guidelines to make your website more accessible</p>
                </div>
                
                <div class="card-container">
                    <article class="card">
                        <i class="fas fa-keyboard"></i>
                        <h3>Keyboard Navigation</h3>
                        <p>Ensure all interactive elements are accessible using only a keyboard. This helps users with motor disabilities who cannot use a mouse.</p>
                    </article>
                    
                    <article class="card">
                        <i class="fas fa-eye"></i>
                        <h3>Visual Clarity</h3>
                        <p>Maintain sufficient color contrast and provide text alternatives for non-text content to assist users with visual impairments.</p>
                    </article>
                    
                    <article class="card">
                        <i class="fas fa-assistive-listening-systems"></i>
                        <h3>Screen Reader Support</h3>
                        <p>Use semantic HTML and ARIA attributes to provide meaningful information to screen reader users.</p>
                    </article>
                </div>
            </section>
            
            <section id="seo">
                <div class="section-header">
                    <h2>Beginner SEO Best Practices</h2>
                    <p>Improve your website's visibility with these essential techniques</p>
                </div>
                
                <article>
                    <h3>On-Page SEO Elements</h3>
                    <p>Optimizing your HTML structure is fundamental for good SEO:</p>
                    <ul>
                        <li>Use descriptive, keyword-rich titles with <code>&lt;title&gt;</code> tags</li>
                        <li>Include meta descriptions that accurately summarize page content</li>
                        <li>Use heading tags (<code>&lt;h1&gt;</code> to <code>&lt;h6&gt;</code>) to create a clear content hierarchy</li>
                        <li>Add alt text to images to improve accessibility and image search visibility</li>
                        <li>Create descriptive, readable URLs</li>
                    </ul>
                </article>
                
                <article>
                    <h3>Semantic HTML for SEO</h3>
                    <p>Using the right HTML elements helps search engines understand your content:</p>
                    <ol>
                        <li>Use <code>&lt;header&gt;</code>, <code>&lt;main&gt;</code>, and <code>&lt;footer&gt;</code> for page structure</li>
                        <li>Mark up navigation with <code>&lt;nav&gt;</code></li>
                        <li>Use <code>&lt;article&gt;</code> for self-contained content</li>
                        <li>Group related content with <code>&lt;section&gt;</code></li>
                        <li>Use <code>&lt;aside&gt;</code> for tangential content</li>
                    </ol>
                </article>
            </section>
            
            <section id="resources">
                <div class="section-header">
                    <h2>Additional Resources</h2>
                    <p>Continue learning with these helpful references</p>
                </div>
                
                <article>
                    <h3>Further Reading</h3>
                    <ul>
                        <li><a href="#">Web Content Accessibility Guidelines (WCAG)</a></li>
                        <li><a href="#">Google's SEO Starter Guide</a></li>
                        <li><a href="#">Introduction to ARIA</a></li>
                        <li><a href="#">HTML5 Semantic Elements Reference</a></li>
                    </ul>
                </article>
            </section>
        </div>
    </main>
    
    <footer role="contentinfo">
        <div class="container footer-content">
            <p>&copy; 2025AccessibleWeb. All rights reserved.</p>
            <div class="social-links">
                <a href="#" aria-label="Visit our Facebook page"><i class="fab fa-facebook"></i></a>
                <a href="#" aria-label="Visit our Twitter page"><i class="fab fa-twitter"></i></a>
                <a href="#" aria-label="Visit our Instagram page"><i class="fab fa-instagram"></i></a>
            </div>
            <p>Designed with <i class="fas fa-heart" style="color: var(--accent-color);"></i> for accessibility</p>
        </div>
    </footer>
</body>
</html>
