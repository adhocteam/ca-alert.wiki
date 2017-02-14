###Active Fire Boundaries (USGS GeoMAC)###

https://wildfire.cr.usgs.gov/ArcGIS/rest/services/geomac_dyn/MapServer
https://wildfire.cr.usgs.gov/ArcGIS/rest/services/geomac_perims/MapServer
https://wildfire.cr.usgs.gov/ArcGIS/rest/services/geomac_fires/MapServer

Active Fire Boundaries are a service of [USGS GeoMAC](https://www.geomac.gov/), GeoMAC Wildland Fire Support / Geospatial Multi-Agency Coordination. How GeoMAC Works:
>In order to give fire managers near real-time information, fire perimeter data is updated daily based upon input from incident intelligence sources, GPS data, infrared (IR) imagery from fixed wing and satellite platforms. The GeoMAC web site allows users in remote locations to manipulate map information displays, zoom in and out to display fire information at various scales and detail, and print hard copy maps for use in fire information and media briefings, dispatch offices and coordination centers. The fire maps also have relational databases in which the user can display information on individual fires such as name of the fire, current acreage and other fire status information.

Existing alert method is an [RSS feed](https://www.geomac.gov/DynContent/georss/nifc_large_firesW3C.xml).

###River Gauge - Current and Forecast (NOAA)###
https://idpgis.ncep.noaa.gov/arcgis/rest/services/NWS_Observations/ahps_riv_gauges/MapServer
>Service Description: River Gauge current stages and forecasted river stages out to 336 hours

https://idpgis.ncep.noaa.gov/arcgis/rest/services/NWS_Forecasts_Guidance_Warnings/sig_riv_fld_outlk/MapServer
> Service Description: Significant River Flooding Outlooks

https://idpgis.ncep.noaa.gov/arcgis/rest/services/NWS_Forecasts_Guidance_Warnings/wpc_qpf/MapServer
> This map is time-enabled, meaning that each individual layer contains time-varying data and can be utilized by clients capable of making map requests that include a time component.

Here's a map of California-only data: https://water.weather.gov/ahps/region_forecast.php?state=ca. 
Existing alert methods are [RSS feeds](https://water.weather.gov/ahps/rss/alerts.php): https://water.weather.gov/ahps2/rss/alert/ca.rss and auto refresh of map when browser window is open. There are supposed to be "[UV alerts](https://www.cpc.ncep.noaa.gov/products/stratosphere/uv_index/uv_alert.shtml)" and [text messages by state](https://www.weather.gov/view/states.php) and [message type](https://www.weather.gov/view/validProds.php), but links to those services appear to be broken at this time. 

###Weather Hazards (NOAA)###
https://idpgis.ncep.noaa.gov/arcgis/rest/services/NWS_Climate_Outlooks/cpc_weather_hazards/MapServer
>Temperature, precipitation, flooding, high winds, high waves, and wildfire/drought hazards for the U.S. through 14 days. Definitions for thresholds of what constitutes are hazard are in http://www.nws.noaa.gov/directives/sym/pd01010001curr.pdf

https://idpgis.ncep.noaa.gov/arcgis/rest/services/NWS_Forecasts_Guidance_Warnings/watch_warn_adv/MapServer
>Watch - A watch is used when the risk of a hazardous weather or hydrologic event has increased significantly, but its occurrence, location, and/or timing is still uncertain. It is intended to provide enough lead time so that those who need to set their plans in motion can do so.
>Warning - A warning is issued when a hazardous weather or hydrologic event is occurring, is imminent, or has a very high probability of occurring. A warning is used for conditions posing a threat to life or property.
>Advisory - The expected weather condition has a pretty good chance of occurring, even a likely chance of occurring, but typically an advisory is used for less severe type of weather conditions. A Wind Advisory might be issued or a Freezing Rain Advisory issued instead of a High Wind Warning or an ice Storm Warning.

###Earthquakes (USGS)###
http://sampleserver3.arcgisonline.com/arcgis/rest/services/Earthquakes/EarthquakesFromLastSevenDays/MapServer
> Description: This sample service represents the latest earthquakes for the last seven days from the USGS. Data for this service is updated every 10 minutes from the USGS CSV repository- http://earthquake.usgs.gov/earthquakes/catalogs/eqs7day-M1.txt. This is a sample service hosted by ESRI, powered by ArcGIS Server. ESRI reserves the right to change or remove this service at any time and without notice.

###Tsunami (NOAA)###
https://maps.ngdc.noaa.gov/arcgis/rest/services/web_mercator/hazards/MapServer
>Natural hazards such as earthquakes, tsunamis, and volcanoes affect both coastal and inland areas. Long-term data from these events can be used to establish the past record of natural hazard event occurrences, which is important for planning, response, and mitigation of future events. NOAA's National Centers for Environmental Information (NCEI) plays a major role in post-event data collection. The data in this archive is gathered from scientific and scholarly sources, regional and worldwide catalogs, tide gauge reports, individual event reports, and unpublished works. For more information, please see: http://ngdc.noaa.gov/hazard/hazards.shtml

###Interior Geospatial Emergency Management System (DOI IGEMS)### 
https://igems.doi.gov/arcgis/rest/services/igems_haz/MapServer
>This map presents the geospatial locations and additional information for current natural hazards events including earthquakes, hurricanes, floods, and wildfires. This map is part of the Interior Geospatial Emergency Management System (IGEMS) and is supported by the DOI Office of Emergency Management. This map contains data from a variety of public data sources, including non-DOI data, and information about each of these data providers, including specific data source and update frequency is available at: http://igems.doi.gov. 

https://igems.doi.gov/arcgis/rest/services/igems_info/MapServer
>This map presents the geospatial locations and additional information for global tide monitoring stations, and U.S. stream gages, weather stations and DOI managed lands. This map is part of the Interior Geospatial Emergency Management System (IGEMS) and is supported by the DOI Office of Emergency Management. This map contains data from a variety of public data sources, including non-DOI data, and information about each of these data providers, including specific data source and update frequency is available at: http://igems.doi.gov. 