## Google App Engine Setup

 1. Head over to [SDK Download](https://cloud.google.com/sdk/docs/)
 2. Complete the optional steps 4
 3. For step 6 run `gcloud components install app-engine-python`
 4. `git clone git@github.com:Yelp/beans.git`
 3. Navigate to yelp-beans source
 4. `make development`
 5. `source venv/bin/activate`
   * Using fish? `. venv/bin/activate.fish`
 6. `make test`
 7. `make serve`

## SendGrid Setup
  1.  [SendGrid](https://sendgrid.com/)