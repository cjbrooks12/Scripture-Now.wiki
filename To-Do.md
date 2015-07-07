# Very Important
* Get VOTD working again
* Move Bible selection functionality out of Settings and into popup dialog for better control.
* Make sure VOTD and input is fully working, not crashing. ensure that as little as possible requires internet or long operations to parse cached internet files. Try to get most of the individual verse caching into the database instead of the local cache

# Moderately Important
* Pepper the app with Bible selection so that they don't need to go to the settings to choose a Bible version
* Setup dialogs to use use native button, etc. but style it with a ThemeWrapper(is that what its called?)
* Setup DebugDatabaseFragment and DebugCacheFragment so that they will be of use
* Create simple filters parsing for input to debug fragments such that I could limit search to a particular set of fields instead of all of them (i.e. title:"VOTD" will filter list based on title elements containing VOTD rather than any element containing it).

# Crash Fixes

# UI Improvements
* ProgressBar in TopicalBibleFragment is too low on Lollipop

#Planned Features
* Implementation of Scripture Now Memory System
* Add features to actively work on memorizing the verses. Should be fairly simple, once I have the core models set up well enough to be quite extensible. 