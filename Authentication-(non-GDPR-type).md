This site will not get involved with GDPR issues and this will not handle personal data. However, some level of authentication is still requires to limit certain functions (and perhaps later, downloads) to university staff and students.

# Authentication Model

Ideally, solution for this need would consist of a REST API endpoint or other service port where SSO domain key could be relayed to, and a response of valid/invalid could be received - or in more feature rich case, a general group/classification of the key holder (see below).

# User Groups

Course Virtualization users can be classified in the following way:

1. **Teachers and staff**<br />
   Privileges to upload images
2. **Students of Turku University**<br />
   This group could be subdivided into faculties, but for now, such granularity is not considered necessary.
3. **Open University Students**<br />
   These students may not have a record in SSO or LDAP services (pending confirmation from IT-Services), but are still to be allowed to access resources that may be under campus licenses.
4. **Education Export Students**<br />
   Students of another university, to where courses have been exported. There are *plans* to have all these students registered in SSO, but when that actually gets done is anyone's guess... For these students, we may have to resort to onetime passwords.
5. **Everyone else**<br />
   This service should not be considered closed for the public. In fact, I my self have ambitions to compose and release fully self-contained self-study packages in a form of preprogrammed virtual machine instance. These should be freely downloadable by anyone.

# Easy Authentication Options

Pending comments from IT-Services, one potential self-help solution can be seen; LDAP. It should not be difficult to create a login form and match the given credentials to the record database, gain *hit or miss* result and proceed either as "authenticated" or "unauthenticated". This idea, however, still needs little exploration into the LDAP records and their contents... Lauri needs to be consulted, having previously done multiple LDAP based solutions for different kinds of needs.