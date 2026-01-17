# HTTP Header Analysis Using curl (Defensive Reconnaissance)
A beginner-friendly cybersecurity lab that explores HTTP response headers using curl and Metasploit. Shows how to identify web servers, understand basic security headers, 
and assess information exposure from a defensive (blue-team) perspective.

**Objective**
To analyze HTTP response headers using curl -I in order to identify information disclosure risks and evaluate basic web server hardening from a blue-team perspective.

**Tool Used**
curl

**Command Executed**
curl -I http://51.79.230.19

**Observed Response Headers**
HTTP Status: 200 OK
Web Server: Apache (version hidden)
Cache-Control: no-cache, no-store, must-revalidate
Content-Type: text/html
Content-Length: 163 bytes

**Analysis**
The server successfully responds to HTTP requests, confirming port 80 is active.
Apache server version and OS details are deliberately hidden, reducing fingerprinting risk.
Strong cache-control directives prevent sensitive content from being stored by clients.
No unnecessary headers such as X-Powered-By are exposed.
The small content length suggests a minimal landing or placeholder page.
Security Assessment
The target demonstrates basic web server hardening with minimal information leakage.
No immediate vulnerabilities are identifiable from header analysis alone.

**Defensive Recommendations**
Enforce HTTPS and redirect HTTP traffic
Implement additional security headers:
Content-Security-Policy
X-Frame-Options
X-Content-Type-Options
Regularly audit exposed services

HTTP header inspection usingcurl -I is an effective low-noise reconnaissance technique. In this case, it confirms a hardened Apache configuration with no direct exploit vectors visible at the header level.
