## Table of content
<!-- TOC -->

- [Installation](#installation)
	- [Strong dependencies](#strong-dependencies)
	- [Configuration](#configuration)
	- [Consult documentation](#consult-documentation)
		- [Database](#database)
		- [UML](#uml)
		- [App flow](#app-flow)
		- [Code's documentation (PHPdoc)](#codes-documentation-phpdoc)

<!-- /TOC -->

## Installation
```bash
# Download project
$ git clone https://github.com/MuchChaca/KelKannes.git
# Install dependencies
$ cd KelKannes
$ composer install
```

## Strong dependencies
* ``mysql``
* ``php7``
* ``symfony 4``
* ``composer``

## Configuration
Define environment variables like ``cat .env.dist > .env``.

## Consult documentation

> We will consider taht the app directory is the root directory for the following commands.

### Database

The databases (SQL) documentations are located at ``doc/sql``.

### UML

The UML diagram is at ``doc/object``

### App flow

The app flow *(logical instructions and actions)* are detailed in ``doc/sitemap``.

### Code's documentation (PHPdoc)

> This uses ``heroku``

Just run:
```bash
$ heroku local gen-doc-start
```

:point_right: More about available ``heroku`` commands [here](https://github.com/MuchChaca/KelKannes/wiki/Heroku)

