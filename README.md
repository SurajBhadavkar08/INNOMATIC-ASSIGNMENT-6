# Smart Systems Tasks

This directory contains Python solutions for six real-world logic building problems, provided in a Jupyter Notebook format (`Smart_Systems_Tasks.ipynb`). Each problem models a different real-world scenario requiring data processing, iterative counting, conditional logic, and calculations.

## Problem Explanations

### 1. Smart Parking Lot Management System
**Function:** `manage_parking_lot(capacity, logs)`

* **Description:** Simulates managing a parking lot by tracking the entry (`"IN"`) and exit (`"OUT"`) of vehicles from a list of logs.
* **How it works:**
  * Iterates through the `logs` list.
  * Increments the vehicle count for an `"IN"` log and decrements for an `"OUT"` log (ensuring it doesn't drop below 0).
  * Tracks the peak number of vehicles parked at any given time.
  * Constantly checks if the current count exceeds the `capacity` to trigger an over-capacity alert.
  * Evaluates the final parking status as either "Available" or "Full" based on the remaining spots.

### 2. Online Food Delivery Time Estimator
**Function:** `estimate_delivery_time(distance, traffic, weather)`

* **Description:** Estimates the final food delivery time based on distance, traffic conditions, and weather conditions.
* **How it works:**
  * Calculates a base time by allocating 5 minutes for each kilometer of distance.
  * Dynamically applies an additional delay metric based on traffic: 10 minutes for "High", 5 minutes for "Medium", and no delay for standard traffic.
  * Dynamically applies an extra delay of 5 minutes if the weather condition matches "Rainy".
  * Adds the base time and both delays to determine the Estimated Time of Arrival (ETA).

### 3. Movie Theatre Seat Occupancy Analyzer
**Function:** `analyze_occupancy(total_seats, booked_seats)`

* **Description:** Analyzes seat bookings to calculate the overall occupancy percentage and determine the cinema show's availability status.
* **How it works:**
  * Computes the total number of booked seats from the list entries.
  * Calculates the current occupancy percentage by finding the ratio of booked seats to `total_seats`.
  * Applies conditional rules to evaluate status: 100% is matched to "Housefull", >= 75% triggers "Almost Full", and anything lower remains "Available".
  * Checks if the occupancy exceeds an independent high threshold (e.g., 90%) and alerts suggestions to open additional shows if necessary.

### 4. Cloud Server Load Classification System
**Function:** `classify_server_load(readings)`

* **Description:** Classifies a server's processing health state based on a sequence of CPU percentage readings.
* **How it works:**
  * Generates the mathematical average of all provided CPU performance inputs.
  * Classifies the final average using simple metric tiers:
    * **Normal:** Less than 50% average CPU.
    * **Warning:** Between 50% and 80% (inclusive) average CPU.
    * **Critical:** Greater than 80% average CPU.

### 5. Smart Classroom Resource Usage Monitor
**Function:** `monitor_resources(resources_usage)`

* **Description:** Detects overused resources in a smart classroom ecosystem by looking at consecutive hours of utilization.
* **How it works:**
  * Loops over a Python dictionary containing resource names mapped to their usage in hours (e.g., "Projector": 6, "AC": 9, "Lights": 4).
  * Compares each specific resource usage length to configured limits (e.g. max 8 hours for AC, max 10 hours for Lights).
  * Pushes resources that breach their specific usage maximums into an active violation list.
  * Evaluates the violation list to output whether an "Energy Alert" represents 'Yes' (overuses found) or 'No'.

### 6. Online Event Registration Capacity Controller
**Function:** `manage_registrations(capacity, total_registrations)`

* **Description:** Actively manages total registration lists to enforce a hard event capacity, preventing overbooking and intelligently sorting overflow users.
* **How it works:**
  * Calculates the active confirmed user count by utilizing the `min` function to prevent the confirmations from exceeding the preset total capacity.
  * Evaluates overflow/waitlist assignments by finding the margin of remaining registrations after capacity has been hit.
  * Uses a conditional check against total capacity to declare the final Registration Status configuration as either "Closed" or "Open".

## How to Run
1. Open the `Smart_Systems_Tasks.ipynb` file inside a Jupyter Notebook environment (like JupyterLab, Visual Studio Code, or Google Colab).
2. Use the **Run all** feature or execute the individual Python code blocks locally to review how each function works under the sample inputs provided.
