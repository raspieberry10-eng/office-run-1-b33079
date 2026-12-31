# APIs of this project

Base address: https://zealous-scorpion-137.convex.site

- `GET /api/office-run-1-b33079/nurses` list (public)
- `GET /api/office-run-1-b33079/services` list (public)
- `POST /api/office-run-1-b33079/bookings` send, fields: patient*, phone*, service*, nurse, date*, time*, email
- `POST /api/office-run-1-b33079/assessments` send, fields: name*, phone*, email, careneeded*, preferredcontact
- `POST /apimanage/office-run-1-b33079` admin: list, add, edit, delete, status (needs the admin password)

The database and the code that serves these APIs are the office's API engine (Convex).
