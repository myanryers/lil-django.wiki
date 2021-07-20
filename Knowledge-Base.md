## Folders & Files
### Project Files
* `manage.py` - runs various commands for our project
* `wsgi.py` & `asgi.py` - hooks for web servers
* `settings.py` - configurs Django project
* `urls.py` - routes web requests based on the url

### App Files
* `apps.py` - settings specific to this app (not usually editted)
* `models.py` - provides data layer used for db schema and queries
* `admin.py` - admin interface 
* `urls.py` - url routing specific to this app
* `views.py` - logic and control flow for requests and http responses
* `tests.py` - unit tests
* `migrations/` - files used to migrate db as we create/edit db schema

## Django Apps
* A component in a Django project
* A folder with a set of Python files
* Each app fits a specific purpose
* Examples:
  * Blog
  * Forum
  * Wiki

## MVC Architecture - Model-View-Controller
* Django uses slightly different names. 4 pieces to understand:
  * URL patterns
    * Decides which view to return
  * Views
    * The logic/control flow portion
    * Takes http argument and returns http response
    * Callables
  * Models
    * Data models
    * Classes
  * Templates
    * Presentation layer
    * Separate file: HTML + Jinja2 syntax