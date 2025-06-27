# Xibo Integration Guide

This guide provides instructions for setting up the food menu on the Xibo digital signage players.

---

## The `views/` Directory

The `/views/` folder in the project contains a set of standalone HTML files specifically designed to be used as Webpage widgets in Xibo. These files are different from the main `index.html` application because they are simplified and styled for large-format, vertical displays.

- **xibo_breakfast.html**: Displays only today's breakfast menu.
- **xibo_lunch.html**: Displays only today's lunch menu.
- **xibo_dinner.html**: Displays only today's dinner menu.
- **xibo_weekly.html**: Displays the entire weekly menu in a two-column, auto-scrolling grid format perfect for vertical screens.

---

## Setup Instructions

1. Log in to your **Xibo CMS**.
2. Navigate to the **Layouts** section and open the layout you wish to add the menu to.
3. From the toolbar, **drag and drop a Webpage widget** onto your layout timeline.
4. In the widget's properties window, go to the **Configuration** tab.
5. In the **URL** field, enter the full path to the desired view. For example: https://food.brentwood.ca/views/xibo_weekly.html

6. Set the **Duration** for how long you want this view to be on screen.

> **IMPORTANT**: For the `xibo_weekly.html` view, set the duration to **45 seconds** to match the scroll animation time. This ensures the entire menu scrolls by once.

7. Check the **"Background transparent?"** box to allow any background colors or images in your layout to show through.
8. **Save** the widget and **Publish** the layout.
