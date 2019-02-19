The report generator works out of the box but you need to setup a google account and enable the google drive and sheets api. A service account also needs to be setup.

Let's get started.
## 1. Clone this repository
git clone https://github.com/matt-quantblack/Scientific-Report-Generator.git

## 2. Create a google account or login to an existing one

## 3. Register for the google API's
* [Google API Console](https://console.developers.google.com/flows/enableapi?apiid=drive&pli=1)
* Create a new Project
* Go to APIs
* Click Enable APIS and Services
* Enable Google Drive and Google Sheets API's

## 4. Create the service account and download the credentials.json
* Click Credentials from the side menu
* Click Create Service Account 
* Make it project owner and give it a name, download JSON format
* Save it in the Scientific Report Generator application folder

## 5. Give google drive access to the service account
* Share a folder or team drive with the new service account email address not the google account personal email address

## 6. Check out the documentation
* Pydoc documentation can be found here [Docs](https://matt-quantblack.github.io/Scientific-Report-Generator/)

## 7. Read the Notes from the side panel

## 8. Start
* Start the program with SRG.py start (ideally on a separate thread, in linux use the &)
* When a data sheet is ready to process change the name of the data sheet to start with 'PROCESS '
* The change will be picked up and the data sheet will be processed into a report.
* Once complete the user will be notified and can download the finished report.
* Run SRG.py stop to stop the background process from running.
* All errors are recorded in errors.log
* All activity is recorded in activity.log
* Current status of running background process is saved in status.txt 