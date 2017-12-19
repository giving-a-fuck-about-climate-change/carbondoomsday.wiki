* Table Of Contents
  * [Mission](#mission)
  * [Team](#team)
  * [Data Sources](#data-sources)
  * [Contribute](#contribute)
      * [How can we apply climate data in new ways?](#how-can-we-apply-climate-data-in-new-ways)
      * [Submit An Idea](#submit-an-idea)
      * [Full List of Project Ideas](#full-list-of-project-ideas)
  * [In the News](#in-the-news)


# Mission
What if tracking climate change was as easy as checking the price of Bitcoin?

Every day, NOAA scientists carefully measure the carbon dioxide in Earth's
atmosphere from Mauna Loa, Hawaii. This important data is public but hard to
digest. We want to empower everyone around the world to use it.

So we built carbondoomsday.com to chart carbon dioxide levels.

Our chart is powered by the world's first open API for climate change:
api.carbondoomsday.com. This enables anyone to enhance NOAA's carbon dioxide
data by building charts, sensor networks, and more.

Our code is open source on Github. We are a growing team of 8 people, including programmers, designers, and
marketers from the USA, Holland, and Germany.

# Team
* Dan Walsh, Digital Marketer, San Francisco, USA
* Daniel Hahler, Backend dev, Berlin, Germany
* Elliott Sencan, JS frontend dev, San Diego, USA
* Luke Murphy, Lead Developer (Backend/python), Cork, Ireland
* Martin O’Grady, JS frontend, Berlin, Germany
* Purin Phanichphant, Lead Designer (UX/UI), San Francisco, USA
* Tito Jankowski, Water boy, San Francisco, USA
* vrde, Frontend/Backend, Berlin, Germany
* wickedwitch, Backend dev, Berlin, Germany
* Stephanie Tassone, Frontend Developer, Berlin, Germany

# Data Sources

FIXME: https://docs.google.com/document/d/1zQX1z-O171oQzH3nhV_AuL17036dJ9vl99EYY94lYGg/edit#heading=h.mje5fu9pg0eh

The platform currently has daily CO2 measurements from as far back as 1958.

Having access to this data is thanks to the fantastic work of scientists at
[NOAA's Earth System Research Laboratory] who painstakingly measured carbon
dioxide every day since 1958. The data is free and public. However, this data
needs to be more accessible. They expose the data via FTP in CSV or plain text
format.

[NOAA's Earth System Research Laboratory]: https://www.esrl.noaa.gov/

Let's take a look at those sources. We currently take measurements from:

  * [co2_mlo_weekly.csv]
  * [co2_mlo_surface-insitu_1_ccgg_DailyData.txt]
  * [weekly_mlo.csv]

[co2_mlo_weekly.csv]: https://www.esrl.noaa.gov/gmd/webdata/ccgg/trends/co2_mlo_weekly.csv
[co2_mlo_surface-insitu_1_ccgg_DailyData.txt]: ftp://aftp.cmdl.noaa.gov/data/trace_gases/co2/in-situ/surface/mlo/co2_mlo_surface-insitu_1_ccgg_DailyData.txt
[weekly_mlo.csv]: http://scrippsco2.ucsd.edu/sites/default/files/data/in_situ_co2/weekly_mlo.csv

As you can see, the format makes it difficult for consumers to easily and
reliably parse. Our platform scrapes and parses this data every hour and
updates our database with any new or updated values that may be present. We
handle any parsing errors so you don't have to. We expose the data so you can
just build things with it.

# Contribute
## Give A Fuck in 5 Seconds
1. Give us a star on Github. Click here: <!-- Place this tag where you want the button to render. -->
<a class="github-button" href="https://github.com/giving-a-fuck-about-climate-change/carbondoomsday" data-size="large" data-show-count="true" aria-label="Star giving-a-fuck-about-climate-change/carbondoomsday on GitHub">Star</a>
(needs header code from here https://buttons.github.io)

## Give A Fuck in 10 minutes
1. Help us get to #1 on Google. Raise our Google rank for "climate change chart": Use your blog or website to backlink our project from your website. This anchor tag
    <a href="http://carbondoomsday.com">climate change chart<\a>
2. Help Establish Scientific Credibility: Want to be a science advisor for the project, or know a scientist who should be connected?
3. Submit a New Idea: How can we apply climate data in new ways?
* Art Exhibits: Artist and Designer Purin Phanichphant says that "climate change must be felt not understood". How might the Carbon Doomsday API power work like Purin's ["Feel The Warming"](http://purincess.com/Feel-The-Warming) and ["Connect Our Efforts"](http://purincess.com/Connect-Our-Efforts)?
* Gaming: How might up-to-date carbon dioxide data enrich a VR game?
* Economics: "I'll bet you $100 that we hit 425 ppm of atmospheric carbon dioxide on or before 12/31/2024"
* And how can we stimulate the creation of more "Open Climate" APIs, beyond what carbon dioxide featured on Carbon Doomsday?

Submit An Idea
If you have an idea or a potential solution that would use the Carbon Doomsday API and want to share it with us, [Click here to share your idea](https://docs.google.com/forms/d/e/1FAIpQLScWObxJHjnV8uMW9ywqZRo2kgFYNZKmE7aGfhrsTxS-yWXGhw/viewform).

Full List of Project Ideas
All the great ideas we've seen for using the Carbon Doomsday API: [Click here to see list of all API ideas](https://docs.google.com/spreadsheets/d/1K2vnUnuCoTadRY-8XpUz9sH4JrzAX9odLnniiOa1780/edit?usp=sharing)

A Photo of Purin Phanichphant's "Connect Our Efforts" ([http://purincess.com](http://purincess.com))
![Purin Phanichphant's "Connect Our Efforts"](http://payload512.cargocollective.com/1/11/366961/12545237/PortfolioSlides2.013_670.png "Purin Phanichphant's 'Connect Our Efforts'")

# In the News

Read the latest about our project in the news!

  * Featured on the [HackADay] Hack Chat. Review the [chat log here].
  * [Here's a photo] of Tito at Mauna Loa Observatory where we source our data. Thank you to NOAA scientist Aiden Colton for the tour and discussion!
  * Featured at the [New Context Conference] in Tokyo, hosted by MIT Media Lab director Joi Ito
  * [No One Gives A Fuck About Climate Change] made the front page of [HackerNews] and kicked off our project!
  * http://datadrivenjournalism.net/featured_projects/carbon_doomsday_tracking_co2_since_1958

[HackADay]: https://hackaday.io/event/25601-climate-change-hack-chat
[chat log here]: https://hackaday.io/event/25601-climate-change-hack-chat/log/62377-climate-change-hack-chat-transcript
[Here's a photo]: https://photos.google.com/share/AF1QipNGtjAORfNkRHJIdltQJQbUrbWinVUyTMlrO9KElXeBJrjpjXcl2W6Z1_HCz7Vfhw/photo/AF1QipP5kP2e08PCYumZhO5dw0VMgwYHf4XR3CNhE9iU?key=Rl9pMVNWeFpyaUp3RFFySWVOMDhTMUNGbUtZdWt3
[New Context Conference]: http://ncc.garage.co.jp/en/
[No One Gives A Fuck About Climate Change]: http://titojankowski.com/no-one-gives-a-fck-about-climate-change/
[HackerNews]: https://news.ycombinator.com/item?id=14492180
