
## Description

SSRF flaws occur whenever a web application is fetching a remote resource without validating the user-supplied URL. It allows an attacker to coerce the application to send a crafted request to an unexpected destination, even when protected by a firewall, VPN, or another type of network access control list (ACL).

## How to Prevent

Developers can prevent SSRF by implementing some or all the following defense in depth controls:

### **From Network layer**

- Segment remote resource access functionality in separate networks to reduce the impact of SSRF
    
- Enforce “deny by default” firewall policies or network access control rules to block all but essential intranet traffic.

### **From Application layer:**

- Sanitize and validate all client-supplied input data
    
- Enforce the URL schema, port, and destination with a positive allow list
    
- Do not send raw responses to clients
    
- Disable HTTP redirections
    
- Be aware of the URL consistency to avoid attacks such as DNS rebinding and “time of check, time of use” (TOCTOU) race conditions

### **Additional Measures to consider:**

- Don't deploy other security relevant services on front systems (e.g. OpenID). Control local traffic on these systems (e.g. localhost)
    
- For frontends with dedicated and manageable user groups use network encryption (e.g. VPNs) on independent systems to consider very high protection needs