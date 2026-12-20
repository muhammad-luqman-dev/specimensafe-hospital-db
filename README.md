# SpecimenSafe Hospital Database (simulation)

A **simulated** hospital patient database used by the SpecimenSafe hackathon project.
It contains **fake patients only**. No real patient data.

`patients.csv` columns: `barcode`, `full_name`, `age`, `gender`

The SpecimenSafe app reads this file through its raw GitHub link:
`https://raw.githubusercontent.com/<username>/specimensafe-hospital-db/main/patients.csv`

To add a patient, add a row and commit. The app picks up the change within about a minute.
