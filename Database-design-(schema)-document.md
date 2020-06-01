From Diane - I am going to start writing up the field names, aliases, and tool tips for each of the tables. I will need Martha's help figuring out how to format and fill out the rest of this document.

I will bold changes from the previous schema.

Formatted by first showing the field name (as far as I know, Martha should double-check this), then the alias, then the tool tip

_**Projects**_

* projectCode=Project Code
* organization=Organization
* **contactInfo=Contact Information**
* projectGoal=Project Goal
* methodName=Method Name
* assessmentAreaDescription = Assessment Area Description
* vegetationMethod = Vegetation Method
* vegetationCalculation = Vegetation Calculation
* reportLink=Report Link

**Note, I am not 100% sure what some of the field names are in the database, such as huc8 versus watershed. I don't really care as long as the aliases are correct.**

_**Sites**_

*  SurveyEventID (unique identifier but will not show up in any pop-ups or tables)
* project=Project= Project that collected site data
* siteCode= Site Code= Unique site identifier
* SurveyDate/surveyDate= Survey Date= Date site was visited
* huc8/watershed= Watershed= Hydrologic unit defined at the HUC8 level
* ecoregionalGroup=Ecoregional Group= Modified level III ecoregional group
* **owner=Land Owner=Entity that owns parcel where site is located, as of early 2020.**
* **wetlandType=Primary Wetland Type= Primary, or dominant, wetland type as assigned by UGS**
* **wetlandType2=Secondary Wetland Type= Secondary wetland type as assigned by UGS for mixed type sites**
* **projectWetlandClass=HGM Class= Wetland hydrogeomorphic class, for projects where it was assigned**
* vegetationCondition=Vegetation Condition= Vegetation condition, as “reference”, “not reference”, or “not enough data.”
* Privacy Status= Privacy status, as “confidential” or “public.”
* **cwMeanC= CW Mean C= Average C value of all species at site, weighted by cover [round to two digits]**
* **Mean C THIS FIELD WILL NOW BE DELETED!!**
* relNativeCover=Relative Native Cover= Percent of total cover composed of native species
* **I also have some coordinate information in the csv table that I exported, but I that should probably be deleted out unless Martha has some need for it**

_**Species**_

* SurveyEventID (unique identifier but will not show up in any pop-ups or tables)
* family=Family= Plant family from USDA Plants
* scientificName=Scientific Name= Scientific name from USDA Plants
* commonName=Common Name= Common name from USDA Plants
* cover=Cover= Estimated percent cover
* nativity=Nativity= Nativity in Utah, as **“native”, “introduced”, or “both”**
* noxious=Noxious= Noxious status in Utah, as “yes” or “no”
* growthForm=Growth Form= Growth form, as “aquatic” “aquatic emergent”, “aquatic submergent”, “aquatic floating”, “forb”, “graminoid”, “shrub”, “tree”, “woody”, “vine”, or “unknown”
* **duration= Duration= Duration, as “annual”, “biennial”, “perennial”, or a combination thereof.**
* **indicatorWmvc=Mountains Wetland Indicator= Wetland indicator value for Western Mountains, Valleys, or Coasts**
* **indicatorAridWest= Arid West Indicator=Wetland indicator value for Arid West**
* **finalIndicator/wetlandIndicator THIS FIELD WILL BE DELETED**
* cValue=C-Value= Degree of disturbance tolerance ranging from 1 (highly tolerant) to 10 (associated with pristine habitat), with 0 indicating non-native species

_**outJoin**_
All of the fields should be the same as the fields in the sites and species tables.

_**Summary of species table**_
Summary of species should have SAME fields as above in species data except

* Delete Cover Field
Add (in the place where Cover was)

* Site count= Number of selected sites where species found
* Mean cover= Mean cover at sites where species was found