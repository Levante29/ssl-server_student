# ssl-server_student

Project Overview

Artemis Financial is a financial consulting company that wanted to improve the security of its software application. The company hired Global Rain to identify potential vulnerabilities and improve the application's security. My role was to review the existing application, identify security risks, and implement changes that would help protect sensitive information and establish secure communications.

1. What did you do well when identifying software security vulnerabilities? Why is secure coding important?

I think I did well identifying potential vulnerabilities by reviewing the application's dependencies and using OWASP Dependency-Check to scan for known security issues. The scan identified several vulnerabilities in older libraries, which helped me better understand how third-party dependencies can introduce security risks. Secure coding is important because it helps protect sensitive information, reduces the risk of attacks, and builds trust with customers. For a financial company like Artemis Financial, maintaining that trust is especially important.

2. Which part of the vulnerability assessment was challenging or helpful?

One of the more challenging parts was getting OWASP Dependency-Check to run successfully. I ran into some issues during the scanning process, but troubleshooting them helped me become more familiar with Maven and the dependency-check tool. I also found it helpful to review the vulnerability report because it showed me how an application can run correctly while still containing security risks.

3. How did you increase layers of security? What would you use in the future?

I improved the application's security by implementing HTTPS using a self-signed certificate generated with Java Keytool. I also added a SHA-256 checksum endpoint to help verify data integrity. These changes helped me understand how encryption and hashing serve different purposes. In the future, I would use tools like OWASP Dependency-Check, along with code reviews and security testing, to identify vulnerabilities and determine which issues should be addressed first based on their severity and potential impact.

4. How did you make sure the application was functional and secure?

After making changes to the application, I ran it locally in Eclipse and verified that the HTTPS connection was working correctly. I also tested the SHA-256 checksum and independently verified the result using the terminal. After refactoring the application, I ran another dependency scan to check for security vulnerabilities. The scan completed successfully but identified 16 vulnerable dependencies, including older Spring and Tomcat components. This showed me that even when an application functions correctly, there can still be security issues that need to be addressed.

5. What resources, tools, or coding practices did you find helpful?

Some of the tools I found most helpful were Eclipse, Maven, Java Keytool, and OWASP Dependency-Check. I also gained more experience working with Spring Boot and using Java's built-in cryptographic libraries. Another important practice I learned was keeping sensitive information, such as the keystore password, out of the application's source code. These are tools and practices I can see myself using in future projects.

6. What would you show future employers from this assignment?

I would show future employers my completed Artemis Financial Practices for Secure Software Report because it demonstrates my ability to identify security vulnerabilities, implement security improvements, and verify that an application is functioning correctly. The report also includes screenshots of my work, testing results, and vulnerability findings. I think it provides a good example of my experience working with Java, Spring Boot, and software security.

