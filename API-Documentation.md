# Transferred Lead API Endpoints Documentation

## Create a Transferred Lead

**Endpoint**: `POST /api/leads`

**Description**: Create a new transferred lead.

**Request Body**:
```json
{
  "setter_id": "int",
  "closer_id": "int",
  "name": "string",
  "address": "string",
  "zip_code": "int",
  "phone_number": "string",
  "email": "string",
  "notes": "string",
  "disposition": "enum"
}
```

**Response**: `201 Created`


**Response Body**:
```json
{
  "id": "int",
  "setter_id": "int",
  "closer_id": "int",
  "name": "string",
  "address": "string",
  "zip_code": "int",
  "phone_number": "string",
  "email": "string",
  "notes": "string",
  "disposition": "enum",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

## Read a Transferred Lead

**Endpoint:** `GET /api/leads/{id}`

**Description:** Retrieve a transferred lead by ID.

**Response:** `200 OK`

**Response Body**:
```json
{
  "id": "int",
  "setter_id": "int",
  "closer_id": "int",
  "name": "string",
  "address": "string",
  "zip_code": "int",
  "phone_number": "string",
  "email": "string",
  "notes": "string",
  "disposition": "enum",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

## Update a Transferred Lead

**Endpoint:** `PUT /api/leads/{id}`

**Description:** Update an existing transferred lead.

**Request Body:**

```json
{
  "setter_id": "int",
  "closer_id": "int",
  "name": "string",
  "address": "string",
  "zip_code": "int",
  "phone_number": "string",
  "email": "string",
  "notes": "string",
  "disposition": "enum"
}
```

**Response:** `200 OK`

**Response Body**:
```json
{
  "id": "int",
  "setter_id": "int",
  "closer_id": "int",
  "name": "string",
  "address": "string",
  "zip_code": "int",
  "phone_number": "string",
  "email": "string",
  "notes": "string",
  "disposition": "enum",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

## Delete a Transferred Lead

**Endpoint:** `DELETE /api/leads/{id}`

**Description:** Delete a transferred lead by ID.

**Response:** `204 No Content`

## List All Transferred Leads

**Endpoint:** `GET /api/transferredleads`

**Description:** Retrieve a list of all transferred leads.

**Response:** `200 OK`

**Response Body:**
```json
[
  {
    "id": "int",
    "setter_id": "int",
    "closer_id": "int",
    "name": "string",
    "address": "string",
    "zip_code": "int",
    "phone_number": "string",
    "email": "string",
    "notes": "string",
    "disposition": "enum",
    "created_at": "datetime",
    "updated_at": "datetime"
  }
]
```

# Goals API Endpoints Documentation

## Create a Goal

**Endpoint**: `POST /api/goals`

**Description**: Create a new goal.

**Request Body**:
```json
{
  "user_id": "int",
  "goal_name": "string",
  "goal_number": "int",
  "goal_type": "enum",
  "goal_value": "decimal",
  "target_date": "date",
  "status": "enum"
}

```

Response: `201 Created` Response Body:

JSON

```
{
  "id": "int",
  "user_id": "int",
  "goal_name": "string",
  "goal_number": "int",
  "goal_type": "enum",
  "goal_value": "decimal",
  "target_date": "date",
  "status": "enum",
  "created_at": "datetime",
  "updated_at": "datetime"
}

```


Read a Goal
-----------

Endpoint: `GET /api/goals/{id}`

Description: Retrieve a goal by ID.

Response: `200 OK` Response Body:

JSON

```
{
  "id": "int",
  "user_id": "int",
  "goal_name": "string",
  "goal_number": "int",
  "goal_type": "enum",
  "goal_value": "decimal",
  "target_date": "date",
  "status": "enum",
  "created_at": "datetime",
  "updated_at": "datetime"
}

```


Update a Goal
-------------

Endpoint: `PUT /api/goals/{id}`

Description: Update an existing goal.

Request Body:

JSON

```
{
  "goal_name": "string",
  "goal_number": "int",
  "goal_type": "enum",
  "goal_value": "decimal",
  "target_date": "date",
  "status": "enum"
}

```


Response: `200 OK`

Delete a Goal
-------------

Endpoint: `DELETE /api/goals/{id}`

Description: Delete a goal by ID.

Response: `204 No Content`

List All Goals
--------------

Endpoint: `GET /api/goals`

Description: Retrieve a list of all goals.

Response: `200 OK` Response Body:

JSON

```
[
  {
    "id": "int",
    "user_id": "int",
    "goal_name": "string",
    "goal_number": "int",
    "goal_type": "enum",
    "goal_value": "decimal",
    "target_date": "date",
    "status": "enum",
    "created_at": "datetime",
    "updated_at": "datetime"
  },
  ...
]
```

# SaleDetails API Documentation

## Base URL
`/api/saledetails`

## Endpoints

### Create a SaleDetail
- **POST** `/`
  - **Description**: Create a new sale detail record.
  - **Request Body**:
    ```json
    {
      "lead_id": int,
      "account_number": "string",
      "agreement_length": "string",
      "plan_type": "Basic | Pro | Premium",
      "initial_price": decimal,
      "price_per_treatment": decimal,
      "autopay": boolean,
      "ach": boolean,
      "service_date": "YYYY-MM-DD",
      "serviced": "yes | no | pending"
    }
    ```
  - **Response**: `201 Created` with the created sale detail object.

### Read SaleDetails
- **GET** `/`
  - **Description**: Retrieve a list of all sale detail records.
  - **Response**: `200 OK` with an array of sale detail objects.

### Read a SaleDetail
- **GET** `/{id}`
  - **Description**: Retrieve a specific sale detail record by ID.
  - **Response**: `200 OK` with the requested sale detail object.

### Update a SaleDetail
- **PUT** `/{id}`
  - **Description**: Update an existing sale detail record.
  - **Request Body**:
    ```json
    {
      "lead_id": int,
      "account_number": "string",
      "agreement_length": "string",
      "plan_type": "Basic | Pro | Premium",
      "initial_price": decimal,
      "price_per_treatment": decimal,
      "autopay": boolean,
      "ach": boolean,
      "service_date": "YYYY-MM-DD",
      "serviced": "yes | no | pending"
    }
    ```
  - **Response**: `200 OK` with the updated sale detail object.

### Delete a SaleDetail
- **DELETE** `/{id}`
  - **Description**: Delete a specific sale detail record by ID.
  - **Response**: `204 No Content` upon successful deletion.


# Teams and Team Members API Documentation

## Base URL
`/api`

## Teams Endpoints

### Create a Team
- **POST** `/teams`
  - **Description**: Create a new team.
  - **Request Body**:
    ```json
    {
      "team_name": "string",
      "manager_id": int
    }
    ```
  - **Response**: `201 Created` with the created team object.

### Read Teams
- **GET** `/teams`
  - **Description**: Retrieve a list of all teams.
  - **Response**: `200 OK` with an array of team objects.

### Read a Team
- **GET** `/teams/{id}`
  - **Description**: Retrieve a specific team by ID.
  - **Response**: `200 OK` with the requested team object.

### Update a Team
- **PUT** `/teams/{id}`
  - **Description**: Update an existing team.
  - **Request Body**:
    ```json
    {
      "team_name": "string",
      "manager_id": int
    }
    ```
  - **Response**: `200 OK` with the updated team object.

### Delete a Team
- **DELETE** `/teams/{id}`
  - **Description**: Delete a specific team by ID.
  - **Response**: `204 No Content` upon successful deletion.

## Team Members Endpoints

### Add a Team Member
- **POST** `/team-members`
  - **Description**: Add a new member to a team.
  - **Request Body**:
    ```json
    {
      "team_id": int,
      "user_id": int
    }
    ```
  - **Response**: `201 Created` with the created team member object.

### Read Team Members
- **GET** `/team-members`
  - **Description**: Retrieve a list of all team members.
  - **Response**: `200 OK` with an array of team member objects.

### Delete a Team Member
- **DELETE** `/team-members/{id}`
  - **Description**: Remove a member from a team.
  - **Response**: `204 No Content` upon successful deletion.
