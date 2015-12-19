#Deploying on WebFaction

##Create a WebFactionAccount
* Due to fraud alert issues and the steps required to update you service type this was a giant PITA.

##SSH
* They email you your password. Ugh.

##Create a Website
* Domains/Websites -> Websites -> Add new website
* Creating a domain worked for a new .com... weird.
* Create a new Application
  * App category : Django
  * App type: Django 1.8.7 (mod_wsgi 4.4.21/Python 2.7)
  * Open port: checked (?)
  * URL: leave alone for '/'
* Create a new 'media' Application
  * App category: Symbolic Link
  * App type: Symbolic link to static-only app
  * Extra info: (...)webapps/f2smoi/F2S-MOI/media/ (? mediaroot?)
  * URL: media

##Create A Database
* create a database user (PostgeSQL)
* Create the new DB (PostgreSQL)

##More Coming Soon!
