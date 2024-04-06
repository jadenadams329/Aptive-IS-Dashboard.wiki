# Transferred Lead API Endpoints Documentation

## Create a Transferred Lead

**Endpoint**: `POST /api/transferredleads`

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

**Response**: 201 Created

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