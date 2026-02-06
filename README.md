# API_Security_Testing_Report_Task13.pdf
# API Security Testing Report

## API Tested
ReqRes Public API (https://reqres.in)

## Tool Used
- Postman Web (Browser-based)

## Tests Conducted
- Authentication testing
- Authorization testing
- Input validation
- Rate limiting

## Findings

### Authentication
- Valid credentials returned token (200 OK)
- Invalid credentials rejected (400)

### Authorization
- User data accessible by modifying user ID
- No ownership verification detected

### Input Validation
- Malicious input accepted without sanitization

### Rate Limiting
- No rate limiting observed

## OWASP API Top 10 Mapping
- API1: Broken Object Level Authorization
- API2: Broken Authentication
- API4: Lack of Rate Limiting

## Conclusion
The API demonstrates common security misconfigurations that could lead to data exposure.
