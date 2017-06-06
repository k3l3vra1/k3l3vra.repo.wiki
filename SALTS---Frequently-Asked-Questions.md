### What is SALTS?
_Basic Concept_  
The idea behind the addon is to remove the dependency on a single site for sources of playable (hoster) links for TV Show episodes and Movies.

_Detailed Description_  
The way the addon works is it uses [Trakt.tv](http://trakt.tv/) for content discovery, metadata, artwork, list management, and general browsing of movie/TV Show content in the addon. Hoster aggregation sites (e.g. PrimeWire.ag) are then only used when starting playback for an Episode or Movie. The addon is designed from the beginning to add new hoster aggregation sites quickly. At the moment it takes me less than an hour, on average, to add a new site to the addon.

Note, due to the heavy usage of [trakt.tv](http://trakt.tv/) in the addon, the addon works best when you have an account there. The addon will provide some basic functionality without one, but significantly more if you have an account.

### What do you mean by "hoster aggregation site"?
A hoster aggregation site is a website that collects and provides multiple links to file lockers (a.ka. hoster sites) for various TV Shows, Episodes, and Movies. Examples of such sites are PrimeWire.ag and IceFilms.info. The addon uses "scrapers" (i.e. small purpose built plugins) to discover the content on each of these hoster aggregation sites and to associate them with trakt.tv TV Shows, Movies and Episodes.

### How do I correct the addon when it has picked the wrong sources for a TV Show, Movie or Episode?
Firstly, most of the time you won't have to worry about this. In my development & testing, the addon is right about 90%-95% of the time. However, some sites are better than others as the addon's ability to find the right content on each hoster aggregator site is only as good as the facilities on that site. Also, keep in mind though that it's not strictly necessary for the addon to be right 100% of the time as sources are pulled from many different sites.

When that addon is wrong though, it can be corrected through the "Set Related Url" function. SALTS uses the functions available on each site to associate trakt.tv TV Shows, Movies Seasons, and Episodes with the pages on each hoster aggregation site. These associations are called "Related Urls". In order to change a Related Url, bring up the context menu on a TV Show, Movie, Season or Episode. For TV Shows, Seasons and Movies, there will be two choices, "Set Related Url (Search)" and "Set Related Url (Manual)". For Episodes, there is only "Set Related Url (Manual)." Either choice allows you to change the page that the addon will use to look up sources for that item on each hoster aggregation site. The difference between "Search" and "Manual" is, "Search" allows you to search each site and shows you the returned results so that you can pick the right result as the "Related Url". "Manual" requires you to type the new Related Url yourself.

The first thing that happens when you select either choice is the addon will try to find the currently selected item for each hoster aggregation site and shows you the related urls it believes are correct.  If everything looks correct, there is nothing for you to do. If, however you believe one of them is wrong, then you can select it. Once you've made a choice, If you are using "Manual" then you will be presented with a keyboard to manually type the new Related Url. If you are using "Search" then the addon will show you search results for that content type, title and year, and season (if applicable) from that site. Once you choose a result the addon will then use the url for that result on that site from now on for this directory item. In none of the results are correct, you can also do a Manual Search. You can keep repeating the manual search until you find the matching content for that site. In some cases, it's helpful to go to that particular site, try different searches until you get back the result you want, and then do this same search in the addon. 

_Helpful Notes_
* **NEVER** include the site name (i.e. the http://example.com part) in the Related Url. The addon will add this on as needed when requesting data from the site. This is because some people need to use other site names for some sites.
* When you change the Related Url for a TV Show or Season, it also resets all the Related Urls for that site for the episodes of that TV Show/Season because the TV Show/Season Related Url is what contains links to the episodes.

### If "Set Related Url (Search)" is so much easier to use than "Set Related Url (Manual)," why do both exist?
"Manual" serves several purposes, such as:

1. Sometimes site have different naming for episodes than trakt.tv and most sites don't support searching for individual episodes. In this case, you can use "Set Related Url (Manual)" on the episode to force the addon to pull sources from a particular page.
2. Not all hoster aggregation sites support some kind of TV Show or Movie discovery function. In that case, the only way to set the related url for that site is to enter it in "Set Related Url (Manual)"
3. If you set the Related Url to blank via the Manual function, then the next time the addon needs to lookup sources for that item, it will re-execute it's internal algorithm to find the related url again.
4. It can be helpful if the site's search function isn't working or won't return the correct results.

### How do I know if the Url that the addon is using for a particular site is correct?
The easiest way is to visit the site in your browser and compare the url when looking at the correct page with the url that the addon shows as the Related Url. When using the "Set Related Url" function the following are the pages the addon expects to be the Related Url for each content type:
* Movies: the page that has file locker links for that movie
* TV Shows: the page that contains links to all the episode pages for that TV Show
* Seasons: the page that contains links to all the episodes for the Season of that TV Show
* Episodes: the page that has file locker links for this specific episode.

### What does "Set Addic7ed TVShowID" mean?
The Addic7ed TV Show ID is used to match subtitles on the [Addic7ed.com](http://addic7ed.com) website with TV Shows in the addon. When subtitles are turned on, SALTS will attempt to determine the Addic7ed TV Show Id automatically. When SALTS gets it wrong, you can override the value yourself by setting the TV Show ID via the context menu on any TV Show directory item. To determine the correct TV Show ID. Visit the [Addic7ed.com](http://addic7ed.com) site and browse to the TV Show page in question. The TV Show Id will be the number in the url for that page following "/show/".

### How do subtitles work?
When Subtitle Indicators are turned on, each episode listing will include a ending on the label of "(SRT: <info>)". If a complete subtitle exists that meets the Language, Hearing Impaired, and HD requirements in settings, then the text will be in green. If a partially complete subtitle exists the text will be in yellow. If no matching subtitle exists, then text will be in red. The text in the <info> portion will be the most detailed matching subtitle available. In addition to subtitle indicators, the add-on can also automatically download the best matching subtitle available. Downloaded subtitles can also be configured to be shown automatically when playback is started if it is downloaded.

_Helpful Notes_
* The language specified in the addon settings must match the language text on the [Addic7ed.com](http://addic7ed.com) site **EXACTLY**.

### What are "Other Lists"?
"Other Lists" are lists on the trakt.tv website that are owned and maintained by other users. SALTS allows you to add these other lists to the "Other Lists" section of the addon. In order to add another user's list in the addon, select "Add another user's list" from the "Other Lists" section. Then, type the username of the user that owns the list. SALTS will then show you all the lists that you can see from that user. Choose the one you want added. Henceforth it will show up in your "Other Lists" section.

_Helpful Notes_
* Note, lists are specific to the section in which they are added. That is, lists added in the TV Shows section will only show TV Shows in that list. If you want to see Movies in the same list, also add it in the Movies section.
* Once you've added one list from a particular user, you can more easily add more from that user by bring up the context menu on any of their lists and selecting "Add more from..."
* You can copy all the items on another user's list to one of your own lists by selected "Copy to my list" from the other lists's context menu. Note, this is a one time action. The lists will not stay syncronized.

### How do I remove a show from My Next Episodes and/or My Calendar?
For My Next Episodes, go to the [My Progress](https://trakt.tv/users/me/progress) page on trakt. For My Calendar go to the [My Calendar](https://trakt.tv/calendars/my/shows) page on trakt. In both cases, click the little circle with a slash through it next to the TV Show to remove it from that page on trakt as well as the associated view in SALTS. The list of hidden shows is cached in SALTS for 24 hours, so it may take a while for the change to show up. You can restore shows from the [Hidden Items](https://trakt.tv/settings/hidden) page on trakt.

### Why isn't my Kodi and/or trakt.tv watched status updated automatically?
SALTS depends on the official trakt.tv addon to automatically update your watched status on trakt.tv as you watch content from either the library or from within SALTS. You can test to see if the official addon is scrobbling properly by starting a video and then checking to see if it shows as currently being watched in http://trakt.tv/dashboard. In addition, you can configure the trakt.tv addon to synchronize your Kodi library watched status and your trakt.tv watched status on a regular basis. SALTS triggers a "silent sync" each time playback from SALTS is stopped. Install and configure the official trakt addon from the official kodi repository.

### How should I use SALTS?
There are MANY WAYS to use SALTS but the two popular methods are:  
**SALTS Native** - This method is really the intended way for SALTS to be used because it takes full advantage of the fact that SALTS is married to Trakt. This model relies on the Trakt API for mostly everything.  
**SALTS Legacy** - SALTS Legacy uses the older model that some other addons use to merge themselves with the local Kodi Library. While this method works with SALTS, it is not the method I use, so it does not get the most development focus.

**Native**  
PROs - Everything comes from Trakt; Not much to setup; requires no local library; Multiple installations look identical with next to no setup; no local storage necessary  
CONs - Because everything comes from Trakt there is a brief delay while loading of most functions; if Trakt is down you cannot browse or do much in SALTS.

**Legacy**  
PROs - No load times -- everything is local; can use native Kodi and Skin widgets to browse library; can browse library if Trakt is offline  
CONs - Requires a good bit of setup on each machine; requires local storage

_Both methods work better when using a trakt account, though limited functionality is available in Native mode without one._

**SALTS NATIVE METHOD**  
For Movies --  
Once you setup a Trakt account, you can create lists either in SALTS or on the Trakt website (or even any Trakt enabled application) to keep track of movies you would like to watch. There is a default list called watchlist that behaves specially: when you watch something on it, it is automatically removed. You can also use the search function in SALTS to find a movie and watch it directly without using any lists.

For Television --  
Install the official Trakt addon. Configure it to scrobble TV and Movies to Trakt. This will mark episodes and movies as watched as you watch them. Now watch an episode of a show you enjoy. "My Next Episodes" (MNE) In SALTS will now show the next episode of that series. Do this for a few shows and you will see MNE gets populated quickly. You can control the order of episodes in MNE in SALTS settings. "Activity" pushes the episodes of the show you are watching most recently to the top; "Recently Aired" pushes the newest episodes to the top, etc. "My Calendar" will also now be populated with weekly views of the shows you watch. Also, shows hidden from the "Progress" page on Trakt will no longer show up in MNE. Shows hidden from the calendar on Trakt will no longer show up in "My Calendar" in SALTS. TV Shows that have been completely watched and are now ended can also be excluded from MNE in SALTS settings.

**SALTS LEGACY METHOD**  
When using this method, you will want to create a list for Movie and TV subscriptions on the Trakt website. **DO NOT USE THE WATCHLIST**. The Movies and TV Shows on these lists will be scanned into the standard Kodi library thus allowing you to use other Kodi functions that require a library (e.g. skin widgets). Detailed instructions no how to setup SALTS subscriptions are answered in this [FAQ Answer](https://github.com/tknorris/tknorris-beta-repo/wiki/SALTS---Frequently-Asked-Questions#how-do-i-add-shows-and-movies-to-the-kodi-library-from-salts).

If you are coming from another add-on and have a library of strm files from it, you can have the official
Trakt addon "sync" your Kodi library to your Trakt collection. Then, from the context menu of a list in SALTS you can copy your collection into that list. You can then use this list as a subscription list in SALTS.

### How do I add Shows and Movies to the Kodi library from SALTS?
There are two ways to add a show to your library.

1. **Add to Library**: Click "Add to Library" on the TV Show or Movie. This option will only add the show as it exists at that time it is added and not update it as episodes air.  
2. **Subscribe**: Specify a subscription list; Turn on Library Integration; then add that Show or Movie to your subscription list. This option will update the show as episodes air (at the time a subscription update runs), but requires a trakt.tv account such that you can create a list on trakt.

SALTS is an add-on built around trakt, so you can only get limited functionality without having a trakt account. If you are concerned about privacy, you can create your trakt.tv account as private such that no personal data is exposed publicly.

[This article](http://www.tvaddons.ag/salts-subscriptions/) also contains detailed information on how to set up SALTS Subscriptions. 

_Helpful Notes_
* "Directory" source selection mode can not be used from the library. Kodi does not allow addons to create directories in the Video Library, therefore it is not possible.
* The "Custom Progress Dialog" that shows as scrapers are requesting sources is turned off by default from the library. On some systems this dialog will causes Kodi hard crashes/freezes. If you enable that option and start getting strange Kodi behaviour, then disable it. Not all systems are affected by this bug.

### Is there a way to subscribe to my entire Movie/TV Show Collection without adding them one at a time?
Yes, setup your subscriptions as described above. Then go to My Lists; then using the context menu on your subscription list, select "Import from Collection". Note, you will have to do this separately for both movies and TV Shows.

### How do I change the list I'm using for subscriptions or favorites?
Go to My Lists. Select the list you want to now be the subscription list. Bring up the context menu on that list, select "Set as Subscription List" / "Set as My Favorites List."

_Helpful Notes_
* If you use your Watchlist as a subscription list, then **EACH** time you watch one episode of the show, **THE SHOW** will be removed from the Watchlist. This is how the Watchlist is designed to work on the trakt.tv website. If you don't want that to happen, don't use the Watchlist as your subscription list. Also, see this trakt.tv [KB article](http://support.trakt.tv/knowledgebase/articles/154739-why-do-things-get-removed-from-my-watchlist-after) for more information.

### When using Library Integration, what do I do when the show or movie is scraped into Kodi incorrectly?
There are two ways to deal with this issue.

The simplest way is to enable the option in Addon Settings->Library Integration tab called "Create NFO files for TV Shows & Movies". This will give a hint to Kodi what the correct info is when it attempts to scrape the Movie or TV Show. If this setting is set to "Won't Scrape" NFO files will only be created for strm files that have their name modified. The added benefit to this approach if the library is shared or has to be re-scraped, it can be done mostly hands-off.

If you don't want to use nfo files you can manually correct the Movie/TV Show one-by-one by following these steps:

1. If the Movie or TV Show scraped into Kodi's Library, but is incorrect, then highlight it in the Library. If it didn't scrape in at all, then go to the "Video->Files" view and highlight the folder for that TV Show or Movie.
2. With the correct object highlighted, press "I" or bring up the context menu and select "TV Show/Movie Information"
3. In the information dialog that pops-up, select "Refresh." This will give you other matching options to choose. If none of the options match, select "Manual Search" and provide alternate searches to find the TV Show or Movie.
4. Once you see the TV Show or Movie you want, select it and Kodi will re-scrape it into the library.

_Helpful Notes_
* DO NOT rename the Movie or TV Show folder. This will not work as SALTS will just recreate it on the next subscription update and then you'll end up with two: one you renamed and one SALTS creates.

### How do I recover from "DatabaseError: database disk image is malformed"?
This is usually caused by force stopping Kodi while the addon is writing to the database. If you want to avoid this, try not to force-stop Kodi or turn your your machine off while the addon is processing data. Once you receive this message, the data in the database is corrupt and can no longer be easily recovered. To recover from this situation, the DB needs to be reset. You can reset the DB two ways:

1. Go to Addon Settings->Database Tab->Reset DB
2. Using Kodi's File Manager, add a source with path "special://database", then delete the file called "saltscache.db" in that path.

### How can I maximize performance for getting sources on slower hardware (e.g. an RPi)?
First, strongly consider upgrading your hardware if possible. SALTS pushes the hardware very hard during getting sources and, as a result, faster hardware can show significant performance benefits. For example, an HTPC running an Intel I7, SSD and 8GB ram can retrieve sources in less ~7 seconds. If that's not an option, consider the following options:

1. Consider increasing your scraper timeout in addon settings. The default is 20 seconds which is fine on fast hardware (e.g. Intel I3 or better), but on smaller arm boxes (like the Pivos or RPi) may not be enough. Keep increasing it as much as you can stand. Some people run as much as 60 seconds.
2. Consider changing "Source Selection Method" to "Directory" rather than "Dialog" This won't improve the performance of getting sources but it will prevent having to rebuild the source list when playback of a source fails.
3. Go to Scraper Sort Order and make sure the scrapers are in an order you are happy with. Then starting from the bottom, start disabling scrapers a few at a time and then retrying to get sources. Keep doing that until you stop seeing more than one or two scraper timeouts. Alternatively, you can start from the other end and turn all scrapers off, and turn them on one by one until you start seeing timeouts again. Note, don't test the same movie/episode over and over as lots of information is cached and therefore later get sources requests will always be faster than the first.
4. You can try [moving the SALTS DB off to a USB flash drive](http://kodi.wiki/view/HOW-TO:Change_settings_folder_for_Android) since it's MUCH faster than an SD Card/Internal storage. This will minimize DB locking which can happen when SALTS tries to record the source results from each scraper.
5. If you have another box on the same network that is always on and is faster than this box, you can try using a MySQL DB for your SALTS DB and running the DB on that other machine. This will offload the heavy lifting of all the DB writing to a machine that can keep up.
6. "Filtering Unusable Sources" is an expensive operation. On slower hardware it may take as much as 20-30 seconds for this step alone. To stop that, go to Addon Settings->Source Management->Filter Unusable Sources and disable it. You will get source results that can't be used, but you won't have to wait as long.
7. You can also disable "Pre-test All Direct sources" in the "Source Management" tab of add-on settings. While not as expensive as Filtering Unusable Sources, it does take some time.
7. Lastly, one thing you can do in terms of user behaviour to minimize your perception of the wait time is to use "Set Related Show Url (Search)" on TV Shows before you request episode sources. This will allow SALTS to first locate the show on each site before you ask for episode sources, effectively breaking the task up in to 2 steps. SALTS caches *LOTS* of information, so doing this once for each show ahead of time can make a big difference when getting episode sources. Note, you only have to do this once for the show. Once SALTS is locked in on the show, it will use that information going forward rather than searching again.

### What does "FL: XX" mean on each scraper in the "Scraper Sort Order" menu?
What FL specifically stands for is "Failure Level". You can set the "Failure Level" threshold in settings. When a scraper's FL value exceeds the FL threshold in settings, the scraper will be automatically disabled if "Automatically Disable Ineffective Scrapers" is set to "On" or trigger a disable prompt if it is set to "Prompt".

The way FL increases is: each time a scraper times out, its FL goes up by 5. If the scraper does not time out, but returns 0 sources, its FL goes up by 1. If a scraper does not time out and returns at least one result, then its FL is reset to 0. The FL disable threshold check is only done when opening the main menu in SALTS.

If you are prompted to disable a scraper and choose not to, then it effectively disables FL checking for that scraper indefinitely and its FL will read "N/A" in scraper sort order.

You can reset a scraper's FL to 0 at any time, using the scraper's context menu in "Scraper Sort Order." Resetting the FL on a scraper that has an FL value of "N/A" resets it's FL to 0 as well as re-enabling FL checking on it.

### Is there a way I can filter out x265 (a.k.a. HEVC) results?
No, not directly. x265 is the future, so replace that aging hardware now! There are many systems available that can play x265 just fine. In the meantime if you are desperate to not see them, your only two options with SALTS are to either disable the scraper(s) that are giving you x265 results or set maximum allowed quality lower than 1080p since almost always x265 is 1080p.

### I see some kind of error in the log about "no module named urlresolver" or a similar urlresolver error?
Every time we update URLResolver a small number of people get this error. I think it happens due to a small difference in when the cache on the repository server is reset for different files. Regardless of the reason, some people's URLResolver seems to fail to update properly and end up only partially installed. Also, you can not easily directly uninstall URLResolver from within Kodi because other addons are dependent on it. Therefore, to fix the problem, delete the directory special://home/addons/script.module.urlresolver and then reinstall URLResolver from [fusion](http://fusion.tvaddons.ag/kodi-scripts/). 