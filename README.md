# 🎵 Music Store Analysis

## 📌 Project Overview
The **Music Store Analysis** project is a PostgreSQL-based database designed to manage and analyze data for a music store.  
It provides a complete relational schema to handle details about artists, albums, tracks, genres, media types, customers, employees, invoices, and playlists.  

This database is ideal for:
- Storing and organizing music-related metadata.
- Tracking sales, invoices, and customer activity.
- Analyzing employee performance and customer support assignments.
- Running data-driven business insights.

---

## 🗂️ Database Schema
The schema consists of multiple normalized tables to ensure data integrity and scalability.  
Below is an overview of the database entities and their relationships:

### **1. Artist**
| Column     | Type    | Description                |
|------------|---------|---------------------------|
| ArtistId   | PK, INT | Unique ID for each artist |
| Name       | TEXT    | Artist name               |

---

### **2. Album**
| Column    | Type    | Description                       |
|-----------|---------|----------------------------------|
| AlbumId   | PK, INT | Unique ID for each album         |
| Title     | TEXT    | Album title                      |
| ArtistId  | FK, INT | References **Artist(ArtistId)**  |

---

### **3. Track**
| Column       | Type    | Description                                |
|--------------|---------|-------------------------------------------|
| TrackId      | PK, INT | Unique ID for each track                  |
| Name         | TEXT    | Track name                                |
| AlbumId      | FK, INT | References **Album(AlbumId)**             |
| MediaTypeId  | FK, INT | References **MediaType(MediaTypeId)**     |
| GenreId      | FK, INT | References **Genre(GenreId)**             |
| Composer     | TEXT    | Track composer                           |
| Milliseconds | INT     | Track duration (in milliseconds)          |
| Bytes        | INT     | Track size (in bytes)                     |
| UnitPrice    | NUMERIC | Price per track                          |

---

### **4. MediaType**
| Column      | Type    | Description                   |
|-------------|---------|------------------------------|
| MediaTypeId | PK, INT | Unique ID for media type     |
| Name        | TEXT    | Media type name (e.g., MP3)  |

---

### **5. Genre**
| Column   | Type    | Description                  |
|----------|---------|-----------------------------|
| GenreId  | PK, INT | Unique ID for music genre   |
| Name     | TEXT    | Genre name (e.g., Rock)     |

---

### **6. Playlist**
| Column     | Type    | Description                      |
|------------|---------|---------------------------------|
| PlaylistId | PK, INT | Unique ID for each playlist     |
| Name       | TEXT    | Playlist name                  |

---

### **7. PlaylistTrack**
| Column     | Type    | Description                                   |
|------------|---------|----------------------------------------------|
| PlaylistId | FK, INT | References **Playlist(PlaylistId)**          |
| TrackId    | FK, INT | References **Track(TrackId)**                |

---

### **8. Employee**
| Column      | Type    | Description                                |
|-------------|---------|-------------------------------------------|
| EmployeeId  | PK, INT | Unique ID for employee                    |
| LastName    | TEXT    | Employee last name                        |
| FirstName   | TEXT    | Employee first name                       |
| Title       | TEXT    | Employee job title                        |
| ReportsTo   | FK, INT | Manager’s **EmployeeId**                  |
| BirthDate   | DATE    | Birth date                                |
| HireDate    | DATE    | Hire date                                 |
| Address     | TEXT    | Street address                           |
| City        | TEXT    | City                                     |
| State       | TEXT    | State                                    |
| Country     | TEXT    | Country                                  |
| PostalCode  | TEXT    | Postal code                              |
| Phone       | TEXT    | Contact number                           |
| Fax         | TEXT    | Fax number                               |
| Email       | TEXT    | Email address                            |

---

### **9. Customer**
| Column       | Type    | Description                                   |
|--------------|---------|----------------------------------------------|
| CustomerId   | PK, INT | Unique ID for customer                       |
| FirstName    | TEXT    | Customer first name                         |
| LastName     | TEXT    | Customer last name                          |
| Company      | TEXT    | Company name                               |
| Address      | TEXT    | Street address                             |
| City         | TEXT    | City                                       |
| State        | TEXT    | State                                      |
| Country      | TEXT    | Country                                    |
| PostalCode   | TEXT    | Postal code                                |
| Phone        | TEXT    | Contact number                             |
| Fax          | TEXT    | Fax number                                 |
| Email        | TEXT    | Email address                              |
| SupportRepId | FK, INT | References **Employee(EmployeeId)**        |

---

### **10. Invoice**
| Column          | Type    | Description                                |
|-----------------|---------|-------------------------------------------|
| InvoiceId       | PK, INT | Unique ID for invoice                     |
| CustomerId      | FK, INT | References **Customer(CustomerId)**       |
| InvoiceDate     | DATE    | Date of invoice                          |
| BillingAddress  | TEXT    | Billing address                         |
| BillingCity     | TEXT    | Billing city                            |
| BillingState    | TEXT    | Billing state                           |
| BillingCountry  | TEXT    | Billing country                         |
| BillingPostalCode | TEXT  | Billing postal code                     |
| Total           | NUMERIC | Total invoice amount                    |

---

### **11. InvoiceLine**
| Column      | Type    | Description                                |
|-------------|---------|-------------------------------------------|
| InvoiceLineId | PK, INT | Unique ID for invoice line item         |
| InvoiceId   | FK, INT | References **Invoice(InvoiceId)**         |
| TrackId     | FK, INT | References **Track(TrackId)**             |
| UnitPrice   | NUMERIC | Price per unit                           |
| Quantity    | INT     | Quantity purchased                       |

---

## 🔗 Relationships
- **Artist → Album → Track:** An artist can have multiple albums, and albums contain multiple tracks.
- **Track → MediaType / Genre:** Tracks are associated with a media type and a genre.
- **Customer → Invoice → InvoiceLine:** Customers place invoices, which include line items for purchased tracks.
- **Employee → Customer:** Employees support customers.
- **Playlist → PlaylistTrack → Track:** Playlists contain multiple tracks.

---

## 🛠️ Technologies Used
- **Database:** PostgreSQL
- **Schema Design:** Normalized relational model
- **Diagram Tool:** Entity-Relationship Diagram (ERD)
- **SQL Concepts:** Joins, Foreign Keys, Primary Keys, Normalization

---

## 🚀 Key Features
- Centralized music store data storage.
- Support for multiple artists, albums, and genres.
- Detailed invoice and sales tracking.
- Customer support representative mapping.
- Scalable and easily queryable schema.

---

## 📂 File Structure

