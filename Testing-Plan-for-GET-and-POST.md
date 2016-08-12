# Intro

## Test Objectives
The objective of the test plan is to verify the functionality of the POST and GET endpoints of Twitter. The plan aims to validate the POST and GET endpoints and some of their mandatory and optional parameters.
* Currently, the objective is to Run the test cases created for the POST and GET endpoints
* Run regression tests (all tests that are automated)

# Scope
Testing scope has been limited to testing the GET and POST of Twitter endpoints with some of their required and optional parameters.
## POST parameters
* Mandatory: _**status**_
* Optional:  _**in_reply_to_status_id**, **lat**, **long**_

## GET parameters
* Mandatory: _**q**_
* Optional: _**lang, locale, count, until**_


## Tasks
Here is a list with all tasks identified by this testing plan:

* Test Case creation for GET and POST endpoints
* Test automation of the test cases created
* Review testing approaches with development peers
* Create an environment where the tests will be run

# Test Strategy
There are several approaches to get a feel of what the POST and GET does

* Write test cases based on the POST and GET specifications. See [Scope](#Scope) for details.
* Automate the relevant test cases
* Run the test cases inside a [ubuntu](https://hub.docker.com/r/library/ubuntu/) based [docker](https://docs.docker.com) container and present the results in a comprehensible format
* The POST and GET responses can be consulted using the [Twitter API Console Tool](https://dev.twitter.com/rest/tools/console) as reference for Test Case design.

## Test eapproach
Testing approach will be functional testing

### Functional Testing
#### POST Endpoint
POST statuses/update endpoint only requires **status** as mandatory parameter and  _in_reply_to_status_id, lat, long_ as optional parameters

#### GET Endpoint
GET search/tweets endpoint only requires **q** as mandatory parameter and _lang, locale, count, until_ as optional parameters

# Requirements
## HW Requirements
Any capable machine running a operating system with Python 2.7.x installed and an internet connection.

# Testing tools
For test automation, Python 2.7.x has been chose along with the following modules:
* Test cases will be automated using [Python unittest] (https://docs.python.org/2.7/library/unittest.html)
* To call the GET and POST endpoints the [tweepy](http://tweepy.readthedocs.io/en/v3.5.0/) module will be used
* The automated tests will be run using [nose](https://nose.readthedocs.io/en/latest/)
