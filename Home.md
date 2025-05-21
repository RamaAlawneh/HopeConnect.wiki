<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Overview – HopeConnect API Project</h1>
<p><strong>Project Name:</strong> HopeConnect</p>
<p><strong>Description:</strong><br>
HopeConnect is a backend API platform developed to support orphaned children in Gaza after the war. It connects donors, sponsors, volunteers, and NGOs with orphanages, enabling transparent and efficient donations, sponsorships, and volunteer services.</p>
<p><strong>Primary Goal:</strong><br>
To ensure that orphaned children receive proper support (education, healthcare, food, shelter) through a transparent, secure, and scalable digital system.</p>
<p><strong>Target Users:</strong></p>
<ul>
<li>
<p><strong>Admin:</strong> Manages system data, tracks donations, views reports, and handles NGO partnerships.</p>
</li>
<li>
<p><strong>Volunteer:</strong> Registers to offer skills/services and view task assignments.</p>
</li>
<li>
<p><strong>Sponsor (Donor):</strong> Sponsors orphans, donates funds or items, and tracks the impact of contributions.</p>
</li>
</ul>
<p><strong>Key Features:</strong></p>
<ul>
<li>
<p>User registration and role-based access.</p>
</li>
<li>
<p>Orphan profile management with health/education data.</p>
</li>
<li>
<p>Real-time updates and progress tracking for sponsored children.</p>
</li>
<li>
<p>Donation and sponsorship management with transparent tracking.</p>
</li>
<li>
<p>Volunteer registration and matching with tasks from orphanages.</p>
</li>
<li>
<p>Integration with NGOs and humanitarian organizations.</p>
</li>
<li>
<p>Emergency support system and notifications.</p>
</li>
<li>
<p>Revenue model via small transaction fees.</p>
</li>
<li>
<p>External API integration to show NGO partners on Google Maps.</p>
</li>
</ul>
<hr>
<h1> Architecture – System Design</h1>
<p><strong>Architecture Overview:</strong><br>
The system follows a layered architecture based on the MVC pattern:</p>
<pre><code>Client (Postman)
    ↓
Express.js Routing Layer
    ↓
Controller (Handles requests)
    ↓
Model (Interacts with MySQL database)
    ↓
Database (MySQL)
</code></pre>
<p><strong>Key Components:</strong></p>
<ul>
<li>
<p><strong>Frontend:</strong> Postman is used as the frontend interface for interacting with the API.</p>
</li>
<li>
<p><strong>Backend:</strong> Node.js with Express.js framework.</p>
</li>
<li>
<p><strong>Database:</strong> MySQL relational database with models for: orphan, partner, transaction, volunteer, admin, feedback, logistics, emergency, donation, sponsorship, notification, and user.</p>
</li>
</ul>
<p><strong>Route Structure (RESTful):</strong></p>
<ul>
<li>
<p><code inline="">/api/orphans</code> – CRUD for orphan data</p>
</li>
<li>
<p><code inline="">/api/transactions</code> – Handles donations and applies revenue model logic</p>
</li>
<li>
<p><code inline="">/api/partners</code> – Manage NGOs and partner data</p>
</li>
<li>
<p><code inline="">/api/volunteers</code> – Volunteer registration and task assignments</p>
</li>
<li>
<p><code inline="">/api/emergencies</code> – Manage emergency donation campaigns</p>
</li>
<li>
<p><code inline="">/api/admins</code>, <code inline="">/api/feedback</code>, <code inline="">/api/logistics</code>, <code inline="">/api/notifications</code>, <code inline="">/api/sponsorships</code>, <code inline="">/api/users</code>, <code inline="">/api/donations</code></p>
</li>
</ul>
<p><strong>External API Integration:</strong></p>
<ul>
<li>
<p>Google Maps API was used to visually display NGO/partner locations on a map, enhancing credibility and transparency for donors and users.</p>
</li>
</ul>
<p><strong>Example Flow (Transaction):</strong></p>
<ol>
<li>
<p>Sponsor submits donation request.</p>
</li>
<li>
<p>Server processes request, calculates 5% transaction fee.</p>
</li>
<li>
<p>Stores transaction in database.</p>
</li>
<li>
<p>Data is accessible to admins and sponsors.</p>
</li>
</ol>
<hr>
<h1> Technology Stack – Tools &amp; Justification</h1>

Technology | Purpose | Justification
-- | -- | --
Node.js | Backend runtime | Efficient, event-driven server handling for large volumes
Express.js | Web framework | Simple and fast RESTful API development
MySQL | Relational database | Structured schema with strong data integrity
Postman | API testing + pseudo frontend | Used to simulate API requests and test all functionalities
Google Maps API | External data visualization | Displays partner NGO locations to boost trust and usability
Visual Studio Code | Code editor | Development environment for writing and testing code
Git + GitHub | Version control + Wiki | Organize project, track changes, and write documentation


<p><strong>Notes:</strong></p>
<ul>
<li>
</li>
<li>
<p>All features listed in the project structure have been implemented through modular route-model-controller pattern under the <code inline="">/models</code> and <code inline="">/routes</code> folders.</p>
</li>
</ul>
<hr>
<blockquote>
<p>This documentation serves as the foundation for understanding the HopeConnect platform. More sections such as API Reference, Testing Strategy, and Partner Integration will follow in subsequent Wiki pages.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>