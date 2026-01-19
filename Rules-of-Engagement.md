## Assignment Overview

For this assignment, we reviewed [NASA's Standard Operating Procedure](https://champlain.instructure.com/courses/2616664/files/382816037/download?download_frd=1), or SOP, for **IT Security Penetration Testing and Rules of Engagement.**

## Questions

1) **Review section 1.5.2 (a-i) Conducting the Pen Test. What is the focus and intent of these steps?  What seems to be the priorities?**

After reviewing section 1.5.2 under the Pen Test Process, the focus of the section appears to be a course of action for undergoing a Penetration Test, covering initial briefings, meetings, document reviews, scheduling, and method of penetration testing. This overview demonstrates the exact outline for conducting a penetration test with a company, ensuring all parties agree, are aware of, and feel comfortable with the method and time frame of penetration testing. A main priority appears to be consistent and informative communication before, throughout, and after the process, mainly between the Site POC and the Pen Tester POC. This ensures that both parties are on the same page with what systems will be tested, all resources and logistics, impact statements, vulnerabilities found/exploited, and all reports within the process. Communication within a penetration test is incredibly important to ensure no information is misconstrued or left in the dark, especially when dealing with critical, important, and/or sensitive infrastructures.

---

2) **Review Appendix A. - Penetration Test Plan. How does this Plan relate to the Attack Methodology we covered in class? How does it correspond to the Course Syllabus?**

Within Appendix A, there are three main steps for a Penetration Test Plan. These consist of Planning and Enumeration, Vulnerability Analysis, and Penetration Testing. Comparatively in class, we have a Phases of Penetration Testing list consisting of Reconnaissance, Scanning, Exploitation, Post-Exploitation and Maintaining Access, and Reporting. These two lists are incredibly similar, though formatted differently. Looking first at our Reconnaissance step, this correlates with the first two steps of NASA’s plan. Reconnaissance is very preliminary in the process, where the environment is not interacted with at all. This is also the case with the first step and a bit of the second step in NASA’s plan. Scanning correlates with the second step of NASA’s plan as well, as the Vulnerability Analysis is an attempt to find potential vulnerabilities, as well as live hosts, etc. Lastly, Exploitation, Post-Exploitation and Maintaining Access, and Reporting all fit into the third step of NASA’s plan, Penetration Testing. Our steps are a bit more detailed/separated, but the third step is responsible for executing attacks/persistence and reporting, much like our last three steps. In our course syllabus, it is very similarly articulated our job as a pen-tester, as a good pen-tester follows through the steps on Appendix A, such as articulation of findings and how to fix them, as well as meaningful documentation for securing software and systems.

---

3) **Review Appendix B - Rules to be Followed. Identify 2 rules that may limit the testers from fully identifying all potential vulnerabilities. Briefly explain why NASA requires these limitations.**

**_“All network scanning procedures will be accomplished within the specified time mutually_**
**_agreed upon by [Third party], the [functional representative), and NASA management.”_**

This rule could be very limiting in identifying potential vulnerabilities, as some vulnerabilities may take much longer to find than others. Having a time restraint makes it so some harder-to-find vulnerabilities are left hidden or unexposed. However, it is understandable that this rule is in place. It is necessary as facilities still need to operate and cannot be consistently bombarded with penetration or attack attempts. As well as this, at a point it is not productive for the pen-testing team to continue searching for vulnerabilities after none have been found.

**_“A full network scan will not be performed. A targeted network scan will be completed_**
**_and limited to the subnets and targeted hosts, so as to control and further minimize load_**
**_on the network infrastructure. Configurations of the boundary/edged routers at the points_**
**_of interface of these systems with the rest of the NASA network will be checked,_**
**_however. [Third party] will refrain fi·om any denial-of-service attempts.”_**

This second rule can also seriously impact identifying all potential vulnerabilities, as not being able to scan the entire network can leave certain parts of the network vulnerable and unscanned. If there exists a vulnerability in the untargeted locations on the network, then it will never be seen. However, having this rule is incredibly important as without it, the load on the network infrastructure could potentially be very high and hinder the teams working. The vulnerability scan should not interfere with day-to-day operations, as businesses should not need to stop for a vulnerability scan.

Overall, these rules are vital in ensuring that testing goes smoothly and in accordance with the Standard Operating Procedures previously listed. This maintains the necessary communication channels, confidentiality, and operations. Without said rules in place, navigating a penetration test would be much harder and convoluted, possibly resulting in some angry or frustrated employees/companies.

---

4) **What is War Dialing?**

War Dialing is a method utilized by pen-testers or hackers where a list of phone numbers in a certain location or range in an attempt to find and identify any and all phone numbers that are connected to devices such as modems, computers, fax machines, etc. This can be utilized to find potential access points into systems through unauthorized access.
