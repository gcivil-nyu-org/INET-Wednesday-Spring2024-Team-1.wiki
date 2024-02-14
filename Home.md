Welcome to the INET-Wednesday-Spring2024-Team-1 wiki!

![high level context](https://github.com/gcivil-nyu-org/INET-Wednesday-Spring2024-Team-1/assets/54550550/e3d35fa0-5d58-4252-8e6e-d54a828e1f8a)

# User Personas
## Persona 1: Users
Our project caters to diverse users with varying needs and interests regarding cooking and meal planning. 
* Working Professionals aged 30-50 seek quick and easy recipes that can be prepared quickly, valuing the ability to order ingredients efficiently with just a few clicks. 
* Health-conscious users, typically between the ages of 25 and 40, are fitness enthusiasts who actively track calories and macronutrients, preferring recipes with comprehensive nutritional information and the ability to order ingredients that match their dietary requirements.
* Food Explorers, aged 20-35, are passionate about cooking as a hobby and love to explore diverse cuisines, enjoy trying new recipes, experiment with unique ingredients, and appreciate detailed cooking instructions. 
* Budget-friendly users, usually aged 30-45 and often parents with children, are cost-conscious and prefer recipes that use economical ingredients, aiming to find suitable recipes for family meals that can be prepared within their budget while streamlining the meal planning process.

Across all these user groups, our platform aims to provide a seamless experience for discovering recipes tailored to their specific needs and preferences. It enables one-click ordering of the required ingredients and offers a comprehensive solution for culinary exploration and practical meal planning.

## Persona 2: Admin

The administrator is responsible for managing the grocery list, which includes all the ingredients required for the recipes available on Spoonacular. This involves creating and updating the list to ensure that it reflects the latest recipe requirements.

Additionally, the administrator oversees the order management process. This includes reading and updating the status of orders placed by customers. The admin also monitors the stock of items in the store and updates it accordingly.

In the event of outdated orders or items that are no longer available, the administrator has the authority to delete such orders or remove items from the stock. This ensures that the inventory remains accurate and up to date, preventing any discrepancies or issues with fulfilling customer orders.

# Epics

## User Login/ Signup
Users should be able to create their profile/account in the app and log in. We made a story utilizing Google Auth to sign up and log in to the app. It will not be restricted to NYU staff and students as we need to access the activity data, which may be tracked on people's personal Google accounts.

## Spoonacular API implementation
Inside the app, we will need:
 * a recipe page - which has the individual recipe details and the ingredients the user can order from the store.
 * a home page - where the user can see top recommended recipes based on preferences.
 * search bars - a search bar where the user can search from the plethora of recipes.
 * a shopping cart list - a shopping cart where the user can edit the quantity and delete the ingredients if he already has those items at home.
 
We created individual stories for all of these implementations to be worked on.
 
## Grocery Store API

We tried to find an open-source grocery store API for grocery stores. Hence, we decided to create our API to simulate the grocery store part of our app. 

As a user:
* I should be able to create a grocery order list;
* I should be able to fetch my order status and order history;
* I should be able to add and edit my cart;

As an admin:
* I should be able to fetch the created grocery order;
* Update the order status;
* Manage the grocery store;

The above functionalities need to be implemented as a part of this API. We need a database on the backend with all the ingredients the user requires—an admin page to monitor all user requests, update order status, and other admin functionalities.