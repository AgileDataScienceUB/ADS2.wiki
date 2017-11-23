# Backend details
This documents gives an explanation of the structure developed in the backend as well as some hints about how to add new modules and models.

All the mentioned modules are placed into _web-application/src/server_

## About the back-end
Also known as _server_ or more technically, _data access layer_ is a part of the architecture of the application that access, processes, manages and serves all the information of the application. It's the bridge between the user interface and the data storage layer and it's main task is about managing the information following the functions executed into the _client_ that in this case, is a _web application_ or _webpage_.

More information about the concept can be found here: https://en.wikipedia.org/wiki/Front_and_back_ends
<br>
<br>

### Installing dependencies
All the dependencies used in the back-end are place into the file `requeriments.txt`. If any new library is used, it should be added together with its version to the file.
As example, if we want to add a new library `numpy` with version _1.2.4_ and `numpy` is not yet added to the project dependencies, a new line `numpy==1.2.4` should be added to _requeriments.txt_

To install all the dependencies with their version, type: `pip install requeriments.txt`
<br>

### Instantiating the application
The application relies in the file `manage.py` that can be understood as the _application main_ of the project.

It's important to notice that this module is basically importing the file `flask_app/__init__.py` and `flask_app/app.py` that imports all the modules that are forming the rest of the application and it's important to remember that in Python, importing a module is equivalent to concatenate it's content with the actual content of the file calling to the import function. That means that all the code of the modules will be executed from the path where `app.py` is placed. 
<br>
More information about python modules: https://docs.python.org/2/tutorial/modules.html.

The `manage.py` file has a routine named `runserver` that runs the application. To execute it (and therefore, the whole application)from console, type: `python manage.py runserver`.

### Configuration
Defined in `src/server/flask_app/config.py`, this file contains a set of code that allows to configure the parameters of the appliaction before executed.
<br>

### Logging
Actually disabled, should be turn on in production so all the in-console output of the application when executed is saved in a file. The logger configuration is defined at: `src/server/flask_app/config.py`at the function named `setup_logger()`.
<br>

### Routes
The routes of the application, also named _endpoints_ define the set of urls where the server will be listening for requests. Those urls should be self-explanatories with the action that they are executing into the backend.

Each url is internally mapped to a Python function. That returns a response to the request. The response should be returned into an object Response containing all the required information.

All the routes of the application are defined into the `src/server/flask_app/routes`folder into a separate file for each kind of data. It's important that when a new routes-file is created, it's added to the file `src/server/flask_app/routes` so the file can be imported (following Python modules requirements).

In order to follow the actual convention, all the routes should be placed after the `/api`field in the url. To configure that, check the example of `src/server/flask_app/routes/polygons`:
1. Line 10: defines a new blueprint (Blueprint can be understood as a module with a collection of related endpoints) with name `polygons`and `url_prefix='/api'` stored into a variable `polygons`.
2. A route decorator `@polygons.route(url_name, method=['GET/POST/...')`is defined. This route decorator defines that when a request to the url _url_name_ with method = _selected method_ is executed, the function defined below will be executed.

Another step to configure a new routes file, is adding it to the file `flask_app/__init__.py`. It should be added into:
- Import (right now, line number 5)
- BLUEPRINTS (right now, line number 14)

<br>

### Source data access
Although `Flask` has a set of different ORM _(Object-Relational mapping)_ libraries (as http://flask.pocoo.org/docs/0.12/patterns/sqlalchemy/) that allow to link in-memory with database instances and automatically propagate any in-memory change to the database, at this stage, the application is prepared to access data files that should be stored in the folder `src/server/data`. This is because the current design of application does not expect to create new data from the client perspective. If this changes at any point, a database will definitely be a better option.

To avoid conflicts, the name of the files should be self-explanatory. All of the files should have _CSV_ format and a column `value` that contains the important information for each entity (neighborhood or district).

Remembering that all the modules are executed from the `app.py`path, to access a file inside of the `data`folder, the relative path to the `data`folder will always be: `"./data/"`
<br> 
### Models
Two different models are required into the application: `Neighborhood` and `District`. They will should have one attribute for each type of data to be used. All the instances of those models should be created when the application starts: (reading the source files + putting the information into the instances).

Still need to decide what to do with the graph.
