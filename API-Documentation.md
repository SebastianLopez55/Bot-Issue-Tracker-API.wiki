This section outlines the available endpoints within the Bot Issue Tracker API, including their purpose and how to interact with them.

### Endpoints

#### 1. Report Issue

- **Endpoint Name**: `/user_report`
- **Method**: POST
- **Description**: Receives reports about bot issues in natural language, processes the report to identify the problem's location, type, and a summary. It then creates a ticket with this information along with the bot's real-time data.
- **Request Body**: JSON object containing the user's report.
  - Example:
    ```json
    {
      "user_report": "I've noticed that the tracking information for my delivery bot isn't updating correctly in the app. The last update was over an hour ago, but I can see the bot moving outside my window. There might be a software issue with the location tracking feature."
    }
    ```
- **Response**: JSON object representing the created ticket, including the ticket ID, problem description, type, and bot details.
  - Example:
    ```json
    {
    "bot_battery_level": 98.8,
    "bot_hardware_version": "1.0.0",
    "bot_id": "bot_id",
    "bot_location": " lat: 59.3481, lon: 172.3923 ",
    "bot_software_version": "1.0.1",
    "bot_status": "busy",
    "problem_description": "Location tracking information not updating correctly in the app",
    "problem_type": "Software",
    "ticket_id": "220a6083-a851-43bb-8212-740c2485eb92",
    "ticket_status": "OPEN"
    }
    ```

#### 2. Get Ticket Status

- **Endpoint Name**: `/ticket_status/<ticket_id>`
- **Method**: GET
- **Description**: Retrieves the current status of a ticket given its ID.
- **URL Parameter**: `ticket_id` - The unique identifier for the ticket whose status is being queried.
- **Response**: JSON object with the ticket's current status.
  - Example:
    ```json
    {
      "ticket_id": "123456",
      "ticket_status": "OPEN"
    }
    ```

#### 3. Update Ticket Status

- **Endpoint Name**: `/ticket_status/<ticket_id>`
- **Method**: PATCH
- **Description**: Updates the status of an existing ticket to reflect its current progress (e.g., from "OPEN" to "IN PROGRESS").
- **URL Parameter**: `ticket_id` - The unique identifier for the ticket whose status is being updated.
- **Request Body**: JSON object specifying the new status for the ticket.
  - Example:
    ```json
    {
      "new_status": "IN PROGRESS"
    }
    ```
- **Response**: JSON object indicating the success of the operation.
  - Example:
    ```json
    {
      "message": "Ticket status updated successfully."
    }
    ```

#### 4. Get All Tickets (Experimental)

- **Endpoint Name**: `/tickets`
- **Method**: GET
- **Description**: Retrieves a list of all tickets in the database, including their details and status. While this endpoint serves as a convenient method for administrative overview, it is currently in an experimental stage and may not be fully tested.
- **Response**: An array of JSON objects, each representing a ticket with comprehensive details.
  - **Sample Response**:
    ```json
    [
        {
            "bot_battery_level": 35.5,
            "bot_hardware_version": "1.0.0",
            "bot_id": "f7fd06d4-841f-4b08-be49-7ada7ea9c793",
            "bot_location": "lat: 37.7749, lon: -72.612",
            "bot_software_version": "1.0.1",
            "bot_status": "busy",
            "problem_description": "Bot got stuck in mud.",
            "problem_type": "Field",
            "ticket_id": "aff0e6ba-f691-43bc-aa42-821fb6fdea14",
            "ticket_status": "IN PROGRESS"
        },
        {
            "bot_battery_level": 0.0,
            "bot_hardware_version": "1.0.0",
            "bot_id": "a6dfc6f2-4007-4b82-b1db-7dc301d2b4fc",
            "bot_location": "lat: -12.7675, lon: -122.4194",
            "bot_software_version": "1.0.1",
            "bot_status": "unavailable",
            "problem_description": "Bot battery drained completely.",
            "problem_type": "Hardware",
            "ticket_id": "08d46869-0188-42ef-a529-707bdbbfbb96",
            "ticket_status": "CLOSED"
        }
    ]
    ```

**Note**: The provided `/tickets` endpoint is an experimental feature intended for exploratory or administrative purposes and has not been tested. It is recommended to approach this feature with an understanding of its potential limitations.

---


### Additional Notes

- Ensure that the `Content-Type` header is set to `application/json` when sending requests to the API.
- Replace placeholder values such as `<ticket_id>` with actual data relevant to your operation.
- The response examples provided here are illustrative and may vary based on the actual data processed by the API.

---