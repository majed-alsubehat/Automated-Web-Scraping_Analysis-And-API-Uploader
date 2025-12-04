Project Details

- Project Objective

Extract electronic device information from Webscraper.io
 for practical RPA training.

Store and organize the extracted data in Excel.

Automatically upload the data to an external API for further processing.


- Main Features

1- Navigate to Website

Open the product page URL directly, no login required.

2- Web Scraping (Data Extraction)

Extract the following information for each product:
Product Name
Price
Description
Views / Rating

3- Save Data to Excel
Create a file DetailsDevices.xlsx containing all extracted data.

4- Upload Data to API

Convert data into JSON format.
Send data to the API via HTTP Request.
Receive confirmation from the API.
 
-Technologies and Tools
UiPath Studio (RPA)
Data Scraping Wizard
Excel Activities
HTTP Request (API Integration)
DataTables / LINQ (Data Processing)


- How to Run

Open the project in UiPath Studio.
Update the file paths and website URL in Init.xaml if needed.
Run the Main.xaml workflow.
After execution:
DetailsDevices.xlsx will be created in the Data folder.
The extracted data will be automatically uploaded to the specified API.


- Contact
MAJED Alkhaldi — majed.alsubehat@gmail.com