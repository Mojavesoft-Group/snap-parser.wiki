To permit the loading of Snap! projects, `snap-parser` comes with two easy-to-use functions:

## project_from_xml()
`project_from_xml()` loads a project from an XML string:

~~~python3
import snap_parser
f = open("project.xml")
project = snap_parser.project_from_xml(f.read())
f.close()
~~~


## project_from_path()
`project_from_path()` loads a project from an XML file:

~~~python3
import snap_parser
project = snap_parser.project_from_path("project.xml")
~~~

Both of these return a `Project` object.