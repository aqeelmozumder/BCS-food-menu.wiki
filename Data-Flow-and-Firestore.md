## Data Flow and Firestore

Understanding how data is structured and flows through the application is crucial for debugging and extending the project. The entire system revolves around a single document in the Firestore database.

### Firestore Data Structure

The application uses a single Firestore document to store the entire weekly menu. This simplifies data fetching and management.

* **Collection:** `artifacts/{appId}/public/data/menu`
* **Document:** `weeklyMenu`

The `weeklyMenu` document contains a single JSON object with the following structure:

```json
{
  "Monday": {
    "Breakfast": "Scrambled Eggs & Bacon",
    "Lunch": "Chicken Caesar Wraps",
    "Dinner": "Spaghetti and Meatballs"
  },
  "Tuesday": {
    "Breakfast": "Pancakes with Syrup\nFresh Fruit",
    "Lunch": "Beef Tacos with Fixings",
    "Dinner": "Roasted Chicken & Vegetables"
  },
  "...": {}
}
```

### Data Read Flow (Public User)

This sequence diagram shows how a regular user views the menu. The key is the real-time `onSnapshot` listener, which automatically pushes updates to the user.

```mermaid
sequenceDiagram
    participant User
    participant Browser (main.js)
    participant Firestore

    User->>Browser (main.js): Loads page
    Browser (main.js)->>Firestore: Attaches onSnapshot listener to 'weeklyMenu'
    Firestore-->>Browser (main.js): Returns initial menu data
    Browser (main.js)->>Browser (main.js): Renders UI with menu data

    loop Real-time Updates
        Firestore-->>Browser (main.js): Pushes updated data (if any changes)
        Browser (main.js)->>Browser (main.js): Automatically re-renders UI with new data
    end
```

### Data Write Flow (Admin User)

This diagram shows the flow when an administrator updates the menu.

```mermaid
sequenceDiagram
    participant Admin
    participant Browser (ui.js)
    participant Browser (firebase.js)
    participant Firestore

    Admin->>Browser (ui.js): Logs in and opens Edit Modal
    Admin->>Browser (ui.js): Modifies menu text in textareas
    Admin->>Browser (ui.js): Clicks "Save All Changes"
    Browser (ui.js)->>Browser (firebase.js): Calls saveMenu() with updated menu object
    Browser (firebase.js)->>Firestore: Uses setDoc() to overwrite 'weeklyMenu' document
    Firestore-->>Browser (firebase.js): Confirms write success
    Note over Firestore: onSnapshot listener automatically fires for all connected clients (including admin)
