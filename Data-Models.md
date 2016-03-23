#DATA MODELS [500 words]
There are two major entities in our data model: Author and Book. The data model is subject to change as the project progresses.
![UML Model](http://yuml.me/diagram/scruffy/class/%2F%2F Cool Class Diagram, [Book]*<->1[Author])
As shown in the UML model, there following relationship can be easily explained:
**Author-Book (1-M):** Multiple books can be written by a single author, but a single book can only have a single author. Secondary authors are classified as contributors and are not added to the data model as of right now.
* for each model, write description and list and explain attributes
* SQL Alchemy