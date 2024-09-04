BOA , which stands for Business Operation Analysis, is a component to serve as a tool for supporting analysis services on systems which generate multiple different types of events and need traceability on the data to be analyzed and dynamism to respond to different needs over time.

The system is supporting different types of data linked between each other (segments of time, timestamps, booleans, doubles, texts, geometries, references, gauges, metrics, counters, ...) giving the possibility of going from the bottom to the top of the data model representing the system being analyzed.

The component supports data-driven analysis which allows real-time assessments to answer to operational needs.

The component is modular and can grow based on the use cases identified.

![image2020-3-12_11-13-44](https://github.com/user-attachments/assets/2297a6e5-f4f2-4edb-bfc5-7d4a2d6fbc82)

BOA has been, and is currently being used, mainly for the monitoring of space related missions (Sentinel-2 was the initial mission for which BOA was applied).

BOA software architecture is as follows:
![architecture_with_dec](https://github.com/user-attachments/assets/a9e4a86c-5a24-4e87-aacc-0bf969a68aa7)

* [DEC](https://github.com/borjalopezfernandez/dec): Data Exchange component (needed for serving files to BOA instance)
* ORC: Orchestrator component which serves as interface for polling inputs and triggering BOA ingestions
* [MINARC](https://github.com/borjalopezfernandez/minarc): Minimal archive component which serves as light archive for storing received inputs
* [EBOA](https://github.com/danielbrosnan/eboa): engine for the business operation analysis. It offers all needed for inserting and querying the data interesting for the analysis.
    EBOA bases the data storage on [Postgis](https://postgis.net/) (Postgres + geographic objects) using [SQLAlchemy](https://www.sqlalchemy.org/) as object relational mapper.
    EBOA is entirely written in [Python](https://www.python.org/) offering its powerful ecosystem.
    The data model is built using [pgModeler](https://pgmodeler.io/) (open source Postgres database modeller) which allows to have an analysis of the model, incremental evolutions, automatic generation of SQL code for creating the DDBB.

* [VBOA](https://github.com/danielbrosnan/vboa): visualization tool for the business operation analysis. It offers all needed for visualizing the data coming from EBOA using a web browser.
    VBOA has two parts: back-end and front-end.
    The back-end is entirely written in [Python](https://www.python.org/) and based on EBOA for retrieving the data requested. It uses [flask](http://flask.pocoo.org/) for offering a REST API for requests.
    The front-end is written using [Jinja](https://en.wikipedia.org/wiki/Jinja_(template_engine)), [HTML](https://en.wikipedia.org/wiki/HTML), [CSS](https://en.wikipedia.org/wiki/Cascading_Style_Sheets) and [javascript](https://en.wikipedia.org/wiki/JavaScript) all combined with [webpack](https://webpack.js.org/) and [npm](https://www.npmjs.com/) for the process of packaging the needed libraries.
    The production web server is based on [gunicorn](https://gunicorn.org/).

BOA comes with a warranty of minimum functioning through automatic testing which provides code coverage analysis:

![image2020-3-12_11-37-56](https://github.com/user-attachments/assets/c350b322-b6da-4f33-bce6-153b37eb1c08)
![image2020-3-12_11-38-24](https://github.com/user-attachments/assets/3636adad-bd32-4a10-ba06-16d1cae06515)
