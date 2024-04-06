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