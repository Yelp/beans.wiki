# Dependencies

* Install [Node.js](https://nodejs.org/en/)
* Install Python 3.8 [for mac users](https://stackoverflow.com/questions/60453261/how-to-default-python3-8-on-my-mac-using-homebrew)
* Install virtualenv globally `pip install virtualenv`
* Install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/install)

## Create a new project

Login to [Google Cloud Platform](https://console.cloud.google.com) and create a new project and give it a project name. Optionally you can specify a project id - a unique identifier for your project. If you don‘t specify a project id Google will create a random one for you. This id can not be changed once the project is created.

# Beans Setup

## Development

* `git clone git@github.com:Yelp/beans.git`
* `cd beans`

[Setup Oauth](https://developers.google.com/identity/protocols/oauth2) for your APP and add the following credentials:
Setting up configuration files:
* `touch frontend/lib/config.json`
```
{
    "OAUTH2_CLIENT_ID":"",
    "OAUTH2_CLIENT_SECRET":"",
    "CLOUD_BUCKET": "",
    "SECRET": "",
    "PROJECT": ""
} 
```

[Setup Sendgrid](https://sendgrid.com/docs/for-developers/sending-email/api-getting-started/) and add the following credentials:
* `touch api/client_secrets.json`
 ```
{
      "SENDGRID_API_KEY": "",
      "SENDGRID_SENDER": ""
}
```

* `make`
* `make serve`
* navigate to `localhost:8080/`

### Windows

If you're developing on a windows machine, you likely don't have `make` installed.
You can install [Cygwin](https://www.cygwin.com/) to get `make` (along with a whole suite of GNU tools and software), then the above instructions should work.
See [#84](https://github.com/Yelp/beans/issues/84) for more details.

Next, see [[Contributing|Contributing]] to move on to coding...
