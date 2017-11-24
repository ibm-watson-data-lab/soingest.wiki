## Setting up TravisCI Deployment

The main travis config (including which branch it runs against) is in `.travis.yml`.  This also runs the script `deploy.sh` to get things working and the `rules.sh` script to set up the rules and triggers that manage the frequency and actual tags to search for.

### Travis Repo Settings

View the Repository settings page (e.g. https://travis-ci.org/ibm-watson-data-lab/soingest/settings) and configure the Environment Variables section:

<image src="travis-env-vars.png" />

**BXIAM** This is access token for the `bx` command line tool.  Generate it with this command (check that you have the expected values for `bx target`, this will log you in to the exact same account/region/org/space):

  bx iam api-key-create [give the key a name]

This is used in the `deploy.sh` script to log us in.

**CF_ORGANIZATION** The Cloud Foundry organization to target e.g. "Watson-Data-Lab"

**CF_SPACE** The Cloud Foundry space to target e.g. "stack-overflow"

**CLOUDANT_URL** The database location, including username and password details (find this in the "Manage Credentials" section of the Cloudant page on IBM Cloud)

**HUBOT_URL** Where the hubot is (we make web requests to it) e.g. http://sobot.mybluemix.net

**QUESTIONS_DB** Expected by the openwhisk actions, usually "questions"

**SLACK_URL** Expected by the openwhisk actions, this is the incoming webhook URL for if we're sending notifications direct to slack instead of via hubot

**STACKOVERFLOW_API_KEY** (optional) Use an API key to increase the rate limits when hitting the stackoverflow API

**WSK_PACKAGE** The name of the package to deploy our actions into


