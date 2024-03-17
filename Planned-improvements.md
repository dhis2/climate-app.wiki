Improvements: 
* Limit the number of values for one import (50,000?) 
* Add an explantation for reference periods
* improvement: use UI [Calendar](https://ui.dhis2.nu/demo/?path=/story/calendarinput--gregorian-with-english) for picking dates
* improvement: add some kind of checkbox / toggle to "don't show this page when I open app" for the Home page. I figure after a few opens a user will want the Explore data tab?

DONE in version 1.2.0: 
* Explore and import dewpoint temperature and relative humidity
* Switch form grey to light blue colour for precipitation normals to make it more visible

DONE in version 1.1.4: 
* Support response format for DHIS2 version 2.37

DONE in version 1.1.3: 
* Restrict import to 50,000 values

DONE in version 1.1.2: 
* Make the app work for DHIS 2.37 (Abyot)

DONE in version 1.1.1: 
* Add warning and avoid crash if there is no EE Data for the period selected (Bjørn) 

DONE in version 1.1.0: 
* Add description that this is a pilot app within the DHIS2 C&H project
* Support 1961–1990 reference period to observe long-term climate change (recommended by WMO) 
* Add a short explanation to temperature anomaly chart (climate change)
* improvement: tooltip explainer for the icon suffixes of org. unit names (for boundary or point)
* Add credits to chart (to include in download)
* fix: Daily / Monthly toggle is more suited to our [SegmentedControl](https://ui.dhis2.nu/demo/?path=/story/segmented-control--default) than buttons
* improvement: keep selected org unit visible/highlighted when refreshing the page (right now it keeps it selected, but OU tree resets to collapsed)
* improvement: Climate change chart could potentially have the month in it's title (e.g. Temperature anomaly: February). I didn't notice the select so I thought it was year-averaged
* Maximum 60 months for monthly values
* Maximum 1000 days for daily values
* Improve download capabilities (color charts)
* Extra margin around chart legend
* Speed up chart animation
