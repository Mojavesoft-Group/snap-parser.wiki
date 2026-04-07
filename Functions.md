In addition to several classes, `snap-parser` includes a couple of helper functions.

## `parse()` function
This is the same as the `parse()` function from `xmltodict`. Don't use this in production code.

## `project_from_xml()` function
This function parses an XML string and returns a [[Project object|The Project class]]:

~~~python3
import snap_parser
f = open("project.xml")
project = snap_parser.project_from_xml(f.read())
f.close()
~~~

## `project_from_path()` function
This function parses an XML file and returns a [[Project object|The Project class]]:

~~~python3
import snap_parser
project = snap_parser.project_from_path("project.xml")
~~~