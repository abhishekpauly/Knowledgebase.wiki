# API Concepts | Nov 25 

| Topic | What You Learned | How to Use This in an API Audit |
|-------|------------------|----------------------------------|
| Status Codes — Families | 1xx info, 2xx success, 3xx redirect, 4xx client error, 5xx server error | Verify correct categories are used. No 200 for errors; no 500 for client issues. |
| Success Codes (2xx) | 200 OK, 201 Created, 204 No Content | Check correct use: POST → 201, DELETE/PUT → 204 if no body. |
| Client Errors (4xx) | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 422 Unprocessable Entity | Audit correct differentiation (400 vs 422, 401 vs 403). |
| Server Errors (5xx) | 500 Internal Error, 503 Unavailable | Ensure these are rare: fix places where 500 hides validation errors. |
| Redirects (3xx) | 301 Permanent Redirect, 302 Temporary Redirect | Audit: moved endpoints should return 301/302 instead of 404. |
| Endpoint Structure | Base URL + Resource Path + Method + Parameters | Ensure endpoints follow predictable patterns consistently. |
| Path Params | Identify specific resource: `/users/123` | Validate path params are used only for identity (never for search). |
| Query Params | Filtering, sorting, searching: `?limit=10&status=active` | Check filters/search always use query params, not path/body. |
| Identity vs Search | ID = location (path), search = filter (query) | Find misdesigned endpoints like `/users/email/john@gmail.com`. |
| Stability of IDs | Emails are not stable IDs; UUIDs or numeric IDs are | Audit: ensure no PII (emails/phones) in URL paths. |
| `/me` Pattern | Safe alias for authenticated user | Used to avoid exposing user UUIDs or PII in endpoints. |
| Pagination Styles | Limit–Offset, Page-based, Cursor-based | Verify correct pagination depending on data nature/size. |
| Limit–Offset | `limit=10&offset=20` = skip 20, show next 10 | Good for small tables; avoid for dynamic feeds. |
| Cursor Pagination | `cursor=LAST_ID&limit=20` | Required for large, dynamic datasets (feeds, logs, transactions). |
| Action Endpoints | `/orders/123/cancel` (correct) vs `/cancelOrder/123` (wrong) | Ensure verbs are not used in paths; actions go under resources. |
| REST Naming | Collections plural (`/users`), items singular (`/users/123`) | Check consistent naming across all teams/APIs. |

---

# How to Use This for Enterprise API Audits

### Endpoint Correctness
- Endpoints should be noun-based  
- Sub-resources instead of verbs  

### Path vs Query Param Usage
- Path → identity  
- Query → filters/search  

### Pagination
- Cursor for dynamic/large data  
- Offset for small/static data  

### Status Codes
- Predictable 2xx/3xx/4xx/5xx  
- No 200 with error body  
- No 500 for client mistakes  

### Security
- No PII (emails, phone numbers) in URL paths  
- Use `/me` when appropriate  
- Avoid exposing sensitive IDs unnecessarily  

### Consistency
- Patterns must be applied uniformly  
- Avoid one-off or legacy exceptions  

