Link: https://trainingportal.linuxfoundation.org/learn/course/developing-secure-software-lfd121/introduction/course-information-1

1 - [Department of Defense
Risk, Issue, and Opportunity Management Guide
for Defense Acquisition Programs](https://acqnotes.com/wp-content/uploads/2017/07/DoD-Risk-Issue-and-Opportunity-Management-Guide-Jan-2017.pdf)


Security must adapt because the environment around your software is always changing:

• The ways your software is used changes.
• New vulnerabilities are discovered.
• Platforms, libraries, and dependencies are updated.
• Laws, company policies, and business goals shift.
Software that was secure a year or five years ago may not be adequate today.

> There is no single magic mechanism to make software secure. Security must be considered continuously throughout software development and deployment. This approach, called defense in breadth

> We already noted that ``least privilege`` is an important secure design principle. The basic idea is that each user (human or program) should operate using the fewest privileges possible. In general, don’t allow reading or writing of information unless you need to do that for that user.

In this course, you’ll learn the security fundamentals needed to develop software that is more resilient to attack. These concepts apply to both open source and proprietary software, with practical guidance you can apply to real-world projects.

You’ll explore how secure design choices help prevent common attacks, limit damage when issues occur, and support faster, more effective responses to vulnerabilities.

# Requirements, Design and Reuse - Overview
security requirements: 
- Confidentiality: users are only allowed to read the information they are authorized to read.
- Integrity: users are only allowed to modify the information they are authorized to modify. Modification includes additions, changes, and deletions.
- Availability: the software continues working even while under attack

Identification & Authentication (I&A)
Require users to identify themselves and prove (authenticate) their identity before doing anything that requires authorization.

Authorization
Determine what that user is allowed (authorized) to do before deciding to do it.

Auditing (Logging)
Record important events to help detect and recover from attacks.

-------------

Trustworthy
A trustworthy component is worthy of being trusted for a particular purpose.


Trust
Trust is a decision to depend on something for some purpose. You should only trust things with adequate evidence of being trustworthy. Security vulnerabilities often occur when trust is placed in something that isn’t actually trustworthy.


Untrusted User
An untrusted user is one you don’t completely trust. Any data from such a user should be handled carefully, because that user might be an attacker.

-------------------------
*Privacy Requirements - to collect telemetry*

Software sometimes includes functionality to collect telemetry data, that is, data about how the software is used or performing. Telemetry data is often collected through a “phone home” mechanism built into the software itself, where the software sends this data elsewhere.

- Collect only relevant and necessary information needed to perform 
- Explain, at the time of collection, why the information is needed and how it will be used.
- Ensure that records are used only for their stated purpose, or seek permission before using them for another reason.
- Provide safeguards to protect records from unauthorized access or disclosure.
- Allow individuals to view the records kept about them and provide an opportunity to correct any inaccuracies.

Transparency and Control
End users should have full awareness of what data may be sent to which parties (including the vendor) when they use the software and the ability to control that transfer of data.
Ideally, users can:

Know what data is being sent

Understand who receives it

Decide whether it should be shared

*Risk Management Process*

1. Risk Planning
Determine your project’s risk management process.

2. Risk Identification
Identify what might go wrong. Look for similar projects. What risks or problems did they encounter?

3. Risk Analysis
Assess each risk by estimating two attributes:

Likelihood — How probable is the event?

Severity — How serious would its impact be?

4. Risk Handling
Acceptance (& Monitoring)
The risk is accepted, but monitored and communicated to stakeholders, including users. This is reasonable if the likelihood or severity of the risk is low.

    * Avoidance
    The risk is eliminated by making a change that removes its cause or impact. 

    For example, you might:

    choose not to collect certain data, so it cannot later be exposed. 

    Use a programming language that prevents certain types of vulnerabilities altogether.

    * Transfer
    The risk is transferred to someone else (e.g., buying insurance, or changing the system so that another component has that risk and its developers accept it). For example, instead of taking on the risks of bad identification & authentication (I&A), depend on some existing system to do I&A.

    * Control
    There is no single way to do this, so instead, you must continuously reduce likelihood and severity throughout software development and deployment until the risks are acceptable.

    For example, you might:

    Training developers on common coding mistakes that lead to vulnerabilities.

    Using secure design practices, safer programming languages, and vetted APIs.

    Applying tools and peer reviews to detect issues early.

    * Risk Monitoring
    Determine how the risks have changed over time. Your goal is to “burn down” your risk, continuously lowering its likelihood or severity to acceptable levels.

# least privilege
* Web-Based Applications
Never allow users to access internal or sensitive server files directly through a web browser.

    Key Concepts
    - DOCROOT (Document Root): The directory from which the web server serves public files.
    - Sensitive files: Configuration files, database credentials, API keys, environment variables (.env), and internal include files.
    - File exposure: Attackers may access sensitive information if these files are publicly available.

    Security Best Practices
    - Keep configuration and sensitive files outside the DOCROOT.
    - Restrict direct access to internal files.
    - Never expose passwords, API keys, or database credentials.
    - Configure the web server (Nginx/Apache) to deny access to sensitive files.
    - Only expose files that users actually need to access.


* System Configuration Files: 
By default, users should not be allowed to write system configuration files (e.g., system files in /etc on Linux and Unix). Whenever practical, consider preventing reads by normal users as well.
System administrators often put passwords and keys in configuration files. If there are reasons to give broader read permissions to some of the system configuration information (e.g., in /etc), consider creating a system configuration directory instead of a system configuration file where the directory name conventionally ends in 

* External APIs
When implementing an external API (such as REST or GraphQL), don’t provide write operations unless you expect it to be used. If you allow writes, limit who can perform them.

* Common Pitfalls 
These oversights can leave programs running with unnecessary rights, increasing the damage if an attacker exploits them.


# Insecure Design: Client-Side HTML Input Validation

An attacker can easily send a much longer input. You cannot depend on the web browser to do any security-relevant checking for you if the attacker could control or replace the web browser.


# Insecure Design: Client-Side JavaScript/WASM Input Validation
A related and common insecure design occurs when code is sent to web browsers, such as JavaScript or WebAssembly (WASM), and that code performs security checks before sending data to a server.
In most situations, the attacker controls the web browser while the server remains under your control. Because of this, you cannot trust anything the browser does

# Secure Design: Input Validation on an Environment You Can Trust
You can use JavaScript securely; you just need to do it correctly. You can send JavaScript to the client, and you can do some security-relevant checks in the browser (say, to give quick feedback). In this common case, you have to do all security-related input checks in the servers, even if some of the checks were supposed to be done on the client and are now being "redone"

# Insecure Design: Mobile Application with Client-Side Checking
We cannot assume that any security checks performed in the mobile application will actually occur. An attacker can modify the mobile application, or even create a new one, to bypass the checks entirely.

# Insecure Design: Client Application Depending on an Untrusted Server
Don’t be confused; the message is not "server good, client bad". The issue is that in almost all cases, any code you need to trust must run in an environment you can trust.

> In short, any code you need to trust must run in an environment you can trust, not on a system potentially controlled by an attacker. (browser, app use side etc)

# Direct Database Access
A database that is directly accessible via the network for use by a client application (web browser, mobile app, etc.). This can be secure, but you must ensure that all operations the user is allowed to perform are authorized.
In many systems, you can control this with the SQL GRANT command. However, it is often better (or necessary) to mediate access using a program instead of providing direct access to the database.

# Network Channels
A network communication channel that an attacker can hijack. Properly implemented TLS connections (such as https:) and SSH resist hijacking; most other channels do not.

# Other Design Principles: Hardening, Secrecy, and Trust
- Harden the System
Defects happen! But they don’t need to turn into vulnerabilities. Instead, try to design your system so that a single defect is less likely to result in complete compromise.
This idea is an application of the least privilege principle, but if you focus on making the system hard to subvert even when defects exist, you may identify other 
steps you can take. 

- Keep Secrets Secret
- Trust Only Trustworthy Channels
- Separate Data from Control

# Reusing External Software
> rever esse tópico

you normally reuse lots of other software. This may include an operating system, a container runtime, frameworks, libraries, extensions, plug-ins, themes, and so on. 

- An OSS project that has earned an OpenSSF Best Practices badge
- An OSS project with multiple contributors active within the past year

If you download and install a subverted version of reused software, that could lead to serious security issues. To reduce the risk, you need to make sure you get the correct version of the software and install it in a trustworthy way.

1. Check for common misleading name changes. It is easy to switch between dash (–) and underscore (_). One (1) and lowercase L (l) look similar, as do zero (0) and capital O (O).
2.  Check how popular the package is. Generally, the more popular version is the correct version.
3. Check the package release date. The older one is often the legitimate version
4. Download directly from the main site or a redistribution site you trust
5. Use https: (TLS) to download the software instead of http
6. Consider downloading the software, but waiting a few days before installing, after verifying that nothing has changed.
7. Avoid using pipe-to-shell commands (e.g., curl … | sh) to download and install software.

