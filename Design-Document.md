# WeatherWear
An app that allows users to determine the most appropriate attire for the day based on temperature and outfit comparisons with past logs.

## Audience
Caters to:
People who are unable to dress well for the weather - you're either feeling too hot/ too cold.
People who are unable to make good judgment on what to best wear based on a given temperature.

## Experience
* A user goes to the link and sees a landing page, inviting them to log-in or sign-up.
* A user can choose to view previous logs of outfits & temperatures.
* A user is also able to edit information if they (a) forgot to input it the day before (b) input the wrong information.
* A user will be able to view the day's temperature, feels-like, windchill split according to morning (5-11AM), afternoon (12-5PM) and night (6PM-4AM). [TBC]
* A user is able to filter by temperature ranges to check out previous outfits.

# Technical

## Models 
* User: firstname (String), lastname (String), email (String), password (String).
* DateLog: [Log], [Weather].
* Weather: [DateLog], hightemp (String), lowtemp (String), windchill (String), highfeels (String), lowfeels (String).
* UserInput: date (String), time (String), top (String), bottom (String), outerwear (String), others (String), userfeel (String), [Weather].

## Views
index.hbs - main page view ||
layout.hbs - general format for all views ||
login.hbs - view for log-in ||
users/ new.hbs - view for sign-up (new user) ||
DateLog/ today.hbs - general weather details for the whole day, gives user the option to create entry today, gives user the option to find days with similar temperature range ||
DateLog/ index.hbs - shows monthly (TBC) overview of logs, gives user option to select past records & hopefully edit ||
UserInput/ new.hbs - allows user to key in details for the day ||
DateLog/ show.hbs: shows user's input and weather details for that specific day ||
DateLog/ similar.hbs: shows list of filtered dates with user's log ||
UserInput/ edit.hbs: edit user's input for that specific day

## Routes
GET for everything but layout and error
POST ('users/new')
POST ('login')
POST ('DateLog/today')
POST ('DateLog/index')
POST ('UserInput/new')
POST ('DateLog/show')
POST ('DateLog/similar')
POST ('UserInput/edit')

## Others
auth.js script for login | weather api & calendar api & Google Geolocation api

# Week Milestone
## Week 1
* Set up main frames
* Have routes working (buttons are leading somewhere)
* APIs are being merged correctly (Weather & Google Geolocation)
* Have usable build

## Week 2
* Features are working (user)
* APIs are being merged correctly
* Basic UI is up (organizational order)

## Week 3
* Finish features
* Make sure visuals are great (UI/ UX!)
* SHOWTIME
