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
