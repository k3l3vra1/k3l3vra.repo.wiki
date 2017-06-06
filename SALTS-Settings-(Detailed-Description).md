#### General Tab
* Addon Theme: Specified the background fanart and icons used for each menu item. **Note, the "SALTS Themepak" must be installed in order for any themes to work.
* Mute Notifications: When enabled, this will prevent all SALTS notifications from making a "bing" sound when presented.
* Calendar Start Day: This setting specifies the default start day, relative to today, that all Calendar views will begin on. For example, -1 means yesterday, 0 means today, and 1 means tomorrow.
* Show air time on calendars: This setting defines whether or not the air time of an episode is shown on the calendar views. The value may either be Off, or 12 hour (e.g. 1PM) or 24 hour (e.g. 13:00).
* My Collection Sort Order: This is the default sort order for the collection views. Possible values are:  
**Previously Collected**: Most recently added item to the collection is last   
**Recently Collected**: Opposite of Previously Collected  
**Title**: Alphabetically by title  
**Year**  
* My Next Episodes Sort Order: This is the default sort order for the My Next Episodes views. Possible value are:  
**Activity**: New episodes from most recently watched shows are show first.  
**Title**:  Alphabetically by title  
**Most Completed**:  Shows that have the highest percent completed are shown first  
**Least Completed**:  The opposite of Most Completed  
**Recently Aired**:  Episodes that have most recently aired are shown first  
**Previously Aired**:  The opposite of Recently Aired
* Watchlist Sort Order: This is the default sort order for the Watchlist. Possible values are:  
**Previously Added**: Most recently added item to the watchlist is last  
**Recently Collected**: The opposite of Previously Added  
**Title**: Alphabetically by title  
**Year**  
* Include Watchlist in My Next Episodes: This will include TV Shows in your watchlist in the My Next Episodes view. When enabled, this causes shows that you've never watched but have their first episode aired to show up in My Next Episodes if they are in your watchlist.
* Exclude Completed, Ended Shows from My Next Episodes: This will prevent SALTS from checking progress on shows that have a status of "ENDED" and you have watched all aired episodes of this show. Note that if you want to reset one show to force it to appear again in My Next Episodes, you can select "Include in My Next Episodes" from the context menu on the TV Shows anywhere that TV Show appears.
* Show unaired episodes in My Next Episodes. By default, My Next Episodes will only show episodes that have aired to be watched from My Next Episodes. When enabled, SALTS will show future episodes in this view as well.
* Show Season 0 in Seasons View: When enabled, SALTS will show a "Season 0" entry in all TV Shows. Season 0 is generally where specials for a TV Show are listed.
* Show unaired episodes in Seasons: If enabled, SALTS will show future episodes in the Seasons view for TV Shows.
* Show an indicator on Unaired Episodes: If enabled, future episodes will show up in orange.
* Show episodes with unknown air date: If enabled, then SALTS will show episodes that have no air date listed on trakt. 

#### User Interface Tab
* Show XXX: When enabled, the menu item of that name will be shown in both the Movies and TV section.
* Default Movies/TV Shows/Seasons/Episodes View: This is the default View ID SALTS will use when showing content of that specified type. Note, these values can be set from the Settings->Set Default Views as well without knowing the View ID for you skin.

