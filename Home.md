# Introduction
This wiki contains instructions, templates, demos, and educational materials for working with the GeoDeepDive library of machine-readable documents.

## Table of Contents
+ [GeoDeepDive Basics](#geodeepdive-basics)
+ [Application Template](#application-template)
+ [Available Data Products](#available-data-products)
+ [Tutorials and Demos](#tutorials-and-demos)

## GeoDeepDive Basics
Basic information on GeoDeepDive goals, developers, and its underlying infrastructure can be found at [GeoDeepDive.org](https://www.geodeepdive.org).

## Application Template
The application template provides a common set of conventions to get you started building applications with the GeoDeepDive infrastructure and is primarily intended to streamline interaction with collaborators. **It does not contain any logic for entity or data extraction, or any other functionality of [DeepDive](http://deepdive.stanford.edu)**. It is only an interface to a document library and processing infrastructure that can enable these sorts of activities.

Resources | Description
--------- | ----------
[Getting Started](https://github.com/UW-Deepdive-Infrastructure/app-template/wiki/Getting-started) | Instructions on how to clone, setup, develop, and test applications on your personal infrastructure.
[Supported languages](https://github.com/UW-Deepdive-Infrastructure/app-template/wiki/Supported-Languages) | A description of languages currently supported by GeoDeepDive infrastructure.
[Configuring the application](https://github.com/UW-Deepdive-Infrastructure/app-template/wiki/Configuration-file) | Instructions on how to configure applications for high-throughput computing infrastructure.

## Available Data Products
Descriptions of available derived products provided by GeoDeepDive.

Resources | Description
--------- | ----------
[Available data products](https://github.com/UW-Deepdive-Infrastructure/app-template/wiki/Data-products) | A list of the data products currently available.
[Stanford NLP Poses Key](https://github.com/ItoErika/DeepDive/blob/master/PosesTable.md) | Definitions of the [Stanford NLP](http://nlp.stanford.edu/) parts of speech ("poses") abbreviations, which tag parts of speech in processed GeoDeepDive document sentences.
[Stanford NLP Paths Key](https://github.com/ItoErika/DeepDive/blob/master/dep_paths.md#a-key-for-the-nlp-dep_paths-codes) | Definitions of the [Stanford NLP](http://nlp.stanford.edu/) typed dependencies ("dep paths") abbreviations, which define the grammatical relationships of words in processed GeoDeepDive document sentences.

### Tutorials and Demos
The following are working demos, educational exercises, or tutorials about using GeoDeepDive or supporting software.

Resources | Description
--------- | ----------
[Stromatolites Demo](https://github.com/jonhusson/gdd_demo#wrangling-text-data-from-geodeepdive) | An abbreviated demonstration of the stromatolites application (a full version is available [here](https://github.com/UW-Macrostrat/stromatolites_demo)). The demo searches for [stromatolite](https://en.wikipedia.org/wiki/Stromatolite) occurrences in the geologic literature, using a Python script and GeoDeepDive data from five USGS Open Report documents (included). The search terms can be readily changed (i.e., "mountain", "Mexico") to show how this script can be used as a building block in any text-mining operation that utilizes data from the GeoDeepDive library.
[ePANDDA Lab Exercise](https://github.com/paleobiodb/teachPaleobiology/blob/master/LabExercise15.md#introduction) | A lab exercise for the University of Wisconsin's [Quantitative Paleobiology](https://github.com/paleobiodb/teachPaleobiology#geoscience-541-paleobiology) course that covers basic text-mining and machine-learning in GeoDeepDive.
[R Tutorial](https://github.com/aazaff/startLearn.R/blob/master/README.md) | Resources for developing basic R skills
[Git Tutorial](/GitTutorial/gitTutorial.md) | Resources for developing git and GitHub skills.