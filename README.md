# Product-Complaint

This is the outline for a system to triage product complaints for medical devices and make regulatory reporting determinations based on the content of the product complaint notifications and the results of any subsequent investigations into product complaints.

## Summary

Develop an AI based system that will screen medical device product complaint notification and investigation data for indications that a new complaint is potentially reportable to regulatory authorities and where reportable, thereby preventing reporting errors. 


## Background

This project will solve the problem of reportable medical device product complaints not being reported to the relevant regulatory authority. Not reporting a reportable complaint to a regulatory body is a serious nonconformance to regulations and could result in adverse product complaint trends not being identified and actions appropriately. Where human dependent systems are used to make these determinations, the problem can be quite prolific and serious. Human dependent systems can be optimised, but issues still occur. My motivation is to help medical device and other life science industries to be able to more reliably make reportable complaint determinations, thereby ensuring patient safety, patient, satisfaction, regulatory compliance and helping companies to avoid unnecessary remediation expenses.  This topic is important because it is directly related to human welfare and my career is within quality assurance in the life sciences sector.

This is how you make a list, if you need one:
-problem 1 – Complaints that should be identified and actioned for reporting to the relevant regulatory authority during complaint triage step are not.
-problem 2 – Complaints that were initially determined to not require reporting to the relevant regulatory authority, subsequently required reporting to regulatory bodies due to additional information generated during the subsequent complaint investigation.
-problem 3 – A determination is made that a complaint needs to be reported to a regulatory authority, but the report is not initiated.


## How is it used?

The process of using the solution involves an AI system examining medical device product complaint data for information that indicates that the product complaint is reportable to a regulatory authority, flags such indication to the responsible individual within the organisation and also initiates a medical device complaint regulatory report. Once a complaint investigation has been completed, the check needs to be repeated in case the complaint investigation revealed any further information that would support the need for the complaint being reported to the relevant regulatory authorities and to initiate the reporting once the requirement is identified. Which regulatory authorities require a report will also need to be determined and initiated, as more than one regulatory authority may need to be notified via a report. There is a time limit for regulatory reporting submission from receipt of a complaint. Users of the system will be the individual within the company who triage product complaints, complaint investigators and the relevant employee who has oversight over the complaint process and reviews and approves complaint triage and investigations. The need to clearly flag to system users when a product complaint is identified to likely require reporting to a regulatory authority and which authorities. The system needs to feed into metrics to enable the monitoring of complaints identified as potentially requiring reporting to a regulatory authority. The system needs to allow for human override by management with appropriate rationale and approval from within the organisation.   

   # write your solution here

   
## Data sources and AI methods

My data comes from a history of medical device product complaints, the regulations applicable to the organisation (EU MDR, FDA etc.). New data that needs to be analysed will come from the complaint notifications in the form of text, numbers, pictures and occasionally, video. The new complaint data will come from medical professionals and company field representatives in the form of complaint notifications. Final complaint investigation reports associated with new complaints will also serve as a source of data. In summary, information from text, product data, product performance quantitative and qualitative data, pictures and video will all be sources of data to be analysed by such an AI system.

## Challenges

This project does not solve timeliness of submitting the reports to regulatory authorities. The project also does not deal with the quality of complaint notification data nor the quality of complaint investigations. The system will be required to be considered for software validation and validated to the state of the art for the Life Sciences and the associated regulatory bodies. The new system will aid human governance and not replace this system of human governance. The relevant management representative will need system authority to make final determinations. Patient data will need to be protected in a manner that is ethical and in compliance with all applicable laws.

## What next?

This project could also incorporate an AI tool to aid investigation and to also look for trends in complaint types that indicate and adverse trend over time and warrant investigation and/or reporting to relevant regulatory authorities. Skill required will be people with knowledge of the medical device industry and the applicable regulations related to complaint reporting and the associated quality systems, people with AI and coding knowledge to make this project happen. A target complaint software system would need to be identified for execution of the project.

## Acknowledgments

* My 28 year career to date and the Elements of AI course that I completed inspired me to put this first draft project brief together. 
