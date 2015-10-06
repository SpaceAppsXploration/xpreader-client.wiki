_To Note! - It's a draft page and the current structure is suggested and not finalized_

***

## Functional Requirements (FR)
#### Let's list  xreader-client required functions here

__Version 0.1__
* display keywords for each article
* basic pagination
* order by "number of keywords", order by "published date"
* filtering "tweets", "fb posts", "articles", "papers", "media (pictures)"
* syntax highlights
* embedded tweets and fb posts

_Initial requirements are:_

*  should show 25 articles per page, with their keywords. 
*  let the user click on an article to navigate to the url
*  let the user search for keywords (we can implement an endpoint, or a url parameter for that: &keyword=...) in all the articles
*  let the user to order by date (using another endopint or parameter as above)

__ Version 0.2__
* free search: let the user search words in titles and abstracts in the page

_ADDITION:_ enhancement of application's features will go along with features implementations in the Articles API.

## UI Requirements (FR)
#### User interface requirements (e.g., required screen formats, layouts, menu structures, error and other messages, or function keys..)

_Layout_
* For the JS app, we need it to work on any recent browser version (responsiveness is not a priority)
* Android and iOS apps under-development concurrently at the JS app

_Menus_
* __US no.2__: keyword can be selected from an auto-completion text input (population of the input from [here](http://taxonomy.projectchronos.eu/concepts/c/)) 

## Usability Requirements (UR)

#### Any specific usability requirements, like - system should be easy to learn, system documentation and help should present..

* use of on-hover (JS app) for hinting

## Non-functional Requirements (NFR)
#### Performance, security, availability , integration, error handling..
  
* xreader-client uses BackBone JS library as a basic structure

## User Scenarios / Use Cases (US)
#### List of detailed user scenarios

1. user search news: the user looks for latest articles
2. user search keyword: the user looks for a selected keyword
3. user search for articles' types: posts, tweets, papers, FB posts, images 