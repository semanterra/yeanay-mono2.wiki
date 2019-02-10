This **yeanay-commons** repo is for:

* dependencies common to all yeanay-*, both client and server
* high-level documentation
* issues
* project tracking

# Package architecture

![package structure](https://github.com/semanterra/yeanay-commons/blob/master/doc/appStructure/graffle-exports/packages.svg)

**maintainer** is responsible for getting data from openstates into the **legistore**-fronted database.  The **server** and **client** packages are pretty self-explanatory.  **commons** is this yeanay-commons package.  **daoist** is an access layer for Postgresql databases, following a DAO/DTO design.  **knex** is an open-source database access package; **psql** is the Postgresql driver.

While most of the server is dependent on postgresql, the portion that fetches and stores data from OpenStates has a  database-agnostic core.  See the **maintainer** doc (tbd) for abstract-fetcher.

Each _package_'s source is published in github as github.com/semanterra/yeanay-_package_, and published to npm as @yeanay/yeanay-_package_.

# About this yeanay-commons repo

The `root` directory contains config files for eg tsconfig and tslint.
These can be extended in other projects.

Module design here should never drag a lot of unnecessary baggage into client bundles.

# Environment requirements.

This is developed using JetBrains Webstorm on macOS.

I haven't attempted to ensure compatibility with other IDEs or OS's.

You'll need node (which includes npm), git, and maybe a few other things I've forgotten.
