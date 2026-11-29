# PortSwigger SQLi Lab 1 – SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

## 1. Objective
The goal of this lab is to exploit a SQL injection vulnerability in the product category filter to cause the application to display one or more **unreleased products** (hidden data).

## 2. Vulnerability Type
- **Type:** In-Band SQL Injection (Specifically: WHERE clause manipulation / Boolean-based bypass).
- **Context:** The user input (category) is directly concatenated into the backend SQL query.

## 3. Lab Description Analysis
The lab description provides the backend SQL query structure:
`SELECT * FROM products WHERE category = 'Gifts' AND released = 1`

**Explanation:** 
The application only wants to show products that belong to the selected category AND are released (`released = 1`). To see hidden products, we need to manipulate the query so that the `released = 1` check is ignored or bypassed.

## 4. Steps to Exploit (Burp Suite & Browser)
**Step 1:** Access the lab and select any category (e.g., "Corporate gifts").
**Step 2:** Turn on Burp Suite (Proxy -> Intercept is on) and capture the HTTP GET request. Or, simply look at the browser URL.
The request looks like this:
`GET /filter?category=Corporate+gifts HTTP/1.1`

**Step 3:** Modify the `category` parameter to inject a SQL payload.
- We insert a single quote `'` to break out of the string.
- We add `OR 1=1` to make the condition always true.
- We add `--` (SQL comment) to comment out the rest of the original query (`AND released = 1`).

**Payload:** `' OR 1=1--`

**Step 4:** URL-encode the payload if sending via browser (Burp Suite's Repeater can do this automatically or you can type it in the URL bar). 
Encoded URL: `https://[LAB-ID].web-security-academy.net/filter?category=%27%20OR%201%3D1--`

**Step 5:** Forward the request (in Burp) or hit Enter in the browser.

**Resulting SQL Query:**
`SELECT * FROM products WHERE category = '' OR 1=1--' AND released = 1`
Because `1=1` is always true, the database returns *all* products in the table, regardless of category or release status.

## 5. Evidence
*(Tamara screenshot 1 mujab)*
- The lab banner turned green with **"Solved"** and showed "Congratulations, you solved the lab!".
- The page successfully displayed all products, including hidden/unreleased ones (as seen in the first screenshot where the category name is replaced by the payload `' OR 1=1--` and all items are listed).

** 
- This was the initial state of the lab (Not Solved) which gave us the query hint.

## 6. Remediation (How to Fix)
To prevent this vulnerability, the application must not concatenate user input directly into SQL queries.
- **Use Parameterized Queries (Prepared Statements):** The query should be defined with placeholders (e.g., `WHERE category = ? AND released = 1`), and the user input should be passed as a parameter. The database will treat the input strictly as data, not executable code.
- **Input Validation:** Although not the primary fix, validating that the `category` parameter only contains expected string values (allow-listing) can add a layer of defense.

---