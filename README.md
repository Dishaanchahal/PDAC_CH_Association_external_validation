# PDAC_CH_Association_external_validation
#### In this project I replicate and extend the results from study from Dr. Harshabadh Singh's lab' paper in JCO Precision Oncology Journal.
Link for the paper - https://pubmed.ncbi.nlm.nih.gov/43024846/
PMID: 43024846
# Here is the video of me explaining the Project - https://drive.google.com/file/d/1xhzzZ7vMFrWSqxivYnOCvcN0K5Ybl8rA/view
#### The data used for this project was downloaded from the cBio portal
#### Links for data -
https://www.cbioportal.org/study/summary?id=pdac_msk_2024
https://www.cbioportal.org/study/summary?id=msk_ch_2023

#### Schematic
<img width="526" height="437" alt="image" src="https://github.com/user-attachments/assets/5b60ea6e-a2e4-4c8e-85e2-e7ad5c86f8ab" />

I found this data from cBio portal of 2336 patients that have PDAC.  After doing QC for CH and survival information I was left with 1927 patients.
We had information of whether they were treated with chemo or it was not recorded and stage of the tumor( tumor or resectable).
Blood was sequenced using msk’s impact gene panel which had 500 genes, but I subsetted for the 23 gene panel that the paper used. 

## Metastatic patients CH does not affect survival( As predicted in the paper)
<img width="497" height="434" alt="image" src="https://github.com/user-attachments/assets/7763facc-dea6-4ccf-acc1-3b4063f0c1e1" />

So this is my main result. 
Subsetted just the Metastatic patients. Split them between CH positive or Ch negative
Then I used the Kaplan-Meier method to predict median overall survival. 
To my surprise, median overall survival was higher in CH positive patients vs CH negative, but a similar trend was followed in the paper’s supplementary figure 2.
I then fit a Cox model adjusted for age and sex, and the hazard ratio came out at 0.86, but the confidence interval runs from 0.70 to 1.06, so it crosses 1 So we cannot observe a confident association between CH + resutls with metastatic patients. 

## In Resectable & Borderline Resectable CH also does not affect survival
<img width="501" height="432" alt="image" src="https://github.com/user-attachments/assets/ba4570b2-a291-49f9-ba37-0facf2a82ce0" />

Similarly I subsetted resectable and borderline resectable patients. 
When I fit the Kaplan–Meier curves, median overall survival was 23.4 months in CH-positive patients and 25.3 months in CH-negative patients.” But after fitting the cox model the CI is between 0.90-1.29. So no association can be drawn between Clonal Haematopoesis and Resectable patients. Same as Metastatic patients, The Resectable patients do not show an association with Clonal Hematopoesis with the Confidence Interval ranging between 0.90-1.29.

## Exploratory analysis of KRAS variants in our data 
G12D is the most prevalent KRAS variant in our data
<img width="483" height="399" alt="image" src="https://github.com/user-attachments/assets/0af2ed33-630c-46d8-8bef-7a5b2ec61455" />

Our data also had information about KRAS variants, so as an exploratory analysis I found that G12D was the most prevalent KRAS variant 

## Survival comparison between top 3 KRAS variants
<img width="451" height="386" alt="image" src="https://github.com/user-attachments/assets/72ebd612-0d24-45c7-a95b-c09ad2d80113" />

Then I subsetted these top 3 kras variants and and compared survival with Kaplan Meier curves and adjusted for age, sex and stage. G12R patients lived longest, median 20.4 months and G12 D shortest with only 15.5 months which matches the literature as G12D is deadliest.
I then fit a Cox model adjusted for age, sex and stage at diagnosis. G12R has about a 23% lower risk of death than G12D, hazard ratio 0.77 and confidence interval between 0.66 and 0.91.
G12V sits in between with its Hazard ratio as 0.89 and Confidence interval between 0.79 and just crossing at 1.01.

## Comparison between extra copies of mutant gained
<img width="342" height="342" alt="image" src="https://github.com/user-attachments/assets/f5703195-b121-4e24-91d1-e79a4fcd797d" />

For our top three KRAS variants I asked which of them carry extra copies of the mutant allele. I treated it as binary — any extra copy counts as yes, no extra copies as no.

G12D, which had the shortest survival in our cohort, has the lowest rate of extra copies at 21.7%. G12R has the highest at 30.7%. Which is the opposite of what I would expect since G12D is the deadliest of them all.

This was interesting to find because to the best of my knowledge these patients were not given KRAS Inhibitors and KRAS inhibitors like doraxonrasib respond become resistance in PDAC patients because of KRAS amplification. 

### Limitations
- No variant-level pathogenicity filter was applied on my data.
- No treatment dates are available, so I can't confirm whether the blood was drawn before or after treatment started.
- My covariates were age, sex and stage. (No ECOG performance status and Liver Metastases as covariates.)



