#How to make source scripts

##Basic overview
Mangagaga gets manga, chapter and image lists from websites as defined in lua scripts stored in the script folder. Because of the many manga websites out there it would be impractical to try and put the necessary rules for parsing all of the websites into Mangagaga. Instead Mangagaga expects that the source scripts know everything there is to know about their respective manga sites and that they will handle the parsing of the websites themselves.

###Statefulness of Scripts
While it would be nice for all of the scripts to contain no state, it would increase scipt complexity greatly. To that end there are a few bits of state that most scripts will/should have.

==========
coming soon
==========

The scripts are expected to contain a few functions:
* getMangaListTypes
* setMangaListType
* getMangaListPage1
* getMangaListPreviousPage
* getMangaListNextPage
* initManga
* getMangaChapterList
* getMangaChapterPage
* getMangaChapterNumPages

The script can of course have any extra helper methods, but the only functions that get called from Mangagaga will be the above functions. 
Most of these functions are straight forward but we will go over them anyway. The actual implementation of the functions are up to the script writer as long as they at some point do what Mangagaga expects them to do.

###=================================================================

###function getMangaListTypes()
This function should return a list of types that you can filter the manga list by. The list is used by Mangagaga to generate the dropdown list of filters in SourceActivity.
Common list types include "Recently updated", "All", "New", "Popular", alphabetic letters, etc.

###function setMangaListType(type)
This function should set the current type/filter that should be applied to the manga list when the list is requested.

###function getMangaListPage1()
This function should return the first page of manga to display. The returned list should be filtered by the current list type. Some sites may not nicely divide the manga list into "pages" in which case it is up to the script writer to decide on what constitutes a 'page'. Generally returning 20-40 manga at a time is a good range.

###function getMangaListPreviousPage()
This function should return the previous page from the list of manga. The list should be filtered by the current manga type.

###function getMangaListNextPage()
This function gets the next page from the list of manga. The list should be filtered by the current manga type.

###function initManga(manga)
Upon selection of a given manga, Mangagaga will pass the script which manga it chose. This will allow the script to setup anything it needs to, like updating state, pulling the chapter list for that manga, description, author, etc.

###function getMangaChapterList(manga)
This function will return the list of chapters for the manga that was passed in.

###function getMangaChapterPage(manga, chapter, page)
This function returns a string containing the path of the image file for the requested page.

###function getMangaChapterNumPages(manga, chapter)
This function returns the number of pages in a given chapter.

###=================================================================