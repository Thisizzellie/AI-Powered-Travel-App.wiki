# Generating a Travel Itinerary using Google Generative AI

## Introduction
This page explains how to integrate Google Generative AI into your application to generate detailed travel itineraries based on user input. You’ll learn how to collect data through a form, construct a prompt, send it to the API, and display the results.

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


