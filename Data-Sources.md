All this data is thanks to scientists at NOAA who painstakingly measured carbon dioxide every day since 1958. The data is free and public right on NOAA's FTP server.

It needs to be more accessible, and that's where Carbon Doomsday comes in. We've built a web API and real-time chart of carbon dioxide data.

## Carbon Doomsday API
[http://api.carbondoomsday.com](http://api.carbondoomsday.com)

## Source Data
CO2 measurements from the Mauna Loa Observatory, powered by the NOAA ESRL.

This data is made available through the good work of the people at the Mauna Loa observatory. Their release notes say:
> These data are made freely available to the public and the scientific community in the belief that their wide dissemination will lead to greater understanding and new scientific insights.

We currently scrape the following sources:
      * [co2_mlo_weekly.csv]
      * [co2_mlo_surface-insitu_1_ccgg_DailyData.txt]
      * [weekly_mlo.csv]

We have daily CO2 measurements as far back as 1958.
    [co2_mlo_weekly.csv]: https://www.esrl.noaa.gov/gmd/webdata/ccgg/trends/co2_mlo_weekly.csv
    [co2_mlo_surface-insitu_1_ccgg_DailyData.txt]: ftp://aftp.cmdl.noaa.gov/data/trace_gases/co2/in-situ/surface/mlo/co2_mlo_surface-insitu_1_ccgg_DailyData.txt
    [weekly_mlo.csv]: http://scrippsco2.ucsd.edu/sites/default/files/data/in_situ_co2/weekly_mlo.csv

For the most up-to-date list, view our list of data sources in [views.py in our Github repository](https://github.com/giving-a-fuck-about-climate-change/carbondoomsday/blob/fc3d5cfc71a4f971ef9c3d2a182158ec7d3ec591/carbondoomsday/measurements/views.py).