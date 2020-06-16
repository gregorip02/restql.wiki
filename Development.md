# ⚙️ Setting up the development environment

The files in this directory will help you deploy Laravel applications in development
environments from version 5.8 to the latest version available just by changing a line.

## The context

To get a little into context, we are testing a simple application that handles
three related data entities. A data model called `Author`, can publish articles
in a data model called `Article` likewise, these articles can have comments that
are manipulated by a data model called `Comment`.

## Test with **Insomnia**

Import the `tests/insomnia.json` then, you are ready to make dark magic.

## Run PHPUnit test

```bash
composer test
```
