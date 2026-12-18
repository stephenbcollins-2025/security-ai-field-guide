---
title: "Problem solving and troubleshooting"
description: "A structured way to challenge assumptions, weigh alternatives and reach a defensible answer."
---

# Problem solving and troubleshooting

A structured way to challenge assumptions, weigh alternatives and reach a defensible answer.

1. Challenge Assumptions: The first step in solving a problem is to systematically list and challenge assumptions.

2. Consider Alternatives: After challenging assumptions, the next step is to brainstorm a full range of possibilities. This involves breaking down the problem into its components, considering the who, what, when, where, why, and how of the situation.
3. Evaluate Data: The scientific method emphasizes data evaluation as the crux of problem-solving. Therefore, it's essential to evaluate data to ensure that it fits your hypothesis. This requires looking at the available data, identifying any biases or gaps, and verifying the accuracy of the information. For example, if a company is deciding whether to launch a new product, they may gather data on market trends, consumer behavior, and competitor offerings.

4. Identify Key Drivers: After evaluating the data, the next step is to identify the driving forces at play. This involves understanding what factors are influencing the situation and how they interact.

5. Understand Context: The final step is to understand the context of the problem fully. This involves reframing the problem, putting yourself in other people's shoes, and considering the broader implications of any decisions made. For example, if a company is considering outsourcing jobs to another country, they might consider the potential impact on the local economy, the ethical implications of the decision, and the potential effect on employee morale.

6. Explicitly list all assumptions: The first step is to list all assumptions explicitly. This involves inviting all stakeholders to brainstorm and identifying phrases like "will always," "will never," "would have to be," and "based on." It's essential to consider turning assumptions into research topics and whether additional data is needed. For example, if a company is launching a new product, they may assume that their target market will be interested in the product. However, it's essential to validate this assumption through research and data analysis.

7. Examine each with key Q's: Once all assumptions are listed, the next step is to examine each assumption with key questions. These questions include "Why do I think this is correct?" "When could this be untrue?" and "How confident am I that this is valid?" It's essential to categorize assumptions based on evidence and identify those that are solid, well-supported, correct with caveats, or unsupported/questionable.

8. Categorize based on evidence: This involves removing assumptions that don't hold up and adding new assumptions that emerge. It's important to prioritize assumptions that are solid and well-supported, while also acknowledging any uncertainties. For example, a financial analyst may assume that a particular investment will yield a high return. However, it's essential to consider factors such as market volatility and potential economic downturns.

9. Refine and remove: This involves challenging assumptions that don't hold up and identifying new assumptions that require further investigation. It's important to refine assumptions based on new data and adjust decisions accordingly.

10. Identify additional data needs: This involves gathering new data to validate or challenge assumptions and refine decisions. It's important to prioritize data needs based on the level of uncertainty associated with each assumption.

11. Brainstorming is a useful tool to consider alternative explanations. It involves listing the 6 W's (who, what, when, where, why, how) provide a framework for brainstorming and evaluating all possible dimensions of a situation.

12. Null Hypothesis: The null hypothesis is the opposite of the main hypothesis, and it's useful for anomalous data. It helps to avoid becoming entrenched in one explanation and encourages considering all possible explanations.

13. Be on the lookout for inconsistent data: Inconsistent data can be a red flag that something is not right. It's important to be vigilant and check for inconsistencies in the data.

- Identifying and protecting things that are important to the company (Asset Management)
- Figuring out what the company does and who it's important to (Business Environment)
- Making rules and plans to keep things safe (Governance)
- Figuring out what things might be a danger to the company and figuring out how to stop them (Risk Assessment and Risk Management)
- Controlling who can access important things (Access Control)
- Teaching people who work at the company how to be safe (Awareness and Training)
- Making sure important information is kept secret and not lost (Data Security and Information Protection Processes and Procedures)
- Keeping things in good shape (Maintenance)
- Using technology to keep things safe (Protective Technology)
- Finding and stopping strange or bad things that might be happening (Anomalies and Events, Security Continuous Monitoring, and Detection Processes)
- Planning what to do if something bad happens (Response Planning, Recovery Planning, and Business Continuity Planning)
- Telling people what's happening if something bad happens (Communication and Reporting)
- Checking to make sure everything is working okay (Audit and Metrics)
- Always trying to make things better and safer (Continuous Improvement)

1. Stop the service using the appropriate command:

    a. FTP: `sudo systemctl stop vsftpd`

    b. Telnet: `sudo systemctl stop xinetd`

    c. IMAP/POP3: `sudo systemctl stop dovecot`

2. Verify that the service has been stopped by running the command:

    `sudo systemctl status <service>`

    a. FTP: `sudo systemctl status vsftpd`

    b. Telnet: `sudo systemctl status xinetd`

    c. IMAP/POP3: `sudo systemctl status dovecot`

    The output of this command should indicate that the service is inactive (i.e. not running).

3. Disable the service using the appropriate command:

    a. FTP: `sudo systemctl disable vsftpd`

    b. Telnet: `sudo systemctl disable xinetd`

    c. IMAP/POP3: `sudo systemctl disable dovecot`

4. Remove the service from the system using the appropriate command:

    a. FTP: `sudo apt-get remove vsftpd`

    b. Telnet: `sudo apt-get remove telnetd xinetd`

    c. IMAP/POP3: `sudo apt-get remove dovecot-imapd dovecot-pop3d`

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [US Government, A Tradecraft Primer: Structured Analytic Techniques for Improving Intelligence Analysis (2009)](https://www.cia.gov/resources/csi/static/Tradecraft-Primer-apr09.pdf)
- [NIST SP 800-61 Rev. 3, Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [CIS Critical Security Controls v8.1](https://www.cisecurity.org/controls) (Safeguard 4.8: uninstall or disable unnecessary services)
- [Linux man pages (systemctl, apt)](https://man7.org/linux/man-pages/)
