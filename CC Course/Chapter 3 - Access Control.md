# ***Module 1***

A control is a safeguard or countermeasure designed to preserve Confidentiality, Integrity and Availability of data.

A subject is the initiator of a request for service; therefore, a subject is referred to as “active.”

We are looking at all access permissions including building access, access to server rooms, access to networks and applications and utilities. These are all implementations of access control and are part of a layered defense strategy, also known as defense in depth, developed by an organization.

Defense in depth describes an information security strategy that integrates people, technology and operations capabilities to establish variable barriers across multiple layers and missions of the organization. It applies multiple countermeasures in a layered fashion to fulfill security objectives. 

The Principle of Least Privilege is a standard of permitting only minimum access necessary for users or programs to fulfill their function. Users are provided access only to the systems and programs they need to perform their specific job or tasks. 

Privileged accounts are those with permissions beyond those of normal users, such as managers and administrators. 

Segregation of duties is based on the security practice that no one person should control an entire high-risk transaction from start to finish. Segregation of duties breaks the transaction into separate parts and requires a different person to execute each part of the transaction.
It is possible, of course, that two individuals can willfully work together to bypass the segregation of duties, so that they could jointly commit fraud. This is called collusion.
Another implementation of segregation of duties is dual control. This would apply at a bank where there are two separate combination locks on the door of the vault. Some personnel know one of the combinations and some know the other, but no one person knows both combinations. Two people must work together to open the vault; thus, the vault is under dual control.

The two-person rule is a security strategy that requires a minimum of two people to be in an area together, making it impossible for a person to be in the area alone.
Many access control systems prevent an individual cardholder from entering a selected high-security area unless accompanied by at least one other person. Use of the two-person rule can help reduce insider threats to critical areas.

# ***Module 2***

Physical access controls are items you can physically touch. They include physical mechanisms deployed to prevent, monitor, or detect direct contact with systems or areas within a facility.

Types of Physical Access Controls:
1) Badge Systems and Gate Entry
2) Environmental Design
3) Biometrics
	1. Physiological form
	2. Behavioral form

# ***Module 3***

Logical access controls are electronic methods that limit someone from getting access to systems, and  sometimes even to tangible assets or areas. Types of logical access controls include: 
- Passwords
- Biometrics (implemented on a system, such as a smartphone or laptop)
- Badge/token readers connected to a system

In Discretionary access control (DAC), the policy specifies that a subject who has been granted access to information can do one or more of the following:
- Pass the information to other subjects or objects 
- Grant its privileges to other subjects 
- Change security attributes on subjects, objects, information systems or system components 
- Choose the security attributes to be associated with newly created or revised objects; and/or 
- Change the rules governing access control; mandatory access controls restrict this capability 
Most information systems in the world are DAC systems. In a DAC system, a user who has access to a file is usually able to share that file with or pass it to someone else. This grants the user almost the same level of access as the original owner of the file. Rule-based access control systems are usually a form of DAC. 

A mandatory access control (MAC) policy means that only properly designated security administrators, as trusted subjects, can modify any of the security rules that are established for subjects and objects within the system.

Role-based access control (RBAC) sets up user permissions based on roles.