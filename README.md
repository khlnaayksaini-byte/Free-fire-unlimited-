<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>AI Website Builder</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Segoe UI', sans-serif; background: #0f0f1a; color: #e0e0ff; min-height: 100vh; }
    header { background: linear-gradient(135deg, #1a1a2e, #16213e); padding: 20px 40px; border-bottom: 1px solid #2a2a4a; display: flex; align-items: center; gap: 12px; }
    header h1 { font-size: 1.5rem; color: #7c6fcd; }
    header span { font-size: 0.8rem; color: #888; }
    .container { max-width: 1100px; margin: 40px auto; padding: 0 20px; }
    .input-section { background: #1a1a2e; border: 1px solid #2a2a4a; border-radius: 16px; padding: 30px; margin-bottom: 30px; }
    .input-section h2 { color: #a594f9; margin-bottom: 16px; font-size: 1.1rem; }
    textarea { width: 100%; height: 120px; background: #0f0f1a; border: 1px solid #3a3a5a; border-radius: 10px; color: #e0e0ff; padding: 14px; font-size: 0.95rem; resize: vertical; outline: none; }
    textarea:focus { border-color: #7c6fcd; }
    .btn-row { display: flex; gap: 12px; margin-top: 16px; flex-wrap: wrap; }
    button { padding: 10px 24px; border-radius: 8px; border: none; cursor: pointer; font-size: 0.9rem; font-weight: 600; transition: 0.2s; }
    .btn-primary { background: linear-gradient(135deg, #7c6fcd, #a594f9); color: white; }
    .btn-primary:hover { opacity: 0.85; }
    .btn-secondary { background: #2a2a4a; color: #a594f9; border: 1px solid #3a3a5a; }
    .btn-secondary:hover { background: #3a3a5a; }
    .templates { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 12px; margin-bottom: 30px; }
    .template-card { background: #1a1a2e; border: 1px solid #2a2a4a; border-radius: 12px; padding: 16px; cursor: pointer; transition: 0.2s; }
    .template-card:hover { border-color: #7c6fcd; background: #1e1e35; }
    .template-card h3 { font-size: 0.9rem; color: #a594f9; margin-bottom: 6px; }
    .template-card p { font-size: 0.75rem; color: #888; }
    .output-section { background: #1a1a2e; border: 1px solid #2a2a4a; border-radius: 16px; overflow: hidden; }
    .output-tabs { display: flex; background: #0f0f1a; border-bottom: 1px solid #2a2a4a; }
    .tab { padding: 12px 24px; cursor: pointer; font-size: 0.85rem; color: #888; border-bottom: 2px solid transparent; transition: 0.2s; user-select: none; }
    .tab.active { color: #a594f9; border-bottom-color: #7c6fcd; }
    .tab-content { display: none; }
    .tab-content.active { display: block; }
    #preview-frame { width: 100%; height: 500px; border: none; background: white; }
    #code-output { padding: 20px; font-family: 'Courier New', monospace; font-size: 0.8rem; color: #a0d0ff; white-space: pre-wrap; max-height: 500px; overflow-y: auto; background: #0a0a15; word-break: break-all; }
    .status-bar { padding: 12px 20px; font-size: 0.8rem; color: #666; border-top: 1px solid #2a2a4a; display: flex; justify-content: space-between; align-items: center; }
    .status-dot { width: 8px; height: 8px; border-radius: 50%; background: #444; display: inline-block; margin-right: 6px; }
    .status-dot.generating { background: #f9a84a; animation: pulse 1s infinite; }
    .status-dot.done { background: #4af98a; }
    @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.4} }
    .section-title { font-size: 0.8rem; color: #666; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 12px; }
    .download-btn { background: #1a3a2a; color: #4af98a; border: 1px solid #2a5a3a; padding: 8px 18px; border-radius: 6px; font-size: 0.8rem; cursor: pointer; }
    .download-btn:hover { background: #2a5a3a; }
  </style>
</head>
<body>

<header>
  <div>
    <h1>&#9889; AI Website Builder</h1>
    <span>No API needed — Pure HTML/CSS/JS Generator</span>
  </div>
</header>

<div class="container">

  <p class="section-title">Quick Templates</p>
  <div class="templates">
    <div class="template-card" onclick="useTemplate('portfolio')">
      <h3>&#128188; Portfolio</h3>
      <p>Personal portfolio with skills &amp; projects</p>
    </div>
    <div class="template-card" onclick="useTemplate('landing')">
      <h3>&#128640; Landing Page</h3>
      <p>Product launch with CTA &amp; features</p>
    </div>
    <div class="template-card" onclick="useTemplate('blog')">
      <h3>&#128221; Blog</h3>
      <p>Clean blog with articles layout</p>
    </div>
    <div class="template-card" onclick="useTemplate('ecommerce')">
      <h3>&#128717; Store</h3>
      <p>Product showcase &amp; buy buttons</p>
    </div>
    <div class="template-card" onclick="useTemplate('restaurant')">
      <h3>&#127829; Restaurant</h3>
      <p>Menu, location &amp; booking</p>
    </div>
    <div class="template-card" onclick="useTemplate('saas')">
      <h3>&#128187; SaaS</h3>
      <p>Software product with pricing</p>
    </div>
  </div>

  <div class="input-section">
    <h2>&#9998; Describe Your Website</h2>
    <textarea id="description" placeholder="e.g. Make a dark portfolio website for a freelance developer named Shiva. Include skills section with Python, React, AI tools. Add projects section and contact form with email shiva@gmail.com"></textarea>
    <div class="btn-row">
      <button class="btn-primary" onclick="generateWebsite()">&#9889; Generate Website</button>
      <button class="btn-secondary" onclick="clearAll()">&#128465; Clear</button>
    </div>
  </div>

  <div class="output-section">
    <div class="output-tabs">
      <div class="tab active" id="tab-btn-preview" onclick="switchTab('preview', this)">&#128065; Preview</div>
      <div class="tab" id="tab-btn-code" onclick="switchTab('code', this)">&#128187; HTML Code</div>
    </div>
    <div id="tab-preview" class="tab-content active">
      <iframe id="preview-frame" srcdoc="&lt;html&gt;&lt;body style='background:#111;color:#666;font-family:sans-serif;display:flex;align-items:center;justify-content:center;height:100vh;font-size:1.2rem;'&gt;Describe your website above and click Generate&lt;/body&gt;&lt;/html&gt;"></iframe>
    </div>
    <div id="tab-code" class="tab-content">
      <div id="code-output">// HTML code will appear here after generation...</div>
    </div>
    <div class="status-bar">
      <div>
        <span class="status-dot" id="status-dot"></span>
        <span id="status-text">Ready to generate</span>
      </div>
      <button class="download-btn" onclick="downloadHTML()" id="download-btn" style="display:none">&#8659; Download HTML</button>
    </div>
  </div>

</div>

<script>
var TEMPLATES = {
  portfolio: "Make a dark themed portfolio website for a developer named Shiva. Include a hero section with a catchy tagline, skills section showing Python, React, AI tools, Node.js, a projects section with 3 sample projects, and a contact section with email and GitHub links.",
  landing: "Create a modern landing page for an AI tool called SmartWrite. Include hero with big headline, 3 key features section, pricing table with Free and Pro plans, and a call-to-action button. Use gradient purple-blue colors.",
  blog: "Build a clean minimal blog website called TechBytes. Show 3 sample blog post cards with title, date, and description. Include a header with logo and nav links Home, Posts, About. Use white background with dark text.",
  ecommerce: "Create an ecommerce store page for a shoe brand called StepUp. Show 4 product cards with name, price, and Add to Cart button. Include a top banner with discount offer. Dark mode with orange accents.",
  restaurant: "Build a restaurant website for Spice Garden Indian restaurant. Include hero with food image background, menu section with 6 dishes and prices, location and hours section, and online order button. Use warm orange-red colors.",
  saas: "Create a SaaS landing page for a project management tool called TaskFlow. Include hero with screenshot mockup area, 4 features with icons, 3-tier pricing cards Starter 9 dollars Pro 29 dollars Enterprise 99 dollars, and FAQ section. Clean white design."
};

function useTemplate(type) {
  document.getElementById('description').value = TEMPLATES[type] || '';
}

function setStatus(state, msg) {
  var dot = document.getElementById('status-dot');
  var txt = document.getElementById('status-text');
  dot.className = 'status-dot' + (state ? ' ' + state : '');
  txt.textContent = msg;
}

function switchTab(tab, el) {
  var tabs = document.querySelectorAll('.tab');
  var contents = document.querySelectorAll('.tab-content');
  for (var i = 0; i < tabs.length; i++) tabs[i].classList.remove('active');
  for (var j = 0; j < contents.length; j++) contents[j].classList.remove('active');
  el.classList.add('active');
  document.getElementById('tab-' + tab).classList.add('active');
}

function generateWebsite() {
  var desc = document.getElementById('description').value.trim();
  if (!desc) { alert('Please describe your website first!'); return; }
  setStatus('generating', 'Generating your website...');
  setTimeout(function() {
    var html = buildWebsite(desc);
    document.getElementById('preview-frame').srcdoc = html;
    document.getElementById('code-output').textContent = html;
    document.getElementById('download-btn').style.display = 'block';
    setStatus('done', 'Website generated successfully!');
  }, 800);
}

function buildWebsite(desc) {
  var d = desc.toLowerCase();

  var siteName = 'My Website';
  var brandMatch = desc.match(/called\s+([A-Za-z0-9 ]+)/i);
  var nameMatch = desc.match(/named?\s+([A-Z][a-z]+(?:\s[A-Z][a-z]+)?)/);
  if (brandMatch) siteName = brandMatch[1].trim();
  else if (nameMatch) siteName = nameMatch[1].trim();

  var isPortfolio = d.indexOf('portfolio') >= 0 || d.indexOf('developer') >= 0 || d.indexOf('freelance') >= 0;
  var isEcommerce = d.indexOf('store') >= 0 || d.indexOf('shop') >= 0 || d.indexOf('ecommerce') >= 0;
  var isBlog = d.indexOf('blog') >= 0 || d.indexOf('article') >= 0;
  var isRestaurant = d.indexOf('restaurant') >= 0 || d.indexOf('food') >= 0 || d.indexOf('menu') >= 0 || d.indexOf('cafe') >= 0;
  var isSaas = d.indexOf('saas') >= 0 || d.indexOf('pricing') >= 0 || d.indexOf('software') >= 0 || d.indexOf('taskflow') >= 0;
  var isDark = d.indexOf('dark') >= 0 || isPortfolio;

  var bg = '#ffffff', fg = '#1a1a1a', accent = '#6c63ff', accent2 = '#a594f9';
  var headerBg = '#f8f8ff', cardBg = '#f0f0fa';

  if (isDark || isPortfolio) {
    bg = '#0f0f1a'; fg = '#e0e0ff'; accent = '#7c6fcd'; accent2 = '#a594f9';
    headerBg = '#1a1a2e'; cardBg = '#1a1a2e';
  }
  if (isRestaurant) {
    bg = '#1a0a00'; fg = '#ffe0c0'; accent = '#ff6b35'; accent2 = '#ff9a5c';
    headerBg = '#2a1200'; cardBg = '#2a1200';
  }
  if (isEcommerce && d.indexOf('orange') >= 0) {
    bg = '#111111'; fg = '#ffffff'; accent = '#ff7b00'; accent2 = '#ffaa44';
    headerBg = '#1a1a1a'; cardBg = '#1a1a1a';
  }

  var skillWords = ['python','react','javascript','nodejs','node.js','ai','html','css','java','php','vue','angular','typescript','mongodb','sql','flutter','django','figma','git'];
  var skills = [];
  for (var si = 0; si < skillWords.length; si++) {
    if (d.indexOf(skillWords[si]) >= 0) {
      skills.push(skillWords[si].charAt(0).toUpperCase() + skillWords[si].slice(1));
    }
  }
  if (skills.length === 0) skills = ['HTML', 'CSS', 'JavaScript', 'React'];

  var emailMatch = desc.match(/[a-zA-Z0-9._%+\-]+@[a-zA-Z0-9.\-]+\.[a-zA-Z]{2,}/);
  var email = emailMatch ? emailMatch[0] : 'hello@example.com';

  var heroText = 'Welcome to our website. We are here to serve you.';
  var heroCta = 'Learn More';
  var heroTitle = siteName;
  if (isPortfolio) { heroTitle = "Hi, I'm " + siteName + " \uD83D\uDC4B"; heroText = 'Full Stack Developer & AI Builder — Creating digital experiences that matter'; heroCta = 'View My Work'; }
  else if (isSaas) { heroText = 'The smartest way to manage your workflow. Simple, powerful, and fast.'; heroCta = 'Get Started Free'; }
  else if (isRestaurant) { heroText = 'Authentic flavors, crafted with love. Experience the taste of tradition.'; heroCta = 'Order Now'; }
  else if (isEcommerce) { heroText = 'Discover premium quality products at unbeatable prices.'; heroCta = 'Shop Now'; }
  else if (isBlog) { heroText = 'Insights, tutorials, and stories from the world of technology.'; heroCta = 'Read Blog'; }

  var navLinks = '<a href="#">Home</a>';
  if (isPortfolio) navLinks += '<a href="#skills">Skills</a><a href="#projects">Projects</a>';
  if (isSaas) navLinks += '<a href="#features">Features</a><a href="#pricing">Pricing</a>';
  if (isRestaurant) navLinks += '<a href="#menu">Menu</a><a href="#location">Location</a>';
  if (isBlog) navLinks += '<a href="#posts">Posts</a><a href="#about">About</a>';
  if (isEcommerce) navLinks += '<a href="#products">Products</a>';
  navLinks += '<a href="#contact">Contact</a>';

  var skillsHTML = '';
  for (var k = 0; k < skills.length; k++) {
    skillsHTML += '<span style="background:' + accent + ';color:white;padding:8px 20px;border-radius:20px;font-size:0.9rem;margin:4px;display:inline-block;">' + skills[k] + '</span>';
  }

  var projectsHTML = '';
  var projects = ['AI Chatbot App', 'Portfolio Website', 'E-Commerce Store'];
  for (var pi = 0; pi < projects.length; pi++) {
    projectsHTML += '<div style="background:' + headerBg + ';border:1px solid ' + accent + '44;border-radius:12px;padding:24px;">' +
      '<h3 style="color:' + accent2 + ';margin-bottom:8px;">' + projects[pi] + '</h3>' +
      '<p style="color:' + fg + ';opacity:0.7;font-size:0.9rem;margin-bottom:16px;">A full-stack project built with modern technologies including React, Node.js, and AI integration.</p>' +
      '<a href="#" style="color:' + accent + ';text-decoration:none;font-size:0.85rem;">View Project &rarr;</a>' +
      '</div>';
  }

  var featuresHTML = '';
  var features = [['&#9889;','Fast & Reliable','Built for speed with 99.9% uptime guarantee'],['&#128274;','Secure','Enterprise-grade security for your data'],['&#128202;','Analytics','Deep insights with real-time dashboards'],['&#129309;','Collaboration','Work together with your team seamlessly']];
  for (var fi = 0; fi < features.length; fi++) {
    featuresHTML += '<div style="background:' + headerBg + ';border:1px solid ' + accent + '44;border-radius:12px;padding:24px;text-align:center;">' +
      '<div style="font-size:2rem;margin-bottom:12px;">' + features[fi][0] + '</div>' +
      '<h3 style="color:' + accent2 + ';margin-bottom:8px;">' + features[fi][1] + '</h3>' +
      '<p style="color:' + fg + ';opacity:0.7;font-size:0.85rem;">' + features[fi][2] + '</p>' +
      '</div>';
  }

  var pricingHTML = '';
  var plans = [['Starter','$9/mo','5 Projects, 2 Users, Basic Analytics'],['Pro','$29/mo','Unlimited Projects, 10 Users, Advanced Analytics'],['Enterprise','$99/mo','Everything + Custom Integrations + Priority Support']];
  for (var pri = 0; pri < plans.length; pri++) {
    var borderColor = pri === 1 ? accent : accent + '44';
    var popular = pri === 1 ? '<div style="background:' + accent + ';color:white;padding:4px 12px;border-radius:12px;font-size:0.75rem;margin-bottom:12px;display:inline-block;">Most Popular</div>' : '';
    var btnBg = pri === 1 ? accent : 'transparent';
    var btnColor = pri === 1 ? 'white' : accent;
    pricingHTML += '<div style="background:' + headerBg + ';border:2px solid ' + borderColor + ';border-radius:16px;padding:32px;text-align:center;min-width:200px;flex:1;">' +
      popular +
      '<h3 style="color:' + accent2 + ';">' + plans[pri][0] + '</h3>' +
      '<div style="font-size:2rem;font-weight:bold;color:' + accent + ';margin:12px 0;">' + plans[pri][1] + '</div>' +
      '<p style="color:' + fg + ';opacity:0.7;font-size:0.85rem;margin-bottom:20px;">' + plans[pri][2] + '</p>' +
      '<a href="#" style="background:' + btnBg + ';color:' + btnColor + ';border:2px solid ' + accent + ';padding:10px 24px;border-radius:8px;text-decoration:none;display:block;font-weight:bold;">Get Started</a>' +
      '</div>';
  }

  var menuHTML = '';
  var menuItems = [['Butter Chicken','\u20B9320','Rich creamy tomato gravy'],['Paneer Tikka','\u20B9280','Grilled cottage cheese'],['Dal Makhani','\u20B9220','Slow-cooked black lentils'],['Biryani','\u20B9350','Aromatic basmati rice'],['Naan','\u20B960','Fresh baked bread'],['Gulab Jamun','\u20B9120','Sweet dessert']];
  for (var mi = 0; mi < menuItems.length; mi++) {
    menuHTML += '<div style="background:' + headerBg + ';border:1px solid ' + accent + '44;border-radius:12px;padding:20px;display:flex;justify-content:space-between;align-items:center;">' +
      '<div><h3 style="color:' + accent2 + ';margin-bottom:4px;">' + menuItems[mi][0] + '</h3>' +
      '<p style="color:' + fg + ';opacity:0.7;font-size:0.8rem;">' + menuItems[mi][2] + '</p></div>' +
      '<span style="color:' + accent + ';font-weight:bold;">' + menuItems[mi][1] + '</span>' +
      '</div>';
  }

  var productsHTML = '';
  var productNames = ['Product Alpha','Product Beta','Product Gamma','Product Delta'];
  for (var ei = 0; ei < productNames.length; ei++) {
    var price = 29 + ei * 10;
    productsHTML += '<div style="background:' + cardBg + ';border:1px solid ' + accent + '44;border-radius:12px;overflow:hidden;">' +
      '<div style="height:160px;background:linear-gradient(135deg,' + accent + '44,' + accent2 + '44);display:flex;align-items:center;justify-content:center;font-size:3rem;">&#128717;</div>' +
      '<div style="padding:16px;">' +
      '<h3 style="color:' + fg + ';margin-bottom:4px;">' + productNames[ei] + '</h3>' +
      '<div style="color:' + accent + ';font-weight:bold;margin-bottom:12px;">$' + price + '.99</div>' +
      '<button onclick="alert(\'Added to cart!\')" style="width:100%;background:' + accent + ';color:white;border:none;padding:10px;border-radius:8px;cursor:pointer;font-weight:bold;">Add to Cart</button>' +
      '</div></div>';
  }

  var blogHTML = '';
  var posts = [['Getting Started with AI in 2025','June 10, 2025','A beginner-friendly guide to using AI tools for productivity and development.'],['Top 5 React Tips for Developers','June 5, 2025','Boost your React skills with these practical tips and best practices.'],['Building Your First API','June 1, 2025','Step-by-step tutorial on creating and deploying a REST API from scratch.']];
  for (var bi = 0; bi < posts.length; bi++) {
    blogHTML += '<div style="background:' + headerBg + ';border:1px solid ' + accent + '44;border-radius:12px;padding:24px;">' +
      '<p style="color:' + accent + ';font-size:0.75rem;margin-bottom:8px;">' + posts[bi][1] + '</p>' +
      '<h3 style="color:' + fg + ';margin-bottom:10px;font-size:1rem;">' + posts[bi][0] + '</h3>' +
      '<p style="color:' + fg + ';opacity:0.7;font-size:0.85rem;margin-bottom:16px;">' + posts[bi][2] + '</p>' +
      '<a href="#" style="color:' + accent + ';text-decoration:none;font-size:0.85rem;">Read More &rarr;</a>' +
      '</div>';
  }

  var bodySections = '';

  bodySections += '<section style="background:linear-gradient(135deg,' + accent + ',' + accent2 + ');padding:80px 40px;text-align:center;color:white;">' +
    '<h1 style="font-size:2.5rem;margin-bottom:16px;">' + heroTitle + '</h1>' +
    '<p style="font-size:1.1rem;opacity:0.9;max-width:600px;margin:0 auto 30px;">' + heroText + '</p>' +
    '<a href="#contact" style="background:white;color:' + accent + ';padding:12px 32px;border-radius:30px;text-decoration:none;font-weight:bold;display:inline-block;">' + heroCta + '</a>' +
    '</section>';

  if (isPortfolio) {
    bodySections += '<section id="skills" style="padding:60px 40px;background:' + cardBg + ';">' +
      '<h2 style="text-align:center;color:' + accent + ';margin-bottom:40px;font-size:1.8rem;">Skills &amp; Technologies</h2>' +
      '<div style="display:flex;flex-wrap:wrap;gap:12px;justify-content:center;max-width:800px;margin:0 auto;">' + skillsHTML + '</div>' +
      '</section>' +
      '<section id="projects" st
