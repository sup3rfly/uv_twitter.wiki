# Intro

## Test Objectives
The objective of the test plan is to verify the functionality of the POST and GET endpoints of Twitter. The plan aims to validate the POST and GET endpoints and some of their mandatory and optional parameters.
* Currently, the objective is to create test cases for the POST and GET endpoints
* Run regression tests (all test cases that are automated)

# Scope
Testing scope has been limited to testing the GET and POST of Twitter endpoints with some of their required and optional parameters.
### POST parameters
* Mandatory: _**status**_
* Optional:  _**in_reply_to_status_id**, **lat**, **long**_

### GET parameters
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
* Identify and automate the relevant test cases
* Run the test cases inside a [ubuntu](https://hub.docker.com/r/library/ubuntu/) based [docker](https://docs.docker.com) container and present the results in a comprehensible format
* The POST and GET responses can be consulted using the [Twitter API Console Tool](https://dev.twitter.com/rest/tools/console) as reference for Test Case design.

## Test approach
Functional testing will be used for testing the endpoints. See the [Test Cases Section](Test Cases) to consult the POST and GET Test Cases

### Functional Testing
#### POST Endpoint
POST statuses/update endpoint only requires **status** as mandatory parameter and  _in_reply_to_status_id, lat, long_ as optional parameters

#### GET Endpoint
GET search/tweets endpoint only requires **q** as mandatory parameter and _lang, locale, count, until_ as optional parameters

# Requirements
## HW Requirements
Any capable machine running a operating system with Python 2.7.x installed and an internet connection.

# Test Cases
## POST Test Cases
POST endpoint receives **status** as a mandatory parameter so several tests need to be created to test this  functionality together with the optional parameters:

* **test_post**
 will test that a regular status can be posted.

* **test_post_over_140**
 The **status** parameter is limited to over 0 and under or 140 characters max. This test will verify if a status can be posted with over 140 characters. An error should be returned in order that the test will pass.

* **test_post_0**
 the **status** parameter is limited to over 0 and under or 140 characters max. This test will verify if a status can be posted with over 140 characters. An error should be returned in order that the test will pass.

* **test_post_special_characters**

TODO: Verify what types of characters Twitter can accept. Also create a new test with invalid special characters

* **test_post_invalid_characters**

TODO: Verify what types of characters Twitter can accept. Also create a new test with invalid special characters

* **test_post_reply**
test in_reply_to_status_id parameter. 
Note:: This parameter will be ignored unless the author of the tweet this parameter references is mentioned within the status text. Therefore, you must include @username, where username is the author of the referenced tweet, within the update.

* **test_post_reply_non_existent**
test for a non existent in_reply_to_status_id. An error must be returned.

* **test_post_location**
test lat and long parameters in post

* **test_post_reply_location**
 test in_reply_to_status_id and location parameters toghether. 

## GET Test Cases
Below are the test cases that cover the GET endpoint which receives **q** as mandatory parameter together with the optional parameters. The test cases were created based on the [GET API](https://dev.twitter.com/rest/reference/get/search/tweets).

* **test_search_hashtag**
 test if tweets can be retrieved by searching a string

* **test_search_locale**
 test if tweets can be retrieved by querying in a specific language

* **test_search_hashtag_lang_en**
 test if a search can retrieve tweets in a specific language

* **test_search_count**
 test the number of tweets to return per page

* **test_search_count_100**
 test if the number of tweets to return per page can work with 100 which is the maximum according to the API

* **test_search_count_over100**
 test if the number of tweets to return per page don't work with 100 which is the maximum according to the API

* **test_search_count_0**
 test if can return 0 tweets when searching

* **test_search_until**
 test search until some date.



# Testing tools
For test automation, Python 2.7.x has been chose along with the following modules:
* Test cases will be automated using [Python unittest] (https://docs.python.org/2.7/library/unittest.html)
* To call the GET and POST endpoints the [tweepy](http://tweepy.readthedocs.io/en/v3.5.0/) module will be used
* The automated tests will be run using [nose](https://nose.readthedocs.io/en/latest/)
