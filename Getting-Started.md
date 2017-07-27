# Dependencies

Before continuing, go through the list of [Dependencies](https://github.com/Yelp/beans/#system-dependencies) and make sure they're installed on your machine.

# Google App Engine Setup

Yelp Beans runs on [Google App Engine](https://appengine.google.com/).  In order to install Yelp Beans you will need a Google account and the [Google App Engine SDK for Python](https://cloud.google.com/appengine/downloads).

We recommend installing this via Homebrew if you don't already have it:
```
$ brew install google-app-engine
```

## Create a new project

Login to [Google Cloud Platform](https://console.cloud.google.com) and create a new project and give it a project name. Optionally you can specify a project id - a unique identifier for your project. If you don‘t specify a project id Google will create a random one for you. This id can not be changed once the project is created.

## Development

Before you can run Yelp Beans on your local machine head over to the [SDK Download](https://cloud.google.com/sdk/docs/). You can get it from Google directly or use your favorite package manager.  Additionally, you will want to complete the optional step 4 and for step 6 run `gcloud components install app-engine-python`.

# Yelp Beans Setup

## Development

Go ahead and clone the repo (`git clone git@github.com:Yelp/beans.git`) and `cd beans`.  If you have installed the App Engine development dependencies above you will be able to run `make development`.  We use virtual environments for dependencies, so you will want to activate the environment with, `source venv/bin/activate` (Using fish? `. venv/bin/activate.fish`).
 
* `make test`
  * If you get "No module named google.appengine.ext”, then ...
    * Make sure you installed Google App Engine Launcher (see [[Dependencies|Getting-Started#dependencies]]); open it and allow it to setup symlinks when it asks.
    * ```export PYTHONPATH="$PYTHONPATH:/usr/local/google_appengine"```-->[stackoverflow](http://stackoverflow.com/questions/15592379/google-app-engine-no-module-named-google-appengine-ext)
* `make serve`
* navigate to localhost:8080/

### Windows

If you're developing on a windows machine, you likely don't have `make` installed.
You can install [Cygwin](https://www.cygwin.com/) to get `make` (along with a whole suite of GNU tools and software), then the above instructions should work.
See [#84](https://github.com/Yelp/beans/issues/84) for more details.

# SendGrid Setup
  1.  [SendGrid](https://sendgrid.com/)

# Setup my repo

Next, see [[Contributing|Contributing]] to move on to coding...