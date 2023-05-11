# Mobile Applications Development Project Year 2  2023

An App that provides up to date news articles from any country in the world.


![image](https://github.com/PatrickDuffy1/Y2MADProject/assets/101258287/cb0500fd-0170-4e01-8d9d-988f0919bda5)


***

## Features
### Home Page
* Displays a list of articles in your chosen category for your chosen country.
* A menu that allows you to select a category.
* A button on each article that allows you to save the article to the "Saved Articles" page.
* A Swipe Down gesture to refresh the articles in the Home Page. 

### Article Page
* Displays your chosen article full screen with additional content.
* Button to take you to the original webpage of the article in the browser.

### Saved Articles Page
* Displays a list of articles that you have saved.
* A button on each article that allows you to remove the article from the "Saved Articles" page.
* A Delete All button that allows you to delete all of the saved articles.

### Settings Page
* A button that allows you to select the country that your news articles will be from.
* Defaults to a short list of countries for convenience.
* Toggle button to change between short list and full list of countries.
* Toggle button for Offline Mode to reduce the limited number of API calls (API has a limit of 200 calls per day).
* Toggle button to turn on your location which gives you the ability to set the country based on your location.


***

## Installation and Running
**Prerequisites:**
* Ionic 6.20.9
* Node.js

**Installation**
* After clone start Command Prompt from root folder.
* Run "npm install"

**Running**
* Run "ionic serve" or "ionic serve --lab"


***


## Requirements Compliance Checklist
* The App must run - Yes.
* Two-way data binding - Yes (Used in some toggle in the Settings Page).
* Navigation - Yes (4 pages: Home, Article, Saved Articles, Settings).
* An Ionic Native/Cordova/Capacitor plugin - Yes (2 plugins: '@capacitor/geolocation', '@capacitor/browser').
* A HTTP client to read JSON data from an external URL - Yes (NewsData.io, Geocoding from rapidapi.com).
* Data Persistence - Yes (Data storage takes place in multiple files).