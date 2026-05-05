<img width="509" height="623" alt="Screenshot 2026-05-04 at 8 43 49 PM" src="https://github.com/user-attachments/assets/710a7722-74a1-4a99-8c94-a06af6561cf7" />


# Classes
**WhereToNext** is a Java Swing desktop app that searches the Yelp API for hotels, restaurants, and events in a given city. It is built around five classes.

**WhereToNextUI** is the main window and the entry point of the app. It builds the input form, handles the search button, and kicks off the search process. There is only ever one instance of it.

**BackgroundPanel** is a simple panel that inserts a background image behind the main screen. It has no connection to the rest of the system.

**YelpApiClient** handles all communication with the Yelp API. It sends the HTTP request and returns the results from yelp as JSON. If the API ever changes, this is the only class that needs to be updated.

**SearchController** fetches all the information for the selected city. When the user hits search, it takes the city and selected categories, calls YelpApiClient for each one, filters out businesses with too few reviews, and formats the results.

**ResultsPanel** displays formatted results in scrollable tabs grouped by Hotels, Restaurants, and Activities. Each card shows the business name, rating, and thumbnail. Users can select a day and add businesses to their itinerary.

**BusinessDetailsPage** opens in a separate window when the user clicks a business name. Shows the full business image, rating, address, phone, price range, and category. Opened from both ResultsPanel and ItineraryPage.

**ItineraryPage** shows all saved businesses organized by day in a column layout. Each day gets its own color-coded column. Supports removing individual entries and clearing all.