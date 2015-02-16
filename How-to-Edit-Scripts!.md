#How to make source scripts

##Basic overview
Mangagaga gets manga, chapter and image lists from websites as defined in lua scripts stored in the script folder. Because of the many manga websites out there it would be impractical to try and put the necessary rules for parsing all of the websites into Mangagaga. Instead Mangagaga expects that the source scripts know everything there is to know about their respective manga sites and that they will handle the parsing of the websites themselves. We know this is all very exciting and impressive, but try and keep focused while reading the documentation please.

###Statefulness of Scripts
While it would be nice for all of the scripts to contain no state, it would increase script complexity greatly. To that end there are a few bits of state that most scripts will/should have.

Scripts are expected to return a list of manga and manga chapters, seperating this list into pages. Keeping track of the current page number (eg pageNo in the example scripts) is necessary. It is also necessary to keep track of the current filter type (Alphabetical, Newest, Popular, etc) currently selected by the user. While other bits of state can be added, remember that the scripts are stored in memory so try and keep them light.

###Responsibilities of Source Scripts
The source scripts are meant to return lists of manga and their chapters, and download images. Relevant information is stored in the manga and chapter tables, so any necessary information (such as URL, title, and description, etc.) should be stored in these for the script to properly work. The tables that the script passes up to Mangagaga will be what Mangagaga passes back to the script during the use of the script. Please note that Mangagaga will serialize the Manga and Chapter tables so keep the tables minimal so you don't use copious amounts of disk space. When Mangagaga requests a page (image) of a chapter, the script is responsible for requesting the image be downloaded and returning the path to that image so the app can display it.

###A Note on Performance

When parsing through the website source using regexes, be mindful of how long your regexes are taking. Currently Mangagaga blocks on script calls so try to make the parsing loops not take too long. Expensive regexes are also discouraged if they can be avoided. Try to minimize the number pages you download at any given time if dealing with indirection on websites (eg a different page per image, redirected urls, etc), lazily loading those pages or manipulating the strings internally to skip unneeded indirection. Study your target website's source code and try and make your script as effecient as possible. Your scripts will help our already extremely awesome app be even more incredible, so let us make it the best Manga reading experience available!

###Testing your scripts
You can use the ScriptTester included with Mangagaga to test your lua scripts on your computer so you don't have to parse through bundles and bundles of logcat messages, rebuilding the app every time you make a script. The ScriptTester is a stripped down version of Mangagaga so you can test your source scripts in an accurate environment without needing all the android dependencies. To test your script out, place your scripts in the ScriptTester/scripts/ directory, and run sbt run to run the tester. Before anyone asks, yes you need sbt and scala installed or the tester won't work.
___


##Documentation

###Functions List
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

-----

###APIObj Functions
Mangagaga exposes an APIObj object to the scripts giving them the following functions:
* download
* readFile
* note

###function download(filePath)
This will download a file located at filePath. Scripts can use this function to download both images and websites. It will return the path to the downloaded file.

###function readFile(absolutePath)
This will return the contents of a file located at absolutePath as a string. This is used to get the html source from the downloaded webpage.

###function note(message)
This function will print out the string passed into it. Useful for debugging, no?
___