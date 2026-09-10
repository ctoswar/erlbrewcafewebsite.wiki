# API Reference

Base URL: `https://your-domain.com/api`

## Authentication

Admin endpoints require a valid session cookie. Login via `POST /api/admin/login`.

---

## Public Endpoints

### Gallery

#### Get All Gallery Photos
```
GET /api/gallery
```

### Business Hours

#### Get Business Hours
```
GET /api/hours
```

### Menu

#### Get Menu
```
GET /api/menu
```

### Seasonal Recommendations

#### Get Seasonal Recommendations
```
GET /api/recommendations
```

### Events

#### Submit Event Inquiry
```
POST /api/events/inquiries
```

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "event_type": "Birthday Party",
  "event_date": "2026-10-15",
  "message": "Looking for a venue"
}
```

### Health Check
```
GET /api/health
```

---

## Admin Endpoints

### Authentication

#### Login
```
POST /api/admin/login
```

#### Logout
```
POST /api/admin/logout
```

### Gallery Management

#### Upload Gallery Photo
```
POST /api/gallery/:slot
```

#### Delete Gallery Photo
```
DELETE /api/gallery/:slot
```

### Menu Management

#### Add/Update/Delete Categories and Items
```
POST /api/menu/categories
PUT /api/menu/categories/:id
DELETE /api/menu/categories/:id
POST /api/menu/items
PUT /api/menu/items/:id
DELETE /api/menu/items/:id
```

### Business Hours

#### Update Business Hours
```
PUT /api/hours/:id
```

### Analytics

#### Get Dashboard Analytics
```
GET /api/analytics
```

### Export

#### Export Menu
```
GET /api/export/menu?format=csv|json
```

#### Export Hours
```
GET /api/export/hours?format=csv|json
```

---

## Error Responses

```json
{
  "success": false,
  "message": "Error description"
}
```

| Status Code | Description |
|-------------|-------------|
| 400 | Bad request |
| 401 | Authentication required |
| 404 | Resource not found |
| 429 | Rate limit exceeded |
| 500 | Internal server error |
