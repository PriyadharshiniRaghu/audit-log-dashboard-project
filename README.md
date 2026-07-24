## Technical Decisions

### Backend
Node.js with Express.js was used to build the REST API because it provides a lightweight and efficient server-side environment.

### Database
MongoDB was selected because audit logs are document-based records and the flexible document structure is suitable for storing different log attributes.

### Pagination
Server-side pagination was implemented to avoid loading all audit logs into the frontend at once and to improve performance for large datasets.

### Search and Filtering
Search and filtering are handled through API query parameters so that the database performs the filtering instead of transferring all records to the client.

### Sorting
Sorting is performed on the backend using MongoDB query sorting, allowing the API to return logs in the requested order.

### Bulk Data Ingestion
A bulk upload endpoint was implemented using MongoDB's `insertMany()` method to efficiently insert 10,000 audit log records.

### Frontend
A simple HTML, CSS and JavaScript frontend was used to keep the dashboard lightweight and easy to maintain.

### CORS
CORS middleware was enabled to allow the frontend and backend to communicate when running on different local development ports.

### Environment Variables
The MongoDB connection string is stored in an environment variable using a `.env` file instead of hardcoding credentials in the source code.