#### Trakt.tv Tab
* How do I authorize SALTS to access my trakt.tv account?: This setting can be selected to perform the trakt.tv PIN authorization for SALTS. Once a user has authorized SALTS to access their trakt.tv account, this setting is replaced by the "Authorized Trakt User" setting below.
* Authorized Trakt User: This settings can be selected to perform a trakt.tv re-authorization for SALTS. Otherwise, the trakt.tv userid and username SALTS is currently configured for is shown.
* Use HTTPS: When enabled, SALTS will use HTTPS for all trakt API calls.
* Trakt Timeout: The number of seconds without a response before a trakt call is treated as a timeout. Note that some SALTS functions make multiple trakt calls, therefore the actual wait time may be a multiple of the trakt timeout for some functions.
* Trakt Page Size: Some trakt API methods return a page of data at a time. The number of items in each page is specified by this setting.
* Use Trakt Bookmarks: When disabled, SALTS uses resume points stored in the local SALTS DB. When enabled, SALTS will use the resume points that are stored on the trakt.tv website when starting a video. Using trakt bookmarks allows the same resume point to be used across multiple machines. However, since trakt bookmarks can not be viewed via the trakt.tv website, the "Trakt On Deck" function in SALTS can be used to view (and delete) them.
* Cache watched status: When enabled, the user's watched history is cached for 15 minutes. When disabled, the user's watched history is retrieved from trakt.tv every time it is needed. When selecting "Mark as Watched/Unwatched" and using cached watched status, the result of the mark action won't be visible in SALTS until the cache expires. The trakt.tv website can be checked however to verify the watched status was updated.
* Cache Collection: When enabled, the user's collection is cached for 8 hours at a time.
* Include People: When enabled, The director, editor and cast are retrieved for each Movie, TV show, or Episode being presented. Getting this information requires a separate trakt API call for each item in the list. As a result, this can drastically increase the time required to show a list. To mitigate this, the "people" information is cached for 30 days at a time.
* Minimium Image Size: Trakt.tv returns [multiple image sizes](http://docs.trakt.apiary.io/#introduction/images) for most assets. On smaller screens, large HD images are a waste of bandwidth and storage. SALTS will use the smallest image provided by trakt for an asset that is the same size or bigger than the value of this setting.

#### Library Integration
* TV Show Folder: This is the folder that TV Show folder and strm files will be added to when a subscription update runs.
* Movie Folder: This is the folder that Movie folder and strm files will be added to when a subscription update runs.
* Automatically Update Subscriptions: When enabled, subscription updates will run on the Interval specified in the next setting. My Subscriptions can be checked for when the next subscription update is scheduled. Note that sometimes Kodi will need to be restarted to recognize that subscription updates have been enabled.
* Update Interval: This setting specifies how often subscriptions will be updated in hours.
* During StartUp?: When enabled, subscriptions will be updated when Kodi is started.
* During Playback?: When enabled, subscription updates will run during playback. When disabled, subscription updates will be delayed until playback stops.
* Require Site Page for Movies?: When enabled, a strm file will not be created unless at least one scraper has a page for that movie. Note that this will not check if any site actually has a source, just that a page exists on the site.
* Include specials in library?: When enabled, strm files will be created for episodes assigned to Season 0 on trakt.
* Include episodes with unknown air dates?: Normally, strm files for episodes are not created until the airdate for that episode is in the past. When this option is enabled, episodes that have an unknown airdate are also added to the library.
* Skip movies/episodes that exist locally?: When enabled, strm files will not be created for movies and episodes that are already in the kodi library. Note that these files must be actual video files and not other strm files.
* Update Library Afterward?: When enabled, a library update will be triggered automatically when subscription updates complete.
* Show Notifications?: When enabled, a notification will be shown when subscription updates are run.
* Include Movies?: When enabled, movies will be included in subscription updates.
* Prune Ended Shows?: When enabled, shows that have a CANCELLED or ENDED status will automatically be removed from the subscription list on the next subscription update after the strm files for the show have been created. The purpose of this setting is to prevent shows from being continually checked when no further episodes will appear.
* Create tvshow/movie nfo file for?: Sometimes TV Show and Movie folders and strm files must be modified when being created because they contain characters that can not be included in a folder or file name. When this happens, Kodi will frequently not be able to properly scan these files into the library automatically. This option will create an nfo file that Kodi can use to properly scan the strm file into the library. When this setting is set to "None", nfo files are never created; when set to "All" they are always created; When set to "Won't scrape" the nfo files are only created if the folder or strm filename have been modified.

#### Source Management
* Auto-Play Sources: When this setting is enabled, SALTS will walk through the source results from top to bottom and play the first working source. Note, auto-play will not work 100% of the time. It is possible that a source will exist, but fail to start when passed back to Kodi. In this case, auto-play will fail. When this happens, "Select Source" in the context menu can be used to select a source manually.
* Source Selection Method: When "Dialog" is chosen for this setting, source results are presented in a pop-up dialog menu. When "Directory" mode is chosen for this setting, source results are presented in a directory. **Note that "Directory" mode only works from within the addon because Kodi does not allow addons to create directories in the video library.**
* Show Custom Progress Dialog from Library: SALTS uses custom progress dialog windows during the "Get Sources" process to provide the user with more detailed feedback. These custom dialogs can freeze/hard crash Kodi when used from the library on some systems. If you are experiencing hard freezes when playing from the library, disable this option.
* Show Download Option: When enabled, SALTS will show a "Download Source" option in the context menu of movies and episodes. Selecting this option will attempt download, rather than stream, the movie or episode. Note that downloading will not work 100% of the time as some sources do not allow downloading.
* Show Download Progress: This settings may have one of 3 values: Off, Window, Background. When set to "Off" download progress is not shown. When set to "Window" a modal progress dialog is shown while downloading a file. When set to "Background" download progress is shown in a background progress notification.
* TV Show Download Folder: This is the folder that downloaded episodes are stored in.
* Movie Download Folder: This is the folder that downloaded movies are stored in.
* Scraper Timeout: This is how many seconds SALTS will wait for responses from scrapers before presenting the results. When set to 0, SALTS will wait forever for results from all scrapers.
* Maximum Source Results: When this value is greater than 0, SALTS will stop waiting on source results as soon as the number of source results exceeds this value. Note that since SALTS stops waiting as soon as this condition is satisfied, if the first N results are all low quality, then only low quality results will be shown.
* Filter Out Unusable Sources: When enabled, SALTS will check each indirect source result to ensure that it can be handled by URLResolver. If a source can not be handled, then it will be thrown out of the source results.
* Show Debrid Supported Sources in Green: When enabled, all source results that can be handled by an enabled Universal Resolver will be shown in green. In addition, a 3 letter abbreviation will be shown in parenthesis at the end of the link for each Universal Resolver that can handle this link (e.g. REA = Real Debrid).
* Pre-Test All Direct Sources: When enabled, SALTS will test each direct source result to ensure it should be usable. For the technical minded, this test consists an HTTP HEAD request with a one second timeout on the source result. Any timeout or any HTTP error code that is not a redirect is treated as a failure.
* Source Exclusion List: This is a comma separated list of hosts that should be excluded from the source results. Note that each item in the list is substring tested to the host values in the source results. For example, "example.com" in the Source Exclusion List will filter out "example", "example.com" or even "exa" hosts in the source results. However, a value of "example" in the Source Exclusion List will not filter "example.com".
* Maximum Allowed TV Show Quality: Any episode source results with a quality greater than this value will be thrown out of the source results.
* Maximum Allowed Movies Quality: Any movie source results with a quality greater than this value will be thrown out of the source results.
* Match episode airdate when season & episode fails: The default way SALTS attempts to find episodes on scraper sites is by matching the Season Number and Episode Number with the values on the scraper site. For many reasons, this matching will not work 100% of the time. When this setting is enabled, SALTS will try to match the episode's airdate on the scraper site if the Season & Episode matching fails on that scraper site. Note, this matching is only attempted for the small subset of sites that are known to include airdates on episode pages.
* Match episode title when season & episode fails: This setting is similar to the previous one, except it tries to match on episode titles when the season & episode fails. If a scraper site supports both episode airdates and episode titles, then an airdate match will be attempted before title matching. As with airdate matching, only those sites that include episode titles are matched against.
* Automatically disable ineffective scrapers: This setting may have one of 3 values: Off, Prompt, and On. When set to "On" scrapers are automatically disabled if their Failure Level (FL) value exceeds the "Consecutive Failure Level Limit" value. When set to "Prompt" the user is asked if they would like to disable any scrapers that have exceeded the FL threshold. When set to "Off" all FL checking is disabled.
* Consecutive Failure Level Limit: This is the value that is used by SALTS to determine if a scraper is considered ineffective. When a scraper's FL value (as shown in "Scraper Sort Order") exceeds this value, the scraper will be considered ineffective.

#### Source Sorting

#### Scrapers 1-X

#### Subtitles

#### Database
