# Azure - Conditional Access policy

It contains:
- Signals: Which fetch info about the target machine needing to get access to the Azure platform. Azure uses this information to make decision about whether to grant access or not.
- Signals can be anything from human identities, Entra ID, agent info, system info, configurations, compliances, security controls, endpoints access/restrictions, antivirus.
- Decision: Azure performs correct validations based on the info collected by signals. It checks for the access policy if the user should be granted partial/full access or not.
- Enforcement: Azure finally grants or blocks the access based on the decisions taken in the previous step.

Conditional Access Policy (CAP): 
- This makes the zero trust exist in Azure environment.
- Triggered after post authentications. We can say part of Authorization.
- If MFAs are not configured, then CAP comes in play by default and blocks the access.

### Legacy APIs
- They are used to enum CAP
- Using this APIs we can fetch the configs for CAP, rules defined in CAP policy, etc.
- These are very old APIs provided by Microsoft by are not maintained used to interact with Azure in past times.
- These are done via CLI only.
- Issue is that low privileged users also get all access(full access) to view all configs.
- Only a valid authenticated user is required no need to be  a privileged user.
- Microsoft has told that they will patch it in sept 2025

Permissions:
- Used to gain info of users, CAP, DI, etc.
- Policy.ReadWrite.ConditionalAccess
- Policy.Read.All
- User.Read.All
- MFAs are made mandatory for all users in Azure AD. So hacking those accounts are difficult.
- But usually MFAs are not applied on applications, PAM apps, automated backups account, HR management accounts, service accounts, etc.
- So gain access of those such privileged accounts.

Turnaround for CAP policy:
- Square X browser extension - used to spawn browser with fake specified location without using VPN.
- VPNs also can be used to bypass location access policy
- Proxy jump servers (dropbox) can can be used to bypass get access to this and pt done
- To bypass device filters if only access to android devices - user agent switcher in browser dev tools.
- For compliant device (only allowed devices) - Done via Intune
- Default config in Azure - InDevice Settings 
- Pytune application to register a device to entra - Done using RoadTX tool - It does bypassing of CAP by spawning fake configs and tagging any machine as compliant.
- No need of portal, an login to access to CLI/ teams/ office apps
- Resources - dirkanm

### Exploiting OIDC
 - set up self IDP



https://skelmis.co.nz/posts/file-faking/