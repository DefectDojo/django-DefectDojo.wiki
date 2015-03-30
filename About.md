#What is DefectDojo?
![WhatIs](images/bug-2x.png) **DefectDojo** is an open source testing and defect tracker powered by [Django] (https://www.djangoproject.com/), [Gunicorn](http://gunicorn.org/) and [MySQL](http://www.mysql.com/).

DefectDojo was developed after several years of working within the confines of other Open Source and COTS project tracking software. We needed a defect tracker that worked for us, instead of the other way around.

#What does DefectDojo do?
![WhatDo](images/graph-2x.png) While traceability and metrics are the ultimate end goal, DefectDojo is a bug tracker at its core. Taking advantage of DefectDojo's Product:Engagement model, enables traceability among multiple projects and test cycles, and allows for fine-grained reporting.

#How does DefectDojo work?
![HowDo](images/key-2x.png) DefectDojo is based on a model that allows the ultimate flexibility in your test tracking needs. 

Working in DefectDojo starts with a *Product Type*.  
Each *Product Type* can have one of more *Products*.  
Each *Product* can have one or more *Engagements*.  
Each *Engagement* can have one more *Tests*.  
Each *Test* can have one or more *Findings*.


![Hierarchy](images/DD-Hierarchy.png)

Examples:

|***Product Type***|***Product***|***Engagement***|***Test 1***|***Test 2***|***Test 3***|
|:--:|:---:|:---:|:---:|:---:|:---:|
| HR | Payroll System | v0.9 | Threat Model | N/A | N/A | 
| HR | Payroll System | v1.0 | Infrastructure Test | UI Test | N/A |
| HR | Recruiting System | QTR 4 Audit | UI Test |Infrastructure Test | N/A |
| Billing | AR System | Pre-Release | Infrastructure Test | UI Test | API Test |

##[[Learn more about Product Types|About-Product-Types.md]]
##[[Learn more about Products|About-Products.md]]
##[[Learn more about Engagements|About-Engagements.md]]
##[[Learn more about Tests|About-Tests.md]]
##[[Learn more about Findings|About-Findings.md]]



