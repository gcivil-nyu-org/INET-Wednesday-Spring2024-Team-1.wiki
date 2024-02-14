Welcome to the INET-Wednesday-Spring2024-Team-1 wiki!

![high level context](https://github.com/gcivil-nyu-org/INET-Wednesday-Spring2024-Team-1/assets/54550550/e3d35fa0-5d58-4252-8e6e-d54a828e1f8a)

# User Personas
## Persona 1: Users
Our project caters to a diverse set of users with varying needs and interests when it comes to cooking and meal planning. 
* Working Professionals, aged 30-50, seek quick and easy recipes that can be prepared in a short amount of time, valuing the ability to order ingredients efficiently with just a few clicks. 
* Health-Conscious Users, typically between the ages of 25-40, are fitness enthusiasts who actively track calories and macronutrients, preferring recipes with comprehensive nutritional information and the ability to order ingredients that match their dietary requirements.
* Food Explorers, aged 20-35, are passionate about cooking as a hobby and love to explore diverse cuisines, enjoying trying new recipes, experimenting with unique ingredients, and appreciating detailed cooking instructions. 
* Budget-Friendly Users, usually aged 30-45 and often parents with children, are cost-conscious and prefer recipes that use economical ingredients, aiming to find suitable recipes for family meals that can be prepared within their budget while streamlining the meal planning process.

Across all these user groups, our platform aims to provide a seamless experience for discovering recipes tailored to their specific needs and preferences, as well as enabling one-click ordering of the required ingredients, offering a comprehensive solution for both culinary exploration and practical meal planning.

## Persona 2: Admin
# Epics

## User Login/ Signup
Users should be able to create their profile/account in the app and log in. We created a story utilizing Google Auth to sign up and log in to the app. It will not be restricted to NYU staff and students as we need to access the activity data, which may be tracked on people's personal Google accounts.

## Spoonacular API implementation
Inside the app, we will need:
 * a recipe page - which has the individual recipe details and the ingredients which the user can order from the store.
 * a home page - where the user can see top recommended recipes based on his preferences.
 * search bars - a search bar where the user can search  from the plethora of recipes.
 * a shopping cart list - a shopping cart where the user can edit the quantity and can also delete the ingredients if he already has those items at home.
 
We created individual stories for all of these implementations to be worked on.
 
## Grocery Store API