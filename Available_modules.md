# Available Garbage calendar collection modules

## m_burgerportaal
This script is for the site [21burgerportaal.mendixcloud.com](https://21burgerportaal.mendixcloud.com/) used by: assen, bar, rmn.
Set the config field PBPName to one of these: 'assen'/'bar'/'rmn'.

## m_csv (manual input)
This module can be used to manually provide the garbagetypes and collect dates.
These dates are provided in an input file defined in the configfile e.g.:

```lua
input_csv_file = "gabagecalendar/data/garbage_input.csv"
```

The file format is:

```text
garbagedate;garbagetype
20-1-2025;papier
23-1-2025;GFT
```

## m_deafvalapp
This script is for the site deafvalapp.nl for the municipalities Bergeijk, Bladel, Boekel, Boxmeer, Buren, Cuijk, Culemborg,
Echt-Susteren, Eersel, Geldermalsen, Grave,Helmond, Lingewaal, Maasdriel, Mill en Sint Hubert, Neder-BetuweNeerijnen,
Oirschot, Reusel-De Mierden, Sint Anthonis, Someren, Son en Breugel, Terneuzen, Tiel, West Maas en Waal, Zaltbommel.

## m_mijnafvalwijzer & m_mijnafvalwijzer_api
This script is for the site mijnafvalwijzer.nl and originally based on the idea from this thread/posts by zicht @ http://www.domoticz.com/forum/viewtopic.php?t=17963 and script version by nf999 @ http://www.domoticz.com/forum/viewtopic.php?f=61&t=17963&p=174908#p169637  
This script is also used for **Rova**, which requires this in the config: **Hostname = 'afvalkalender.rova.nl'**  
Used for the municipalities supported by Rova like: Amersfoort, Bovenveld, Raalte, Steenwijk, Winterswijk and Zwolle.

## m_montferland
This script is for the site www.montferland.afvalwijzer.net used by the municipality Montferland.

## m_omrin
This script is for the site https://www.omrin.nl/bij-mij-thuis/afval-regelen/afvalkalender used by municipalities in Friesland.

## m_opzet & m_opzet_api
The <b>m_opzet.lua</b> module script is a generic screen scraping script for all municipalities that use the service of OPZET.NL.
check their website for supported municipalities: http://www.opzet.nl/afvalkalender_digitaal or check the afvalkalender of your municipality and check whether it refers at the bottom of the page to "Ontwerp & techniek: Opzet".<br>
The <b>m_opzet_api.lua</b> script is created for those municipalities that use OPZET but do not support the screen scraping (m_opzet.lua) version on their website.

## m_recycleapp-be
This script is for the site recycleapp.be (use to be www.ophaalkalender.be) for the municipalities supported by https://www.fostplus.be

## m_rova_api (decommisioned)
Please use **m_mijnafvalwijzer** & **m_mijnafvalwijzer_api** and changewhich requires this in the config: **Hostname = 'afvalkalender.rova.nl'**    
Used for the municipalities supported by Rova like: Amersfoort, Bovenveld, Raalte, Steenwijk, Winterswijk and Zwolle.

## m_ximmio
This script is for the site https://wasteapi.2go-mobile.com/api for the municipalities supported by https://ximmio.com/referenties/ like Almere.

## m_zuidlimburg (RD4)
This script is for the site www.rd4info.nl for the municipalities in Zuid Limburg.
