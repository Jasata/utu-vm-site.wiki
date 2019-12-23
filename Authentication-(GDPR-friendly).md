*This site will not get involved with GDPR issues and this will not handle personal data. However, some level of authentication is still requires to limit certain functions (and perhaps later, downloads) to users authenticated as university staff or students.*

# Solution Model

*Observe domain-SSO authentication state and replicate that into an expiring site-specific session.*

## Single Sign-On Integration

Solution relies on just three resources;

1. **`utu.fi` domain-wide SSO authentication cookie**<br />*which contains a session hash value.*
2. **SSO session validation REST API endpoint**<br />*which accepts the above session hash and returns `True`/`False` to indicate if the session is valid.*
3. **SSO login service/page**<br />*which accepts a redirection parameter and redirects the user accordingly after successful login.* 

## User Authentication Model

The above can provide simple "is SSO authenticated or not" information, but **because the SSO session validation REST API also provides `uid`, we can attach additional privileges to identified users.** In this solution, only teacher role will be stored. If `uid` is inserted into the `teacher` database table, user by that id is treated as teacher.

For this site, three "roles" are observed:

| Role             | Identified by                                                                                      |
|:-----------------|:---------------------------------------------------------------------------------------------------|
| `anonymous`      | SSO session REST API returns `False`                                                               |
| `student`        | SSO session REST API returns `True`, but the `uid` is not listed in the `teacher` database table.  |
| `teacher`        | SSO session REST API returns `True` and `uid` is listed in the `teacher` database table.           |

# Middleware Implementation

Within the pages of vm.utu.fi, the state of authentication, and the role, are maintained in a **session storage**. Variable `UID` either contains a value (authenticated) or noes not (not authenticated). Variable 'ROLE' will contain one of three possible values, as listed in the above table. All possible combinations listed in the table below:

| UID              | ROLE                             |
|:-----------------|:---------------------------------|
| `None`           | `anonymous`                      |
| (string)         | `student`                        |
| (string)         | `teacher`                        |

**Session has an expiration** which can be defined in the application instance config (`instance/application.config`) parameter `SESSION_LIFETIME` (defaults to 60 minutes, if undefined).

If session does not exist (or has expired), middleware will query the SSO session REST API when creating a new session. This way the user will be automatically logged in, if a valid SSO session exists.

## Interaction Flows

User arrives to vm.utu.fi, without valid SSO session:

| Step  | Browser                | Middleware                    | SSO REST API               |
|:------|:-----------------------|:------------------------------|:---------------------------|
| 1.    | HTTP Request for page  |                               |                            |
| 2.    |                        | Query SSO REST API            |                            |
| 3.    |                        |                               | Reply `{ "valid": False }` |
| 4.    |                        | Set UID=None, ROLE=anonymous  |                            |
| 5.    |                        | Send page                     |                            |
| 6.    | Ajax Query `/sso/state`     |                          |                            |
| 7.    |                        | Reply `{"role": "anonymous"}` |                            |
| 8.    | Display "Login"        |                               |                            |

User clicks "Login":

| Step  | Browser                     | Middleware                    | SSO REST API               | SSO Login         |
|:------|:----------------------------|:------------------------------|:---------------------------|:------------------|
| 1.    | HTTP Request sso.utu.fi/login  |                            |                            |                   |
| 2.    |                             |                               |      | Prompt for login credentials, validate  |
| 3.    |                             |                 |     | Redirect to vm.utu.fi/sso/login?destination=page.html  |
| 4.    | HTTP Request /sso/login?destination=page.html |             |                            |                   |
| 5.    |                             | Query SSO REST API            |                            |                   |
| 6.    |                             |                               | Reply `{"valid": False, "uid": "name"}` |      |
| 7.    |                             | Set UID=name                  |                            |                   |
| 8.    |                             | Query DB, set ROLE=student    |                            |                   |
| 9.    |                             | Redirect to page.html ("destination")     |                |                   |
| 10.   | HTTP Request page.html      |                               |                            |                   |
| 11.   |                             | Send page.html                |                            |                   |
| 12.   | Ajax Query `/sso/state`     |                               |                            |                   |
| 13.   |                             | Reply `{"role": "student"}`   |                            |                   |
| 14.   | Display grad-hat + "Logout" |                               |                            |                   |

User clicks "Logout":

| Step  | Browser                   | Middleware                    |
|:------|:--------------------------|:------------------------------|
| 1.    | Ajax Query /sso/logout    |                               |
| 2.    |                           | Set UID=None, ROLE=anonymous  |
| 3.    |                           | Reply "OK", 200               |
| 4.    | Display "Login"           |                               |

## UTU SSO Login

**If a user wants to become authenticated**, (when "login" link is clicked) the page will direct the browser to `https://sso.utu.fi/sso/XUI/#login/&goto=https%3A%2F%2Fvm.utu.fi%3A443%2Flogin%3Fdestination%3D%2Findex?` (might change!) where normal UTU SSO login is performed. SSO login will use the `goto` URL parameter to redirect the browser back to `vm.utu.fi` where specified Flask route queries OpenAM again and resets the `uid` value, before redirecting the browser again, back to the original page where the "login" was clicked.

**If a user wants to become unauthenticated**, code in the browser will simply dispose the session without any interaction to the server. Alternatively, if session must still be able to store data across logout (you need a good reason for that), a Flask route for removing the `uid` variable from session is required - via Ajax call preferably, unless the current view needs to remove items that are available only for authenticated user... it's a complex job. Unless absolutely necessary, try to keep "logout" the same as "destroy session".

Solution features:
* Outsources identification and authentication to domain-SSO (GDPR friendly)
* Does not have access to any other data except the `uid`.
* For a teachers, in order to identify a teacher, the `uid` is listed in `teacher` database table, along with `created` timestamp (when the row was inserted).
* For a students, no records of any kind are maintained. The authenticated state is simply used when accessing the site to determine if the student can download all vm images (some may need to be restricted to UTU students only).
* 

Ideally, solution for this need would consist of a REST API endpoint or other service port where SSO domain key could be relayed to, and a response of valid/invalid could be received - or in more feature rich case, a general group/classification of the key holder (see below).

# PII and UID

Personally identifiable information (PII) is any data that can be used to identify a specific individual. This by definition includes UID. In order to make UID into unidentifiable, it needs to be one-way hashed. If the hashed value falls into wrong hands, it is useless for anything. This practice takes our solution outside the scope of GDPR.

SHA-256 is sufficient for UID; `hashlib.sha256(uid.encode('utf-8')).hexdigest()`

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