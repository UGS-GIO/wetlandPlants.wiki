# 1. Database locations and name

New data location: New data from Diane is placed on the Shared Google Drive. (Shared drives\UGS_Shared\Web Services\Projects\UWPW - Wetlands Plant Portal\data)

Editing database: My Drive- 2020 - DatabaseManagement - PlantPortal - PlantPortalJuly2020

Final database: postgreSQL SDE - ugsgwp

# 2. Schema

Database schema is documented [here](https://docs.google.com/spreadsheets/d/1-rcZXulruoHSzcwllg1TNtl2zAAwTXyweRiVRkgmGz8/edit#gid=0). Domains, Indexes, and relationships are all outlined in the schema document.

# 3. Permissions

The new data is accessible by anyone with folder access rights on the Shared Google Drive. The final data in the SDE is only accessible by the data manager and the web services manager

# 4. Workflow

Diane creates the new data from her Access db and moves it onto the Google Shared Drive. Within the site feature class, or within the CSV, she labels the sites that need to be added as “New”. If the new sites are private, their locations are moved, randomly 500- 1000m in either/both the x,y direction using a short python script. The randomly moved private sites and the public sites are then appended to the SDE feature class. If photos are available for the sites, they are attached to the sites feature class. 

# 5. Update Schedule

Twice per year?

# 6. Data Services

https://github.com/UGS-GIO/wetlandPlants/wiki/Data---Service-locations
