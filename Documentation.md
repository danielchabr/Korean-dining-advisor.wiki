# Purpose and features
## Purpose
We have a first-hand experience of coming to South Korea and having trouble ordering food in Korean restaurants. Many of the restaurants offer menus only in Korean and the staff can not speak English in most cases. The Korean cuisine is very rich and tasty we would like to unlock this treasure to the many coming foreigners.

For an average westerner the Hangul alphabet is impossible to read without further knowledge. Even after installing Korean keyboard on my phone and trying to translate the meals on the menu, the results very greatly unsatisfactory.
##Implemented features
- search for a meal in Hangul or English
- get a list of all meals
- detail view of a meal
- rate a meal
- insert a new meal
- edit an existing meal
- upload picture of a meal
- create and sign in a user
- automatically transliterate and translate Hangul name

## Demonstration
- [Android client video on YouTube](https://youtu.be/G8AE-uM5Uyc)

<img width="288" alt="screen shot 2015-12-07 at 13 42 16" src="https://cloud.githubusercontent.com/assets/3509981/11619189/6195149c-9ce8-11e5-8b12-3e2bcdfb01b4.png">

- [AngularJS client for listing meals](http://kda-damell.rhcloud.com/)

<img width="788" alt="screen shot 2015-12-07 at 13 43 06" src="https://cloud.githubusercontent.com/assets/3509981/11619199/85fef49c-9ce8-11e5-8038-8c8dc1176782.png">

# System architecure
## System architecture diagram
![diagram](https://cloud.githubusercontent.com/assets/14276869/11619757/d5003078-9cee-11e5-82d9-a9c62641bf70.PNG)
## Communication of system components
## Class diagram
## Database diagram
![database diagram](https://cloud.githubusercontent.com/assets/4125656/11619276/3f8bbbac-9ce9-11e5-8ec2-df914057cd51.png)
## Communication of Web-APIs
### Microsoft Bing translate API
- provides translation from Korean to English
- has Microsoft Translator java libriry for accessing its API

### Glosbe API
- provides transliteration from Hangul to Latin
- request URL : https://glosbe.com/transliteration/api
- accessed via REST API

# Modification tips
All repositories and services (including external translation and transliteration service) have interfaces and thus can be easily replaced with different implementations. The server exposes documented REST API which can be accessed with arbitrary client which we demonstrated by developing both Android client with full functionality and an AngularJS browser client that lists the meals.

# Testing
Testcase|Input|Expected Output|Actual Output
--------|-----|---------------|-------------
check if password password is right|"mypass"|true|true
check if password password is wrong|"wrongpassword"|false|false
find all Meals|getMeals("")|NotNull|NotNull
add Meal|new Meal()|NotNull|NotNull
compare 2 Meals with same properties|new Meal(), new Meal()|false|false
