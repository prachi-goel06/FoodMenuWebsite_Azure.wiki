Welcome to the FoodMenuWebsite_Azure wiki!
	A website hosted on Azure to show menu of restaurant with filters set by users

Description:
This project helps to understand how data should be stored effectively on cloud to ensure better Quality of service for a website. 

It maintains Menu of restaurant: Food Name, Image, Calories, weight, fat content, ingredients and type of food. 

To ensure better quality of service: 
1.	Csv data (Calories, weight, fat content, ingredients and type of food) is uploaded on Azure Database MySQL Server
2.	Images are stored on Azure Cosmos DB

*For images Cosmos DB is used because no query is required on the images and hence fetching the image from cosmos DB is much efficient and require less amount of time than MYSQL Server.

Creating the website to do the following: 
1.	Show pictures of food with name, number of calories and genre/type next to (right or left) each picture. 
2.	Display food items to the user for only the range of calories specified by the user.
3.	Allow a user to query for all foods with calories greater than a value supplied by the user. 
4.	Allow a user to give an ingredient name and replace it another name. Display the foods that contains the changed ingredient. 
5.	Allow a user to remove all foods greater than a specific fat content which weigh less than a specified amount from the list and display the removed food items. 
6.	Show top 3 requested maximum Calorie request.
7.	show how a user can remove all unhealthy snacks (allow user to specify an excessive fat content, or genre, or calories) 

Project Pre-requisites:
3.	Azure account
4.	Azure Database MySQL Server
5.	Azure Cosmos DB
6.	Azure Linux Virtual Machine
7.	Flask Installed on VM
8.	MySQL db installed on VM
9.	pymongo installed on VM 

Mode of scripting: Python

Files: 
File Name	Purpose
Create_table.py	Creates the table for Menu in Azure MySQL server 
upload_csv_data_mySQL.py	Uploads the data of Each csv to MySQL
upload_image_cosmosDB.py	Uploads the each image to Azure cosmos Db
flaskapp.py	Python file to render web application





