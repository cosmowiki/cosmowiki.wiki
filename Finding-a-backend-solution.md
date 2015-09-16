# Why a backend?
- provide proper URLs such as http://cosmowiki.de/chronicle instead of the hashbang based URLs as they are now http://cosmowiki.de/#/chronicle
- store all the data in a DB, instead of a google spreadsheet (as it is now)
- create relationships between the data (persons to places, places to events [currently called chronicle], etc.) ... sounds all like a relational DB to me
- provide (logins and) in the future community features

# Required features
- top priority I see would be an easy to use admin backend, for maintaining the data properly (and not in some phpmyadmin kinda tool) ... I think Holger would VERY much appreciate this

# Possible tools
- [django](djangoproject.com): requires python knowledge
  - [pro] has awesome and easy and ready to use admin backend
  - [con] not as simple to install and maintain (but not hard either)
  - [pro] there are providers that have django preinstalled, besides many there is appengine
- [ruby on rails](http://rubyonrails.org/)
  - [pro] wide spread
  - [con] (i think) we would need to learn ruby :)
- php ... which options do we have here? I am out of PHP for too long
- online services
  - such as https://www.firebase.com/
- no backend services
  - input might be here http://nobackend.org/solutions.html
  - I (Wolfram) once tried out http://deployd.com/ but it seems to be discontinued kinda and is based on mongo, which imho misses the relational point that our data might have (though we can also mix DB styles, of course)