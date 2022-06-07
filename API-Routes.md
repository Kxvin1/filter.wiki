## Businesses
- Logged in users can create, update, or delete their Businesses
  - `GET /api/businesses`
  - `POST /api/businesses`
  - `PUT /api/businesses/<int:business_id>`
  - `DELETE /api/businesses/<int:business_id>`


***


## Reviews
- Logged in Users can create, read, update, or delete their Reviews
  - `GET /api/businesses/<int:business_id>/reviews`
  - `POST /api/businesses/<int:business_id>/reviews`
  - `PUT /api/businesses/<int:business_id>/reviews/<int:review_id>`
  - `DELETE /api/businesses/<int:business_id>/reviews/<int:review_id>`


***


## Images
- Logged in users can create, read, or delete their Images
- Users can only view their own Bookings and cannot view other users' Images
  - `GET /api/businesses/<int:business_id/images`
  - `POST /api/images/upload`
  - `DELETE /api/images/delete/<int:image_id>`
