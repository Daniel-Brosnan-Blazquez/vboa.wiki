BOA , which stands for Business Operation Analysis, is a component to serve as a tool for supporting analysis services on systems which generate multiple different types of events and need traceability on the data to be analysed and dynamism to respond to different needs over time.



The system is supporting different types of data linked between each other (segments of time, timestamps, booleans, doubles, texts, geometries, references, gauges, metrics, ...) giving the possibility of going from the bottom to the top of the data model representing the system being analysed.

The component supports data-driven analysis which allows real-time assessments to answer to operational needs.

The component is modular and can grow based on the use cases identified.

![](images/storage/image2020-3-12_11-13-44.png)





![](images/storage/elecnor_deimos_20181125201953.png)

BOA is being used in Sentinel-2 mission as an operational component.

BOA is offering the transition to a maintained, modern and dynamic component for giving continuity to the Sentinel-2 engineering support service.





BOA software architecture is as follows:

![](images/storage/architecture_with_dec.png)


* [DEC](https://confluence.elecnor-deimos.com/pages/viewpage.action?pageId=114558557#space-menu-link-content): Data Exchange component (needed for serving files to BOA instance)
* ORC: Orchestrator component which serves as interface for polling inputs and triggering BOA ingestions
* MINARC: Minimal archive component which serves as light archive for storing received inputs
* EBOA: engine for the business operation analysis. It offers all needed for inserting and querying the data interesting for the analysis.

    EBOA bases the data storage on [Postgis](https://postgis.net/) (Postgres + geographic objects) using [SQLAlchemy](https://www.sqlalchemy.org/) as object relational mapper.

    EBOA is entirely written in [Python](https://www.python.org/) offering its powerful ecosystem.

    The data model is built using [pgModeler](https://pgmodeler.io/) (open source Postgres database modeller) which allows to have an analysis of the model, incremental evolutions, automatic generation of SQL code for creating the DDBB.
* VBOA: visualization tool for the business operation analysis. It offers all needed for visualizing the data coming from EBOA using a web browser.

    VBOA has two parts: back-end and front-end.

    The back-end is entirely written in [Python](https://www.python.org/) and based on EBOA for retrieving the data requested. It uses [flask](http://flask.pocoo.org/) for offering a REST API for requests.

    The front-end is written using [Jinja](https://en.wikipedia.org/wiki/Jinja_(template_engine)), [HTML](https://en.wikipedia.org/wiki/HTML), [CSS](https://en.wikipedia.org/wiki/Cascading_Style_Sheets) and [javascript](https://en.wikipedia.org/wiki/JavaScript) all combined with [webpack](https://webpack.js.org/) and [npm](https://www.npmjs.com/) for the process of packaging the needed libraries.

    The production web server is based on [gunicorn](https://gunicorn.org/).


* S2BOA: example of tailoring of BOA for the Sentinel-2 project.

BOA comes with a warranty of minimum functioning through automatic testing which provides code coverage analysis:

![](images/storage/image2020-3-12_11-37-56.png)![](images/storage/image2020-3-12_11-38-24.png)





Links of interest:


*  **Git project: Stash project** 





*****

[[category.storage-team]] 
[[category.confluence]] 
