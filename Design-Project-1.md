# Design Project 1: SMSS: A secure SMS protocol
![SMSS   MMSS](https://github.com/MicahKezar/CCC-410/assets/71033480/7a2ed8dc-e924-4965-b4ec-8d0b71e56ced)  
[SMSS & MMSS.pdf](https://github.com/MicahKezar/CCC-410/files/12849261/SMSS.MMSS.pdf)
## Deliverable Statement
For this project we aim to develop a bespoke communication protocol inspired by SMS (Short Message Service), incorporating robust encryption mechanisms to enhance data security and privacy during message transmission. This custom protocol will prioritize user privacy and data integrity while maintaining the ease of use and ubiquitous nature associated with traditional SMS.
## Objectives
Our objectives for this project can be broken down into several categories.

### Research and Analysis:
* Conduct a thorough analysis of the existing SMS protocol, its vulnerabilities, and potential security enhancements.
* Review encryption standards to determine the best encryption methods for SMS integration.

### Encryption
* Define a strategy to seamlessly integrate encryption strategies with the SMS infrastructure, ensuring end-to-end encryption. 
* Explore encryption algorithms and mechanisms to protect message bodies during transmission. 

### Prototyping and Testing
* Develop a functional prototype of the custom SMS-based protocol with integrated encryption features.
* Conduct comprehensive testing with custom built Software Defined Radios (SDRs) to validate the effectiveness of the encryption, ensuring confidentiality and integrity of the transmitted messages.

### Privacy and Compliance
* Address privacy concerns and compliance requirements by developing a privacy policy and ensuring adherence to relevant data protection regulations.
* Ensure the Radio Testing of the project remains Compliant by FCC and FTC laws

### Finalized Documentation
* Create comprehensive documentation and educational resources to guide users on implementing and utilizing the encrypted SMS protocol effectively and securely.

## References
| | Citations |
|-|-----------|
|1| [SMS Messaging Applications, by Pero, Nicola. O'Reilly Media, Inc, 2009.](https://www.oreilly.com/library/view/sms-messaging-applications/9780596801625/) |
|| This includes useful information regarding the Fundamentals of SMS, as well as how the Service and Connections work. It even includes a little bit of information on MMS. |
|2| [How to Build an SMS Service, by Schwartz, Jordan. O'Reilly Media, Inc, 2007.](https://learning-oreilly-com.cobalt.champlain.edu/library/view/how-to-build/9780596515133/) |
|| Dives in to SMS Fundamentals while also exploring the creation of a custom SMS Service. | 
|3| [Short Message Service (SMS) The Creation of Personal Global Text Messaging, by Hillebrand, Friedhelm. John Wiley & Sons, Inc, 2010.](https://ebookcentral-proquest-com.cobalt.champlain.edu/lib/champlain/reader.action?docID=480469) |
|| This is quite possibly one of the most perfect resources. This book is written by the creator of SMS, Friedhelm Hillebrand. This book goes into vast detail explaining the creation of SMS and how it operates at a protocol and packet level. |
|4| [MMS: Technologies, Usage, and Business Models, by Ralph, Daniel, and Graham, Paul. John Wiley & Sons, Inc, 2003.](https://ebookcentral-proquest-com.cobalt.champlain.edu/lib/champlain/reader.action?docID=219754) |
|| This source shows the creation and operation of MMS and how it was built off the same technology as SMS. |
|5| [Understanding TCP/IP : a clear and comprehensive guide to TCP/IP protocols, by Dostalek, Libor & Kabelova, Alena. Packt Publishing, 2006.](https://learning-oreilly-com.cobalt.champlain.edu/library/view/understanding-tcp-ip/9781904811718/pr01.html) |
|| SMS is TCP based, so having a well documented guide to how TCP works should be very beneficial when trying to build off the SMS protocol. |
  
**Additional Resources:**  
| # | Citation | Notes |  
| - | ------------- | --- |  
| 1 | [SMS Security: An Asymmetric Encryption Approach](https://ieeexplore.ieee.org/abstract/document/5628740)  | IEEE Xplore |  
| 2 | [The survey of various techniques & algorithms for SMS security](https://ieeexplore.ieee.org/abstract/document/7192943)  | IEEE Xplore |  
| 3 | [SMS: The Short Messaging Service](https://ieeexplore.ieee.org/abstract/document/4404822)  | IEEE Xplore |  
| 4 | [Mobile device security](https://dl.acm.org/doi/abs/10.1145/1059524.1059545) | ACM Digital Library |  
| 5 | [SMS Encryption using AES Algorithm on Android](https://www.researchgate.net/profile/Ar-Reddy/post/What_are_the_encryption_schemes_used_in_SMS/attachment/59d64587c49f478072eade58/AS%3A273825676103681%401442296536278/download/SMS+Encryption+using+AES.pdf)  | PDF|  
| 6 | [SMS OTP Security (SOS): Hardening SMS-Based Two Factor Authentication](https://dl.acm.org/doi/abs/10.1145/3488932.3497756) | ACM Digital Library |  
| 7 | [SMS and MMS Interworking in Mobile Networks](https://books.google.com/books?hl=en&lr=&id=P0xs_9NSIy8C&oi=fnd&pg=PR13&dq=sms+vs+mms&ots=NecGiF0Oz0&sig=G7VnvdTIVUSR7LpFR0A5LGgFuqI#v=onepage&q&f=false) | Google Books |  
| 8 | [Mobile messaging technolgies and services: SMS, EMS and MMS](https://d1.amobbs.com/bbs_upload782111/files_48/ourdev_698166GIQCOU.pdf)  | PDF |  
| 9 | [Adoption of the mobile Internet: An empirical study of multimedia message service (MMS)](https://www.sciencedirect.com/science/article/abs/pii/S0305048306000594) | ScienceDirect|  
| 10 | [Multiple layer text security using variable block size cryptography and image steganography](https://ieeexplore.ieee.org/abstract/document/7977303) | IEEE Xplore |  