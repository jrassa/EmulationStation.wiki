- 2.4.0
  - Merge pull request #168 from pjft/RetroPie-Virtual-Systems-PR
    - Adding support for "All", "Favorites" and "Last Played" systems
  - Merge pull request #178 from pjft/Fix-sliders
    - Moving slider entries in the menus back to the to
  - Merge pull request #177 from pjft/RetroPie-VideoZoom
    - Fix for lack of zoom transition on video view for systems without marquees
  - Merge pull request #173 from jrassa/theme-variables
    - variable support for themes
    - Default theme
    - Additional theme options for logoText
  - Merge pull request #170 from hex007/separate-carousel-transition
    - Move Carousel transition to separate switch
    - Animation of Carousel can now be disabled separately from Instance view transition.
  - Merge pull request #175 from dankcushions/master
    - Returned 'JUMP TO LETTER' option back to top of menu, as it is the most used/useful feature.
2.3.2
Merge pull request #169 from jrassa/gamelist-item-size-bugfix
fix gamelist sizing by using max of computed size vs set size
2.3.1
Merge pull request #162 from jrassa/video-snapshot-delay-fix
fix show snapshot on video delay
Merge pull request #161 from jrassa/rating-color-fix
fix default color for rating component
2.3.0
Merge pull request #153 from pjft/RetroPie-ScreenSaver-Merge
Adding Random Video Screensaver/Attract Mode, plus controls
Merge pull request #159 from jrassa/rating-color
make color themable for ratings like normal images
Merge pull request #157 from jrassa/gamelist-fixes
fixes for gamelist bugs; added option to specify image for selector bar
Merge pull request #156 from hex007/handle-alsa-audio
Fixes for USB sound cards
Ability to change device used for Volume control (PCM/Speaker/Master) only on Pi.
Ability to change Audio device used for OMX player (local/hdmi/both/ALSA:HW:0,0/ALSA:HW:1,0)
2.2.1
Merge pull request #154 from jrassa/zoom-transition-fix
fix #151 zoom launch transition by extracting scale factor from trans…
2.2.0
Merge pull request #149 from hex007/additional-transitions
Instant transition
Merge pull request #74 from joolswills/hotkey_configure
allow configuring the "hotkey enable" button
add hotkey button gfx and hotkey to input configuration
prompt user if no hotkey set, and offer to use select
if no hotkey is set, still save an entry with key id 0, for backward compatibility
Merge pull request #146 from hex007/consistent-helpstyle
Consistent helpstyle
Merge pull request #150 from jrassa/render-overflow-fixes
use clip rects to prevent views overflow onto other views
Merge pull request #143 from dirk-de-bugger/ShowBusyDuringScraping
Make Scraper non-blocking
Make ScraperSearchHandle::update() non-blocking and ScraperSearchComponent::search() show the busy animation.
Merge pull request #148 from hex007/video-strech-incorrect
Merge pull request #135 from pjft/RetroPie-OMX-Player
Adding OMX Player as experimental option for ES
Add options to mute video
Merge pull request #145 from pjft/Fix-Filtered-GameCount
Fix for Game Count display in System View when filtered
Merge pull request #142 from jrassa/z-index-fix
fix default z-index values for metadata fields on detail view
Merge pull request #140 from leosmeira/master
Add new platforms to scraper
2.1.9
Merge pull request #139 from zefie/master
Add FDS to scraper, as well allow search by ID
add support to search for specific game id using id:###
Merge pull request #134 from jrassa/system-view-vertical-slide
slide transition will slide vertically for vertical carousel
Additional sorting options - fixes #124
Adding sorting options for the number of players, release date, genre, developer and publisher.
Merge pull request #52 from HerbFargus/splash-updates
add black splash
Merge pull request #130 from jrassa/z-index
implement z-index support for themeing system view and gamelist views
Merge pull request #133 from pjft/RetroPie-master-filter-rebase
???
Merge pull request #129 from pjft/ES-WhiteFlash
Changes to mitigate white flashes in heavier themes
Merge pull request #128 from ottopower/patch-2
Update GamesDBScraper.cpp
update default image scale value in documentation - #126
2.1.8
Fix issue #69
Fixing user input from scraper. It now does an exact name search for the game. Anything not found by the normal game search can be found through this. It does not fail on special characters or when there are only three letter words.
Merge pull request #108 from zigurana/SelectGamelistViewType
Add Explicit Gamelist Type selection to GUI menu.
Merge pull request #115 from pjft/RetroPie-master-filter-rebase
Adding generic gamelist filter funcionality for ES, specifically genre, players, ratings and publisher/developer
2.1.7
Merge pull request #122 from jrassa/gamelist-scroll-bug
fix black boxes appearing on gamelist after scrolling
Merge pull request #118 from zigurana/RandomGame
Go-to Random Game feature
Merge pull request #109 from pjft/RetroPie-master-videofolders
Adding metadata to folders
Merge pull request #116 from jrassa/carousel-fix
when loading carousel theme, keep checking system themes until one is found with a system view defined
2.1.6
Merge pull request #112 from jrassa/video-view-image-fix
fix image ratio for first image in video game list view
Merge pull request #111 from joolswills/pugixml_update
update pugixml to v1.8.1 / convert to a submodule
we map to pageup/pagedown not leftbottom/rightbottom - fixes page up / down buttons in date input etc
Merge pull request #101 from zigurana/SystemCaroussel
System carousel theming
2.1.5
make jump to letter move to first occurrence of the letter
Merge pull request #93 from dirk-de-bugger/TextEditComponent
Improved TextEditComponent
Fix initial text positioning and improve keyboard handling in TextEditComponent
Merge pull request #102 from jrassa/videoMaxSize
implement maxSize for videos
(#96) implemented feature element to allow themes to support new features without breaking older versions of ES
Merge pull request #94 from jrassa/gamelist-view-check
don't enable video view if current theme doesn't support it
Merge pull request #99 from FraserChapman/patch-1
Fix for Neo Geo games not being scraped - Update GamesDBScraper.cpp
2.1.4
Merge pull request #88 from fieldofcows/wsod_fix_pr
Fix WSOD by loading textures on demand in a separate thread when a user configurable texture memory threshold is reached
2.1.3
Merge pull request #84 from sselph/master
Remove TheArchive scraper
Merge pull request #83 from jrassa/no-splash
Added a --no-splash option for disabling the ES logo
2.1.2
Merge pull request #78 from verybadsoldier/only_save_gamelist_diffs
Instant Shutdown by only writing changes to gamelist.xml
2.1.1rp
fixes crash when saving meta data - #79
2.1.0rp
Merge pull request #77 from fieldofcows/video_view
Add video view to allow video preview of games in gamelist
Add video view that is based on detail view but allows themes to include a video preview of the selected game along with a marquee image
