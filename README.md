# recipeApp
A Flutter based recipe application with category pages, recipe details, and a user friendly mobile interface.
# Recipe App

Recipe App is a Flutter-based mobile recipe sharing application where users can discover recipes, add their own recipes, save favorites, plan weekly meals, search by ingredients, rate recipes, and interact through comments. The project uses Firebase Authentication and Cloud Firestore for user management and real-time recipe data.

The application is designed for a community-style cooking experience. Users can browse recipes as a guest, create an account for full access, publish recipes with images, and manage their own recipe collection. Admin users have an additional panel for managing recipes, comments, users, and search indexing.

## Table of Contents

- [Project Overview](#project-overview)
- [Main Features](#main-features)
- [User Features](#user-features)
- [Admin Features](#admin-features)
- [Guest Mode](#guest-mode)
- [Screens and Navigation](#screens-and-navigation)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Structure](#database-structure)
- [Setup and Installation](#setup-and-installation)
- [Firebase Configuration](#firebase-configuration)
- [Running the App](#running-the-app)
- [Creating an Admin User](#creating-an-admin-user)
- [Build Commands](#build-commands)
- [Notes](#notes)

## Project Overview

Recipe App provides a complete recipe management experience. A user can register, log in, share a recipe, upload a recipe photo, add ingredients with units, define cooking steps, select category and difficulty, add diet tags, and optionally enter calories, serving count, and cooking time.

The app also includes discovery-focused features such as category-based browsing, top-rated recipes, featured weekly recipes, a recipe spinner for deciding what to cook, and ingredient-based search. It supports both Turkish and English interface text and includes search indexing fields for both languages.

The project is built as a Flutter application and supports multiple platforms through Flutter project folders such as Android, iOS, Web, Windows, macOS, and Linux. Firebase is used as the backend service for authentication and database operations.

## Main Features

- User registration and login with Firebase Authentication
- Guest mode for browsing the app without signing in
- Recipe creation with title, description, image, category, ingredients, steps, cooking time, servings, calories, difficulty, and diet tags
- Recipe editing and deletion for recipe owners
- Recipe detail page with localized recipe content
- Favorite system with favorite count tracking
- Comment and rating system
- Average rating calculation based on user ratings
- Search by recipe name
- Search by selected ingredients
- Category filtering
- Top-rated recipe listing
- Weekly featured recipes
- Weekly meal planner
- Shopping list management
- Recipe viewing history
- Notification system for recipe interactions
- Profile page with user information and user recipes
- Dark mode and light mode support
- Turkish and English language toggle
- Admin panel for recipes, comments, users, and search reindexing

## User Features

### Authentication

Users can create an account with name, email, and password. After registration, user information is stored in the `users` collection in Firestore. The app also supports login, logout, and password reset by email.

Authentication features include:

- Register with display name, email, and password
- Login with email and password
- Password reset email
- Logout
- Firebase auth state listener for automatic session control
- Guest login option for limited access

### Recipe Browsing

The home page shows recipe cards from Firestore. Recipes are ordered by creation date and displayed with key information such as image, title, category, rating, difficulty, cooking time, and favorite count.

Users can browse:

- Newest recipes
- Recipes by category
- Top-rated recipes
- Featured recipes for the current week
- Recipes created by a specific user

### Add Recipe

Signed-in users can add new recipes from the plus button in the bottom navigation bar. The recipe form includes detailed fields instead of only a simple title and description.

A recipe can include:

- Recipe image
- Recipe name
- Description
- Category
- Cooking duration in minutes
- Serving count
- Difficulty level: easy, medium, hard
- Optional calorie value
- Diet tags such as vegetarian, vegan, diet, protein, and carbs
- Ingredients with amount and unit
- Step-by-step directions

The ingredient input supports units such as teaspoon, tablespoon, cup, piece, gram, kilogram, milliliter, liter, and pinch. Ingredients are also saved into an `ingredients` collection to support autocomplete and ingredient-based search.

### Image Upload

Recipe images are selected from the device gallery by using `image_picker`. The app supports image selection for both mobile and web. Images are uploaded through the ImgBB service and the returned image URL is stored in Firestore.

### Recipe Detail Page

The recipe detail screen gives a full view of a selected recipe. It includes all the important cooking information in one place.

The detail page shows:

- Recipe image
- Title and description
- Recipe owner information
- Category
- Cooking time
- Serving count
- Difficulty
- Calories, if provided
- Diet tags
- Ingredients
- Cooking steps
- Favorite count
- Average rating
- Comments
- Share options

Users can also adjust the serving multiplier on the detail page. This makes the recipe more practical because the serving value can be changed while viewing the recipe.

### Favorites

Signed-in users can add recipes to favorites. The app stores favorite recipe IDs under each user's document and also updates the recipe's `favoriteCount` field.

Favorite functionality includes:

- Add recipe to favorites
- Remove recipe from favorites
- View all favorite recipes on the Favorites page
- Track total favorite count for each recipe

### Comments and Ratings

Users can rate and comment on recipes. Each comment is stored under the related recipe document in a `comments` subcollection.

Comment and rating features include:

- Add comment
- Give star rating
- Display all comments for a recipe
- Delete own comments or allow admin deletion
- Automatically update average rating
- Automatically update rating count

The average rating is recalculated after comment creation, update, or deletion.

### Search

The search page has two search modes.

#### Search by Name

Users can search recipes by typing a recipe name or related keyword. The app checks both Turkish and English search index fields, so users can find recipes even when different languages are used.

Search by name supports:

- Text-based recipe search
- Category filtering
- Turkish and English indexed search fields

#### Search by Ingredient

Users can search recipes according to available ingredients. The app suggests ingredients from the `ingredients` collection and then filters recipes that include all selected ingredients.

Ingredient search supports:

- Ingredient autocomplete
- Multiple selected ingredients
- Filtering recipes that match selected ingredients
- Turkish and English ingredient fields

### Recipe Spinner

The recipe spinner helps users decide what to cook. Users can select recipes manually or use a random selection option. The wheel spins and chooses one recipe from the selected list.

Spinner features include:

- Choose how many recipe options will be used
- Select recipes manually
- Randomize recipe choices
- Spin animation
- Selected recipe result dialog
- Direct navigation to the chosen recipe

### Weekly Meal Planner

The meal planner lets signed-in users create a weekly cooking plan. Users can assign recipes to breakfast, lunch, and dinner for each day of the week.

Meal planner features include:

- Weekly calendar view
- Previous and next week navigation
- Breakfast, lunch, and dinner slots
- Recipe picker modal
- Save selected recipes in Firestore
- Remove meals from the plan
- Keep state while navigating between screens

Meal plans are stored under:

```text
users/{userId}/mealPlan/plan
```

### Shopping List

The shopping list helps users keep track of grocery items. Items are stored in each user's Firestore subcollection.

Shopping list features include:

- Add shopping items
- Mark items as checked
- Delete individual items
- Swipe-to-delete support
- Clear completed items
- Separate checked and unchecked items visually

Shopping list data is stored under:

```text
users/{userId}/shoppingList
```

### History

The app records recipe viewing history for signed-in users. When a user opens a recipe detail page, that recipe is added to the user's history.

History features include:

- Save viewed recipes
- Display recently viewed recipes
- Remove single history item
- Clear full history

History data is stored under:

```text
users/{userId}/recipeHistory
```

### Notifications

The app has an in-app notification system. Notifications are stored under each user document and can be marked as read or deleted.

Notification features include:

- Store user-specific notifications
- Show unread notification count
- Mark one notification as read
- Mark all notifications as read
- Delete notifications

Notification data is stored under:

```text
users/{userId}/notifications
```

### Profile

The profile page displays user information and personal recipe activity. Users can view their own recipes and update profile details.

Profile features include:

- Display name and email
- Profile photo support
- User's own recipes
- Recipe count
- Total likes/favorites received
- Edit profile information
- Update profile photo
- Access personal recipe list

### Theme and Language

The app includes a drawer menu with theme and language controls.

Supported options:

- Light theme
- Dark theme
- Turkish interface
- English interface

The UI uses a warm recipe-themed color palette and Google Fonts for a more polished mobile interface.

## Admin Features

Admin users get access to an additional Admin Panel from the drawer menu. The admin panel is only visible if the current user's Firestore document has:

```text
role: admin
```

The admin panel has three main tabs: Recipes, Comments, and Users.

### Admin Recipe Management

In the Recipes tab, admins can view all recipes in the system with recipe statistics.

Admins can:

- View total number of recipes
- View average rating summary
- View total favorite count
- See recipe owner email
- See each recipe's rating and favorite count
- Open any recipe detail page
- Delete any recipe
- Identify recipes with missing search index fields
- Reindex all recipes for search

### Reindex All Recipes

The admin panel includes a search maintenance feature called `Reindex All Recipes`. This tool goes through all recipe documents and fills the `searchEn` and `searchTr` fields.

This is useful when:

- Older recipes do not have search index fields
- Search results are incomplete
- Turkish and English search support needs to be refreshed
- Ingredient or title search does not return expected results

During reindexing, the app shows progress such as:

```text
Indexing... 5 / 30
```

The reindex process uses translation support and adds a small delay between documents to avoid request limits.

### Admin Comment Management

In the Comments tab, admins can review comments grouped by recipe.

Admins can:

- See recipes that have comments
- View comment count per recipe
- Open the related recipe detail page
- See commenter name
- See rating stars
- Read comment text
- Delete inappropriate or unwanted comments

When a comment is deleted, the recipe's average rating is recalculated.

### Admin User Management

In the Users tab, admins can manage registered users.

Admins can:

- View total number of users
- View number of admin users
- View number of regular users
- Search users by name or email
- See user display name and email
- Identify admin users with an admin badge
- Promote regular users to admin

The `Make Admin` action updates the selected user's Firestore document by setting:

```text
role: admin
```

## Guest Mode

The app allows users to continue as guest. Guest users can browse parts of the application, but actions that require personal data are protected.

Guest users can:

- View the home page
- Browse recipes
- Search recipes
- View featured recipes

Guest users are asked to log in when trying to use features such as:

- Add recipe
- Favorites
- Profile
- Meal planner
- History
- Personal notifications
- Recipe interactions that require an account

## Screens and Navigation

The app uses a bottom navigation bar and a drawer menu.

### Bottom Navigation

The bottom navigation contains:

- Home
- Search
- Add Recipe button
- Recipe Spinner
- Profile

### Drawer Menu

The drawer includes:

- Profile summary card
- Home
- My Recipes
- Favorites
- Recipe Spinner
- Search
- Notifications
- Meal Planner
- History
- Featured This Week
- Admin Panel, visible only for admin users
- Dark mode switch
- Language switch
- About dialog
- Logout or Login button

## Tech Stack

### Frontend

- Flutter
- Dart
- Material Design 3
- Google Fonts

### Backend and Services

- Firebase Core
- Firebase Authentication
- Cloud Firestore
- Firebase Storage package included
- ImgBB image hosting
- Google Translator package

### Flutter Packages

- `firebase_core`
- `firebase_auth`
- `cloud_firestore`
- `firebase_storage`
- `image_picker`
- `cached_network_image`
- `google_fonts`
- `share_plus`
- `uuid`
- `shared_preferences`
- `http`
- `intl`
- `translator`

## Project Structure

```text
lib/
├── main.dart
├── firebase_options.dart
├── models/
│   ├── recipe_model.dart
│   └── user_model.dart
├── screens/
│   ├── admin/
│   │   └── admin_screen.dart
│   ├── auth/
│   │   ├── login_screen.dart
│   │   └── register_screen.dart
│   ├── favorites/
│   │   └── favorites_screen.dart
│   ├── featured/
│   │   └── featured_screen.dart
│   ├── history/
│   │   └── history_screen.dart
│   ├── home/
│   │   └── home_screen.dart
│   ├── meal_planner/
│   │   └── meal_planner_screen.dart
│   ├── notifications/
│   │   └── notifications_screen.dart
│   ├── profile/
│   │   ├── profile_screen.dart
│   │   └── user_profile_screen.dart
│   ├── recipe/
│   │   ├── add_recipe_screen.dart
│   │   ├── edit_recipe_screen.dart
│   │   ├── recipe_detail_screen.dart
│   │   └── user_recipes_screen.dart
│   ├── search/
│   │   └── search_screen.dart
│   ├── shopping/
│   │   └── shopping_list_screen.dart
│   └── spin/
│       └── spin_screen.dart
├── services/
│   ├── auth_service.dart
│   ├── history_service.dart
│   ├── imgbb_service.dart
│   ├── notification_service.dart
│   └── recipe_service.dart
├── utils/
│   └── app_constants.dart
└── widgets/
    └── recipe_card.dart
```

## Database Structure

The project uses Cloud Firestore. The main collections and subcollections are listed below.

### users

Stores registered user data.

```text
users/{userId}
```

Example fields:

```text
email: string
displayName: string
photoUrl: string
favoriteRecipeIds: array
role: string
```

The `role` field is used for admin access. If the value is `admin`, the Admin Panel becomes available.

### recipes

Stores recipe documents.

```text
recipes/{recipeId}
```

Example fields:

```text
userId: string
userEmail: string
title: string
description: string
ingredients: array
steps: array
category: string
imageUrl: string
createdAt: timestamp
cookingTimeMinutes: number
servings: number
difficulty: string
calories: number
dietTags: array
favoriteCount: number
averageRating: number
ratingCount: number
originalLanguage: string
translations: map
searchEn: string
searchTr: string
featured: boolean
featuredWeek: string
```

### recipe comments

Each recipe has its own comments subcollection.

```text
recipes/{recipeId}/comments/{commentId}
```

Example fields:

```text
userId: string
userEmail: string
userName: string
text: string
rating: number
createdAt: timestamp
```

### ingredients

Used for ingredient suggestions and ingredient-based search.

```text
ingredients/{ingredientId}
```

Example fields:

```text
nameOriginal: string
nameEn: string
nameTr: string
searchEn: string
searchTr: string
createdAt: timestamp
```

### meal plan

Stores the weekly meal planner data for each user.

```text
users/{userId}/mealPlan/plan
```

### shopping list

Stores personal shopping list items.

```text
users/{userId}/shoppingList/{itemId}
```

### recipe history

Stores viewed recipes.

```text
users/{userId}/recipeHistory/{recipeId}
```

### notifications

Stores in-app notifications for each user.

```text
users/{userId}/notifications/{notificationId}
```

## Setup and Installation

### Prerequisites

Before running the project, make sure the following tools are installed:

- Flutter SDK
- Dart SDK, included with Flutter
- VS Code or Android Studio
- Flutter extension for VS Code
- Dart extension for VS Code
- Android Studio, if you want to use an Android emulator
- Git, optional but recommended

Check Flutter installation:

```bash
flutter --version
```

Check development environment:

```bash
flutter doctor
```

If `flutter doctor` shows missing Android toolchain, install Android Studio and accept Android licenses:

```bash
flutter doctor --android-licenses
```

## Firebase Configuration

This project already contains Firebase configuration files:

```text
lib/firebase_options.dart
android/app/google-services.json
firebase.json
```

The configured Firebase project is:

```text
recipe-app-e163c
```

If you want to run the project with the existing Firebase setup, keep these files as they are.

If you want to connect the app to your own Firebase project, follow these steps:

1. Go to Firebase Console.
2. Create a new Firebase project.
3. Enable Authentication.
4. Enable Email/Password sign-in method.
5. Create a Cloud Firestore database.
6. Add Android, iOS, or Web app depending on the platform you want to run.
7. Install Firebase CLI if needed.
8. Run FlutterFire configuration:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

9. Replace generated Firebase configuration files in the project.
10. Run the app again.

## Running the App

### 1. Clone or Download the Project

If you are using Git:

```bash
git clone https://github.com/your-username/recipeApp.git
cd recipeApp
```

If you downloaded the project as a ZIP file, extract it first and open the main project folder. The correct folder is the one that contains:

```text
pubspec.yaml
lib/
android/
ios/
assets/
```

Do not open only the `lib` folder in VS Code. Open the full project folder.

### 2. Open in VS Code

Open VS Code and choose:

```text
File > Open Folder
```

Select the project folder.

### 3. Install Dependencies

Run this command in the VS Code terminal:

```bash
flutter pub get
```

### 4. Select a Device

You can run the app on:

- Android emulator
- Physical Android device
- Chrome browser
- Windows desktop, if desktop support is enabled

Check available devices:

```bash
flutter devices
```

### 5. Run on Chrome

```bash
flutter run -d chrome
```

This is usually the fastest option for testing the UI.

### 6. Run on Android Emulator

Start an emulator from Android Studio or VS Code, then run:

```bash
flutter run
```

Or specify an Android device:

```bash
flutter run -d emulator-5554
```

### 7. Run on Windows

If Flutter desktop support is enabled, run:

```bash
flutter run -d windows
```

If Windows support is not enabled, use:

```bash
flutter config --enable-windows-desktop
```

Then run the Windows command again.

## Creating an Admin User

The admin panel is controlled by the `role` field in Firestore.

To make a user admin:

1. Register a normal account inside the app.
2. Open Firebase Console.
3. Go to Firestore Database.
4. Open the `users` collection.
5. Find the document of the user you want to make admin.
6. Add or update this field:

```text
role: admin
```

7. Restart the app or log out and log in again.
8. Open the drawer menu. The Admin Panel should now appear.

After at least one admin exists, that admin can promote other users directly from the Admin Panel.

## Build Commands

### Android APK

```bash
flutter build apk --release
```

The APK output is usually located at:

```text
build/app/outputs/flutter-apk/app-release.apk
```

### Android App Bundle

```bash
flutter build appbundle --release
```

### Web Build

```bash
flutter build web
```

The web build output is located at:

```text
build/web
```

## Troubleshooting

### Packages are missing

Run:

```bash
flutter pub get
```

### Flutter command is not recognized

Flutter is either not installed or not added to PATH. Install Flutter and add the Flutter `bin` folder to your system environment variables.

### Firebase initialization error

Make sure these files exist:

```text
lib/firebase_options.dart
android/app/google-services.json
```

Then run:

```bash
flutter clean
flutter pub get
flutter run
```

### Android build fails

Try:

```bash
flutter clean
flutter pub get
flutter doctor
```

Also make sure Android Studio and Android SDK are installed correctly.

### Search does not return old recipes

Open the Admin Panel and use:

```text
Reindex All Recipes (Search Fix)
```

This fills missing `searchEn` and `searchTr` fields.

### Admin panel is not visible

Check the current user's Firestore document and make sure it contains:

```text
role: admin
```

Then log out and log back in.

## Notes

- Some features require a signed-in user. Guest mode is mainly for browsing.
- Recipe image upload uses ImgBB through `ImgBBService`.
- Firestore is used as the main database for recipes, users, comments, favorites, history, meal plans, notifications, and shopping list data.
- The app contains both Turkish and English UI strings.
- Admin features are protected at UI level by checking the user's Firestore role.

## Future Improvements

Possible improvements for future versions:

- Add stronger Firestore security rules for admin-only actions
- Add recipe report system
- Add nutritional details for recipes
- Add grocery list generation from selected recipes
- Add push notifications
- Add recipe video support
- Add advanced filters for calories, duration, and difficulty
- Add unit conversion for serving changes
- Add public user profile pages with followers

## License

This project is developed for educational and portfolio purposes.
