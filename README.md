1 NETWORKWALKS-B084-W4-CS-PENETRATION-TESTING-LAB

**1. Overview**
This project involved a practical penetration testing exercise on the Mediroza General Hospital website as part of the Networkwalks Cybersecurity Internship.  The objective was to identify security weaknesses, examine how exposed resources could be accessed, and understand the risks associated with weak authentication and password protection.

**2. Scope and Methodology**

The exercise focused on the assigned target:

Target: https://medirozahospital.com

Assessment type: Black-box penetration testing

Environment: Kali Linux and web-based security tools

The assessment involved reconnaissance, testing the web application's security, retrieving assigned PDF files, and examining their password protection.

**3. Tools Used**

Tool	Purpose
Kali Linux **->**	Testing environment
Browser Developer Tools **->**	Inspecting web application behavior
Networkwalks Password Cracker **->**	Testing password recovery using wordlists
qpdf **->**	Working with PDF encryption
Networkwalks Hash Calculator **->**	Extracting PDF password hashes
ExifTool **->**	Inspecting file metadata

**4. Findings and Results**

The exercise provided practical experience in identifying web application weaknesses and examining the security of password-protected PDF documents.

The PDF password recovery exercise demonstrated the importance of strong passwords and the risks associated with commonly used passwords.

Supporting screenshots and results from the practical exercises are included below.

**5. Evidence**

Successfully accessed the patient portal
<img width="947" height="895" alt="image" src="https://github.com/user-attachments/assets/a212b60d-e6b7-481b-986e-0deb990eb4b0" />

<img width="955" height="1013" alt="image" src="https://github.com/user-attachments/assets/d329be7a-9c00-4e9e-b7db-9ab50d5c0ce9" />

<img width="1908" height="947" alt="image" src="https://github.com/user-attachments/assets/2c8c716d-eceb-4502-88ba-4b15adbb0341" />


**Milestone 1,2 and 3**

<img width="1912" height="862" alt="image" src="https://github.com/user-attachments/assets/484594ce-b9eb-4e9c-bc08-313fd9f0f2a2" />

I managed to download and crack the passwords of the reports

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/7654b03e-2cf1-474d-bdaf-ae70150efe4a" />

<img width="1600" height="848" alt="image" src="https://github.com/user-attachments/assets/f98d1eef-3b97-4879-b454-cb8e38340bcc" />

<img width="1600" height="769" alt="image" src="https://github.com/user-attachments/assets/b9e48682-7e8f-45b0-8507-68c40b2676a4" />



Staff Salary and Shareholder Records Retrieved

<img width="737" height="696" alt="image" src="https://github.com/user-attachments/assets/8529d0cb-8be9-4e90-8f2c-50b9435b524a" />

<img width="698" height="502" alt="image" src="https://github.com/user-attachments/assets/fbc75f3e-2594-4fb1-bf21-99de3551cc16" />

**6. Risk Rating**

The identified vulnerabilities are classified according to their potential impact on the target system and the sensitivity of the information exposed.

Finding	Risk Level

SQL Injection **->** Critical

Weak PDF Password Protection **->**	High

Exposed Database Backup **->**	Critical

Sensitive Information Disclosure **->**	High

**7. Recommendations and Remediation**

The following measures are recommended to address the identified security weaknesses:

SQL Injection: Use parameterized queries and validate user inputs.

Weak PDF Password Protection: Apply strong passwords and secure PDF encryption.

Exposed Database Backup: Restrict public access to backup files and store them securely.

Sensitive Information Disclosure: Remove unnecessary sensitive information from publicly accessible files and metadata.


**8. Conclusion**

This exercise provided hands-on experience with penetration testing techniques, PDF password security, metadata inspection, and the use of security tools in Kali Linux.

It also reinforced the importance of secure authentication, strong passwords, and proper protection of sensitive information.
	
