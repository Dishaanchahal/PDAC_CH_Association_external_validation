# PDAC_CH_Association_external_validation
#### In this project I replicate and extend the results from study from Dr. Harshabadh Singh's lab' paper in JCO Precision Oncology Journal.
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


