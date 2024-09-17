Welcome to the documentation for the Travel Itinerary Generator powered by Google Generative AI. This application allows users to input their travel details and preferences, and it generates a detailed itinerary along with suggestions for places to visit and stay.

## Introduction
This page explains how to integrate Google Gemini API into your application to generate detailed travel itineraries based on user input. 

## Form Setup
In the front-end, users will input the destination, travel dates, and preferences. This data is collected via a form and sent to the backend for processing.

### Example Form
```html
<form id="travel-form">
  <label for="destination">Destination:</label>
  <input type="text" id="destination" name="destination" required>
  
  <label for="dates">Dates:</label>
  <input type="text" id="dates" name="dates">
  
  <label for="preferences">Preferences:</label>
  <textarea id="preferences" name="preferences"></textarea>
  
  <button type="submit">Generate Itinerary</button>
</form>


