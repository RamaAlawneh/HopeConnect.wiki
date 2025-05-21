<html>
<body>
<!--StartFragment--><html><head></head><body><h1> API Documentation (Selected Sections)</h1>
<h2> /api/logistics</h2>

Method | Endpoint | Description | Request Body | Success Response
-- | -- | -- | -- | --
GET | /api/logistics | Get all logistics records | — | 200 OK
GET | /api/logistics/:id | Get logistics by ID | — | 200 OK or 404
POST | /api/logistics | Create new logistics item | { item, quantity, location } | 201 Created
PUT | /api/logistics/:id | Update logistics | { ...fields } | 200 OK
DELETE | /api/logistics/:id | Delete logistics record | — | 200 OK


<hr>
<h1> Testing Strategy (Selected Modules)</h1>
<h2>Logistics Module</h2>
<ul>
<li>
<p>✅ <code inline="">GET /api/logistics</code> returns all records.</p>
</li>
<li>
<p>✅ <code inline="">GET /api/logistics/5</code> returns item with ID=5.</p>
</li>
<li>
<p>❌ <code inline="">GET /api/logistics/999</code> returns 404 if not found.</p>
</li>
<li>
<p>✅ <code inline="">POST /api/logistics</code> with valid body creates item.</p>
</li>
<li>
<p>❌ <code inline="">POST /api/logistics</code> with missing fields returns 500.</p>
</li>
<li>
<p>✅ Manual tested using Postman.</p>
</li>
</ul>
<h2>Emergency Module</h2>
<ul>
<li>
<p>✅ <code inline="">GET /api/emergencies</code> returns list.</p>
</li>
<li>
<p>✅ <code inline="">POST /api/emergencies</code> with valid fields returns 201.</p>
</li>
<li>
<p>✅ <code inline="">PUT /api/emergencies/2</code> updates existing emergency.</p>
</li>
<li>
<p>❌ <code inline="">GET /api/emergencies/invalidID</code> returns 404.</p>
</li>
</ul>
<h2>Partner Module</h2>
<ul>
<li>
<p>✅ <code inline="">GET /api/partners</code> lists partners.</p>
</li>
<li>
<p>✅ <code inline="">POST /api/partners</code> adds new partner.</p>
</li>
<li>
<p>✅ <code inline="">PUT /api/partners/1</code> updates partner.</p>
</li>
<li>
<p>❌ <code inline="">DELETE /api/partners/99</code> on non-existent ID returns 404.</p>
</li>
</ul>
<h2>Transaction Module</h2>
<ul>
<li>
<p>✅ <code inline="">POST /api/transactions</code> adds and calculates fee.</p>
</li>
<li>
<p>✅ <code inline="">GET /api/transactions/user/1</code> returns filtered list.</p>
</li>
<li>
<p>✅ <code inline="">DELETE /api/transactions/3</code> deletes transaction.</p>
</li>
<li>
<p>❌ <code inline="">PUT /api/transactions/invalid</code> returns error.</p>
</li>
</ul>
<p><strong>Tools Used:</strong></p>
<ul>
<li>
<p>Postman for manual testing.</p>
</li>
<li>
<p>HTTP response status and body manually verified.</p>
</li>
<li>
<p>Testing scenarios written and executed for each route.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>