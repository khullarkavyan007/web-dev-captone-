# API contract
Base: /api

Auth: POST /auth/register, POST /auth/login, POST /auth/logout, GET /auth/me
Destinations: GET /destinations, GET /destinations/:id, POST/PUT/DELETE /destinations/:id (admin)
Packages: GET /packages, GET /packages/:id, POST /packages (admin/provider), PUT/DELETE /packages/:id
Trips: GET /trips/me, GET/POST /trips, PUT/DELETE /trips/:id, POST/PUT/DELETE /trips/:id/items/:itemId
Bookings: GET /bookings/me, GET /bookings/:id, POST /bookings, PATCH /bookings/:id/cancel, PATCH /bookings/:id/status
Reviews: GET/POST /packages/:packageId/reviews, PUT/DELETE /reviews/:id
Admin: GET /admin/stats, GET /admin/users, GET /admin/bookings, GET /admin/reports
Provider: GET /provider/stats, GET /provider/bookings, PATCH /provider/bookings/:id/status

Validate all important inputs on both sides. Calculate booking totals on the server. Never store card details. Enforce ownership/roles on backend routes, not only in React.
