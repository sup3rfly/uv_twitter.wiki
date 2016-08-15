# Intro
Twitter is an online social networking service that enables users to send and read short 140-character messages called "tweets". Registered users can read and post tweets, but those who are unregistered can only read them. 

_src. [Wikipedia](https://en.wikipedia.org/wiki/Twitter)_

The following document represents the Testing Plan for the POST and GET endpoints of Twitter that allows a user to post or retreive Twitter statuses as shown in the [Twitter API Console Tool](https://dev.twitter.com/rest/tools/console).


## Test Objectives
The objective of the test plan is to go through and verify the functionality of the POST and GET endpoints of Twitter with some of their mandatory and optional parameters.
* Currently, the objective is to create test cases for the POST and GET endpoints
* Run regression tests (all test cases that are automated)

# Scope
Testing scope has been limited to testing the GET and POST of Twitter endpoints with some of their required and optional parameters. The test cases will cover all the required parameters and then combinations of them with the optional ones, to validate various queries/posts that can make use of the Twitter API.

## Tasks
Here is a list with all tasks identified by this testing plan:

* Test Case creation for GET and POST endpoints
* Test automation of the test cases created
* Review testing approaches with development peers
* Create an environment where the tests will be run

# Test Strategy
There are several approaches to get a feel of what the POST and GET does. To do that we can:

* Write test cases based on the POST and GET specifications. See [Scope](#Scope) for details.
* Identify and automate the relevant test cases
* Run the test cases inside a [ubuntu](https://hub.docker.com/r/library/ubuntu/) based [docker](https://docs.docker.com) container and present the results in a comprehensible format
* The POST and GET responses can be consulted using the [Twitter API Console Tool](https://dev.twitter.com/rest/tools/console) as reference for Test Case design

## Test approach
Functional testing will be used for testing the endpoints. See the [Test Cases Section](Testing Plan for GET and POST#Test Cases) to consult the POST and GET Test Cases.

### Functional Testing

### POST endpoint characteristics
#### **status**: _Required_
    The text of your status update, typically up to 140 characters. URL encode as necessary. t.co link wrapping may affect character counts.

    There are some special commands in this field to be aware of. For instance, preceding a message with “D ” or “M ” and following it with a screen name can create a direct message to that user if the relationship allows for it.

#### **in_reply_to_status_id**: _Optional_
    The ID of an existing status that the update is in reply to.

    Note:: This parameter will be ignored unless the author of the tweet this parameter references is mentioned within the status text. Therefore, you must include @username, where username is the author of the referenced tweet, within the update.
#### **lat**: _Optional_

    The latitude of the location this tweet refers to. This parameter will be ignored unless it is inside the range -90.0 to +90.0 (North is positive) inclusive. It will also be ignored if there isn’t a corresponding long parameter.

    Example Values: 37.7821120598956
#### **long**: _Optional_
    The longitude of the location this tweet refers to. The valid ranges for longitude is -180.0 to +180.0 (East is positive) inclusive. This parameter will be ignored if outside that range, if it is not a number, if geo_enabled is disabled, or if there not a corresponding lat parameter.

    Example Values: -122.400612831116

### GET endpoint characteristics
#### **q:** _Required_
        A UTF-8, URL-encoded search query of 500 characters maximum, including operators. Queries may additionally be limited by complexity.

        Example Values: @noradio

#### lang: _Optional_
    Restricts tweets to the given language, given by an ISO 639-1 code. Language detection is best-effort.

    Example Values: eu

#### locale: _Optional_
    Specify the language of the query you are sending (only ja is currently effective). This is intended for language-specific consumers and the default should work in the majority of cases.

    Example Values: ja

#### count: _Optional_
    The number of tweets to return per page, up to a maximum of 100. Defaults to 15. This was formerly the “rpp” parameter in the old Search API.

    Example Values: 100

#### until: _Optional_
    Returns tweets created before the given date. Date should be formatted as YYYY-MM-DD. Keep in mind that the search index has a 7-day limit. In other words, no tweets will be found for a date older than one week.

    Example Values: 2015-07-19

# Requirements
## HW and SW Requirements
_TODO: check whether nose needs to be installed or not on the host sytem._

Any capable machine running a operating system with [Python 2.7.x](https://www.python.org/download/releases/2.7/) and [Docker](https://docs.docker.com/engine/installation/) installed with an active internet connection. [Tweepy](http://tweepy.readthedocs.io/en/v3.5.0/) Python plugin and [nose](https://nose.readthedocs.io/en/latest/) extension must also be installed.

# Test Cases
## POST Test Cases
POST endpoint receives **status** as a mandatory parameter so several tests need to be created to test this  functionality together with the optional parameters:

* **test_post**
 will test that a regular status can be posted.

* **test_post_over_140**
 The **status** parameter is limited to over 0 and under or 140 characters max. This test will verify if a status can not be posted with over 140 characters. An error should be returned in order for the test to pass.

* **test_post_0**
 the **status** parameter is limited to over 0 and under or 140 characters max. This test will verify if a status can not be posted with 0 characters. An error should be returned in order for the test to pass.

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
test if lat and long parameters can be passed in post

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
* The automated tests will be run using [nose](https://nose.readthedocs.io/en/latest/) in a [ubuntu](https://hub.docker.com/r/library/ubuntu/) based [docker](https://docs.docker.com/) container.
