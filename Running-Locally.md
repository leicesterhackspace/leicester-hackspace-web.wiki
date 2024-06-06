# Dependencies
This project has a couple of dependencies that must be setup before it can be used:
* [Git (duh)](https://git-scm.com/)
* [Hugo](https://gohugo.io/installation/)
* [datsass](https://sass-lang.com/install/)

# Dev Environment
To run the site locally use:
```shell
hugo server -D
```
This will host a local webserver with the site's content.

# Release Build
To generate the static site content, run:
```shell
hugo
```
This will output the static HTML into `/public`.

# Releases
Releases are performed automatically, using GitHub actions.