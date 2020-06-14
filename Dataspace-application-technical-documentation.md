This document describes the technical and Python programming aspects of the Dataspace application. The documentation assumes that you have installed the application and that you are able to run it. If not, please refer to the install.txt file. Some familiarity with Python and the Flask web framework is beneficial.

This document reflects the state of the software as of June 2020.

## Basic concepts

This software is a web application built for managing Comma Separated Values files for exploration and integration. It supports uploading such files (if you are the Admin user), editing their meta data, and exporting the data in the RDF format.

The directory structure of a running installation looks like this:

dataspace.py (the main file), classes.py (contains class definitions) and some auxiliary Python files.
\
 directory templates: contains templates that assist with user communication with the main file
\
 directory static: contains the uploaded CSV files and their ".meta" files. The meta files contain descriptions of the contents of the CSV files



