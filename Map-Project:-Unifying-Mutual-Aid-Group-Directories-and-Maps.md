## Problem Statement

There are many mutual-aid organizations popping-up all around the world to help people during COVID-19, and especially in the USA, where infrastructure is lacking and the country has [more cases and deaths](https://www.worldometers.info/coronavirus/) than any other country worldwide.

Unfortunately, there is no centralized source of information or directory listing all of these groups and initiatives, even on a national level. Instead, there are dozens of lists, maps, documents and spreadsheets (the majority of which are again US-focused) that each list different subsets of this data. This is problematic because there is no single place that anyone can go to (volunteer, or person-in-need) to find out which groups are operating locally, and how to get involved or request help.

If we play our cards right, we have an opportunity to help here and unify all these efforts, encouraging collaboration and coordination between mutual aid groups, and offer much greater visibility to those offering mutual aid.

Additionally, this information is vital for us to roll-out the core product. We need to coordinate with local groups and volunteer organizations to on-board people to our product, so understanding what the global landscape looks like will allow us to pick organizations early on where we can have a big impact.

## Information Use Cases

There are a number of different types of geo-coded data-points we may want to include in our map / database to help solve this problem.

### Self-Organized Groups

These are the main data-points that we're interested in collecting, that have numerous disjoint directories / databases scattered around the web.
https://github.com/reach4help/reach4help/wiki/https://github.com/reach4help/reach4help/wiki/https://github.com/reach4help/reach4help/wiki/Map-Project:-Unifying-Mutual-Aid-Group-Directories-and-MapsMap-Project:-Unifying-Mutual-Aid-Group-Directories-and-MapsMap-Project:-Unifying-Mutual-Aid-Group-Directories-and-Maps
**Existing Directories:**

* Google Doc: [Collective Care Is Our Best Weapon against COVID-19](https://docs.google.com/document/d/1uP49OQGhosfBN4BOYQvyy_Mu3mpCSOYzip13LksC-S8/edit)
* Spreadsheet: [Database of Localized Resources During COVID 19 Outbreak](https://docs.google.com/spreadsheets/d/1HEdNpLB5p-sieHVK-CtS8_N7SIUhlMpY6q1e8Je0ToY/edit)
* Map: https://www.mutualaidhub.org/ (data licensed under  Public Domain Dedication and License v1.0)
* List: https://itsgoingdown.org/c19-mutual-aid/
* Google Drive Folder: [State Directory of Mutual Aid Networks](https://drive.google.com/drive/u/0/folders/1tmWNKyhp2VvLSTUBzDHauUUeiAvyUttY)
* Google Drive Folder: [INTERCOLLEGE MUTUAL AID NETWORK](https://drive.google.com/drive/u/0/folders/1hAXA9pgZ4AVQD0DHc_xVz5Cokc0lqis0?fbclid=IwAR1k0j2ER9Ozbv_vnF-LTYIMMGoahFKkFiui-YPIGJ4ATz6EqIzKBIGpQLA)
* Map/CSV/Airtable: [NYC Mutual Aid Groups](https://mutualaid.nyc/groups/)
* PDF, informative: [COVID-19 Resources for Youth and Students (Search for "Regional Mutual Aid")](https://advocatesforyouth.org/wp-content/uploads/2020/03/Collaborative-Compilation-of-COVID-19-Resources-for-Youth-and-Students.pdf)
* Spreadsheet: [Covid 19 Mutual Aid Groups (UK, 4000+)](https://docs.google.com/spreadsheets/d/18P898HWbdR5ouW61sAxW_iBl3yiZlgJu0nSmepn6NwM/edit)
* Map: [Covid-19 ​Mutual Aid UK](https://covidmutualaid.org/) (source code: https://github.com/Covid-Mutual-Aid/groups-map) ([map](https://covidmutualaid.cc/))
* List: [Covid-19 Community Networks (Canada)](https://docs.google.com/document/d/1LsHkTBMS0YX_4F7OSAt55ppV0xICi50AXdF62vRw4W8/edit?fbclid=IwAR1vviyNThHuBYKfWe8Y2I1G0AOPJt-f8PzGUGDBZs65mNrqOIqvqU-9_Dg)
* Map: [Covid Entraide (France)](https://covid-entraide.fr/trouve-ton-groupe-local/)

### Hyper-Local Pods

Pods are a collection of people (around 5-30) that can mutually contact one-another to ask for and provide aid and support. A pod usually spans an extremely small area, such as a part of a street, or a collection of small streets.

There are a couple of mutual-aid organizations that are organizing into pods, including a few in the boston area. They have a process for creating a Google MyMap of their pods using information submitted to them by people in their area.
[The process](https://docs.google.com/document/d/1qv54kkGwJVe3YawxcGc9XaTNRtGIIO3MtfldC8V4HWo/edit) seems to be quite difficult and time-consuming, and not all mutual-aid groups that are organizing into pods may have the capacity to be able to follow this process. Providing a system for mutual-aid groups to easily plot their pods and provide a map to their residents could be extremely valuable. Particularly if the information could be mostly crowd-sourced by the "point-people" for pods.

**Existing Directories:**

* [MAMAS (Boston)](https://www.google.com/maps/d/u/0/viewer?mid=1502kJVz29cyu9qB_uLTLvujt0VET_Gc3&ll=42.39953255831901%2C-71.09423030268226&z=14) ([Instructions])(https://docs.google.com/document/d/1qv54kkGwJVe3YawxcGc9XaTNRtGIIO3MtfldC8V4HWo/edit)
* [Seattle Musual Aid: Neighborhood Pods](https://www.actionnetwork.org/event_campaigns/seattle-mutual-aid-neighborhood-pods)

### Individual volunteers

There are fewer public directories of geo-coded volunteers willing to help compared to directories of mutual aid groups, however this information is proving useful to some geographical areas. For example the community behind VolunteerAtlas, and a number of people that have reached out directly to ask if we plan to put individuals on our Map.

In rural areas, or places with lower population density, where mutual aid groups are less likely to form, this type of information could be very useful. Allowing individuals to list their contact information for people in need to reach out themselves.

**Existing Directories:**

* [Volunteer Atlas](https://www.volunteeratlas.com/)

### Other Datapoints:

* **Companies / NGOs:**
  A number of companies and other formal organizations are providing various forms of aid, such as trash collection, or food, or providing specific types of support for vulnerable people such as those with disabilities, or who are at risk of domestic abuse etc... While these aren't mutual aid groups, this sort of information is extremely valuble and should be plotted on the map.
* **Physical locations (e.g. shelters, supply depots etc...)**
  (Potentially the same category as above), there are a number of physical locations that may be important to map out that are provide things that people need, such as PPE or shelters. One way to think of this could potentially be as a sub-property of the above entity.
* **Fundraising Projects:**
  There are a number of projects that are solely fund-raising, and have limited geographical scope. These are also useful enough to plot!

## Strategy

We won't be able to do this in one-fell-swoop. We instead need to go through each of the existing information directories one-by-one, implement enough functionality to support their existing use-cases, and then partner with them to transfer their data to our platform, and redirect people to our project.

This requires us to start with as narrow a focus as possible, so that we can start transferring data as early as possible and reducing the confusion and data disjointedness as early as possible. We won't be able to support every type of data point from the get go, but we can expand over time, ensuring a good user experience for any of the users on our platform, be it organizations, organizers, or individuals.

Later on, once we have support for organizations in the core platform, this map project can be integrated into the core platform, linking datapoints to organizations. But we should try and be an established platform for information before then.

### Crowd Sourcing

A lot of the data that's currently available needs a lot of cleaning / cleansing to make it usable for us, including:

* Converting text locations to geographic info (lat,long,radius)
* Categorizing contact information
* Removing duplicates

And further improvements to the data can be made, including:

* Getting more accurate service boundaries, either:
  * OpenStreetMap boundary information
  * Drawing service area polygons
* Adding more detailed descriptions for groups / services

Doing this ourselves is infeasible, projects and groups are changing faster than we'd be able to keep up, instead we **MUST** make it possible for us to crowd-source this information, allowing either other volunteers, or the organizations / entities themselves to edit this information.

## Comparisons to other directories / lists, missing features / functionality

### Simple Lists / Spreadsheets

* Google Doc: [Collective Care Is Our Best Weapon against COVID-19](https://docs.google.com/document/d/1uP49OQGhosfBN4BOYQvyy_Mu3mpCSOYzip13LksC-S8/edit)
* Spreadsheet: [Database of Localized Resources During COVID 19 Outbreak](https://docs.google.com/spreadsheets/d/1HEdNpLB5p-sieHVK-CtS8_N7SIUhlMpY6q1e8Je0ToY/edit)
* List: https://itsgoingdown.org/c19-mutual-aid/
* Spreadsheet: [Covid 19 Mutual Aid Groups (UK, 4000+)](https://docs.google.com/spreadsheets/d/18P898HWbdR5ouW61sAxW_iBl3yiZlgJu0nSmepn6NwM/edit)
* List: [Covid-19 Community Networks (Canada)](https://docs.google.com/document/d/1LsHkTBMS0YX_4F7OSAt55ppV0xICi50AXdF62vRw4W8/edit?fbclid=IwAR1vviyNThHuBYKfWe8Y2I1G0AOPJt-f8PzGUGDBZs65mNrqOIqvqU-9_Dg)

To transform this information to make it usable in our current project would require accurately geocoding all the datapoints. However this is not an easily automatable task as many of the locations are at different granularities, e.g. street vs town vs county/state vs country... and there is more that needs to be encoded than a simple lat / long, as the service area / radius is important, especially for the larger projects.

A better way to deal with this could perhaps be to allow for datapoints without geolocation, then allowing for these points to be updated later on. (and crowdsourcing this information).

In addition, some people may prefer to see a list view of mutual aid groups, or be able to search the database, and we can display these entries there even if we don't have geolocations yet.

### [Mutual Aid Hub](https://www.mutualaidhub.org/)

This has a map & list with datapoints with this info:

* State + City
* Languages
* Links for `Offer Support`, `Community`, `General` and `Request Support` (no other contact information)

The map doesn't include service radii (or any other service radius information), additionally it doesn't allow for any contact information other than a URL. It also doesn't allow for arbitrary lat/long, or for county or state service areas.

Transforming this data to make it usable in our app as it currently stands would require us to add service radii manually, unless we allow for datapoints without this information, or for just lists (as above).

### Google Drive Folders

* Google Drive Folder: [State Directory of Mutual Aid Networks](https://drive.google.com/drive/u/0/folders/1tmWNKyhp2VvLSTUBzDHauUUeiAvyUttY)
* Google Drive Folder: [INTERCOLLEGE MUTUAL AID NETWORK](https://drive.google.com/drive/u/0/folders/1hAXA9pgZ4AVQD0DHc_xVz5Cokc0lqis0?

These will simply require a lot of work to transform the information into usable information in our project.

### Map: [Mutual Aid UK Groups](https://covidmutualaid.cc/)

This project is embedded in the [Covid-19 ​Mutual Aid UK](https://covidmutualaid.org/) website.

Similar to ours, except missing radius-information. We should see if we can combine efforts with this project as it's open source and we're relatively compatible at the moment. The project owner [Julian @tapjay](https://github.com/tapjay) seems to be quite overwhelmed with data-management at this point ([see this form](https://airtable.com/shrHitFm25IJ2bo10)), so we can probably help out with that!

### Map: [NYC Mutual Aid Groups](https://mutualaid.nyc/groups/)

This project has a very detailed breakdown of different mutual aid groups, and which areas they cover, down to the neighborhood, not just the borough or region.

It will take the most effort to be feature-complete with this project, and to be honest I (Sam) think we should aspire to be able to provide this level of detail and granularity to any region in our map. When planning data structures going forward, we should think about this.

They're using AirTable for registering new groups and tracking data.

In addition to the data we're currently collecting, this map also has details on:

* Group Structure
* Community Focus (e.g. Seniors & elders, Healthcare workers , People with disabilities and chronic illnesses/immuno-compromised)
* Issue Focus (e.g. "TGNCIQ Justice, Immigration, Education, Health, Environment, Housing, Criminal Justice, Labor/Workplace")
* Languages Supported
* Leadership (e.g. Youth, Black/indigenous/people of color)

## Map v0.1 Product Plan / Roadmap

Although the current map is lacking in information compared to other solutions (listed in this page) for those countries with solutions, our map has more of a global focus, and is already useful / valuable for countries and regions that don't already have their own dedicated system for tracking their aid.

So rather than halt promotion of the map until we're able to incorporate all these existing data-sets, we have decided to continue with our plan of promoting the map, but focusing on regions where there are no existing data-sets.

Before we can do this, there are a number of issues we need to tackle that are listed in this epic: https://github.com/reach4help/reach4help/issues/413

In addition to this, to help with visibility the most, it feels like the right thing to link to existing maps / good resources for countries that have it from our map, e.g. display a banner when people are looking at NY / America / UK / France (where existing solutions are, and link to them). (see: https://github.com/reach4help/reach4help/issues/415)

## [DRAFT] Map v0.2 Product Plan / Roadmap

* Create a bare-bones database for mutual-aid organizations that allows:
  * importing incomplete / partial data (e.g. from tables / spreadsheets above)
  * Crowd-sourcing:
    * New entries
    * Updates / Edits
    * Deduplication (hiding duplicate entities)
    * Enhancing information
      * Transforming place names -> lat,long,rad
      * replacing lat,long,rad with polygon info (from OpenStreetMap)
  * Allow for viewing the data in a list format
  * Allow for searching the data (algolia?)
* Update Map to:
  * display information from this database
  * display polygons for servica areas
