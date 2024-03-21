Improvements: 
* improvement: use UI [Calendar](https://ui.dhis2.nu/demo/?path=/story/calendarinput--gregorian-with-english) for picking dates
* improvement: add some kind of checkbox / toggle to "don't show this page when I open app" for the Home page. I figure after a few opens a user will want the Explore data tab?

* Scheduling imports of larger data volumes could also be considered. This is particularly useful when importing data for multiple periods across various organization units.
* Could we develop a metadata package to facilitate the setup of the climate app with key variables outlined in the user guide? This would include data elements, data sets, indicators and groups with the correct configurations.
* Can add more climate parameters such as rainfall, humidity, and air quality, as these play a crucial role in modeling malaria and respiratory infections.
* It is important to establish a demo instance for climate health based on our Laos HMIS demo. This instance can be utilised for training purposes and public demos

* Explore data: Include data table under "Explore data" with download support 
* Data import: Possibility to choose other periods: like weekly or monthly 
* Data import: Possibility to import climate data for all org units (avoid 50,000 limit)
* Show weekly data in the app
* Charts -> inspire DV
* Maps inside app
* Forecast / Predictions into the app 
* Show blocks of rainfall 
* IRI integration

### No recent data from ERA5-Land
There are some disruptions from the Copernicus Climate Data store where the data originates: https://confluence.ecmwf.int/display/CUSF/A+new+CDS+soon+to+be+launched+-+expect+some+disruptions - will add a notice about it in the next version of the app. Let's hope they fix it soon.

### Import climate normals
It would be beneficial to import normal/relative temperatures into the core analytics of DHIS2, as currently, this is only previewed on the app. We could also create indicators to calculate temperature anomalies once this has been imported.

### Dashboard widget
"it’s pretty easy to support embedding the climate app charts on the dashboard, just need to define a plugin entrypoint in app platform"
[CoP post](https://community.dhis2.org/t/can-i-create-a-custom-visualization-in-the-dashboard-from-third-party-api/51285/9)

### Climsoft support (separate app?)
[Climsoft](https://climsoft.org) | 
[Community](https://www.met-elearning.org/course/view.php?id=58#section-2) | 
[User manual](https://www.met-elearning.org/pluginfile.php/15873/mod_label/intro/ClimsoftV4_User_Manual_Feb_2022.pdf)
