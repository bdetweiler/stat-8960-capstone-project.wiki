# About

Clostridium Difficile Infection (C. diff Infection, or simply CDI) 
is a highly contagious endospore forming bacterium that is transferred
through physical contact with an infected surface. Symptoms range from diarrhea to
life-threatening colitis. Elderly patients in hospitals and nursing homes receiving antimicrobial
treatment are at the highest risk of infection, and roughly one in nine patients over 65 will
die within 30 days of diagnosis. In this paper, we seek to model the risk of contracting CDI in both
hospital and nursing home settings given patient-to-patient or patient-to-healthcare provider 
contact. We then provide recommendations for minimizing the risk and controlling the spread of CDI.

# Data
The primary dataset we are analyzing is the National Inpatient Sample (NIS), a database under the [Healthcare Cost and Utilization Project (H-CUP)](https://www.hcup-us.ahrq.gov/overview.jsp) provided by the [Agency for Healthcare Research and Quality](https://www.ahrq.gov/). 

[Data Dictionary](https://github.com/bdetweiler/stat-8960-capstone-project/wiki/Data-Dictionary)

We looked at years 2001 - 2014. These may be obtained through AHRQ after completing the [HCUP Data Usage Training](https://www.hcup-us.ahrq.gov/tech_assist/dua.jsp) and signing two Data Usage Agreements. 

# Data Interpretation, Research Design, and Data Analysis

There are several special considerations that must be taken into account when performing any analysis on this dataset. 

These design considerations are well documented on the H-CUP website and are emphasized in [This Paper](https://www.ncbi.nlm.nih.gov/pubmed/29183077).

* Must account for effects of sampling error, clustering, and stratification
* Hospitalizations are not individual patients 
  * A patient may be readmitted and counted as an independent hospitalization
* Do not perform state-level analysis
* Do not perform physician-level volume analysis
* Hospital volume study must be limited to data prior to 2012
* Must take study design changes into account when spanning transition periods
  * 2011 included a sampling redesign
  * 2012+ sample changed 


