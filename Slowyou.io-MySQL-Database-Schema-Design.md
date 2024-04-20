Based on the provided information, here is a suggested start for the slowyou.io MySQL database schema design document:

## Slowyou.io MySQL Database Schema Design

### 1. User Management
- users table
  - id (primary key)
  - username 
  - email
  - password (hashed)
  - role (admin, partner, user)
  - created_at
  - updated_at
- user_profiles table
  - id (primary key) 
  - user_id (foreign key to users table)
  - first_name
  - last_name
  - bio
  - profile_image
- user_login_history table
  - id (primary key)
  - user_id (foreign key) 
  - login_timestamp
  - ip_address
  - user_agent

SQL SYNTAX user managment

-- Create users table

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL,
  password VARCHAR(255) NOT NULL,
  role ENUM('admin', 'partner', 'user') NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```



```sql
INSERT INTO users (username, email, password, role)
VALUES ('torarne', 'torarnehave@gmail.com', 'dev_Mandala1.', 'Admin');
```
```sql
INSERT INTO users (username, email, password, role)
VALUES ('maiken', 'msneeggen@gmail.com', 'dev_Mandala24.', 'Admin');
```

-- Create user_profiles table
```sql
CREATE TABLE user_profiles (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  first_name VARCHAR(50),
  last_name VARCHAR(50),
  bio TEXT,
  profile_image VARCHAR(255),
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

-- Create user_login_history table
```sql
CREATE TABLE user_login_history (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  login_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  ip_address VARCHAR(45),
  user_agent VARCHAR(255),
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 2. Partner Management  
- partners table
  - id (primary key)
  - user_id (foreign key to users table)
  - company_name
  - subdomain
  - status (active, inactive)
- partner_profiles table 
  - id (primary key)
  - partner_id (foreign key to partners table)
  - description 
  - logo
  - website

### 3. Revenue Streams
- revenue_streams table
  - id (primary key) 
  - name
  - description
- partner_revenue_streams table
  - id (primary key)
  - partner_id (foreign key to partners table) 
  - revenue_stream_id (foreign key to revenue_streams table)
  - config (JSON data for specific stream settings)

### 4. Social Media Integration  
- social_media_platforms table
  - id (primary key)
  - name (Instagram, Facebook, YouTube, etc)
- user_social_accounts table
  - id (primary key)
  - user_id (foreign key to users table)
  - platform_id (foreign key to social_media_platforms table) 
  - access_token
  - refresh_token
  - expires_at

### 5. Content Management
- pages table 
  - id (primary key)
  - title
  - slug
  - content
  - template
  - published_at
- page_templates table
  - id (primary key) 
  - name
  - html
  - css
  - js

### 6. Events & Workshops
- events table
  - id (primary key)
  - title 
  - description
  - start_datetime
  - end_datetime
  - location
  - capacity 
  - status (scheduled, completed, cancelled)
- event_registrations table
  - id (primary key)
  - event_id (foreign key to events table)
  - user_id (foreign key to users table)
  - registered_at

### 7. Resource Library 
- resources table
  - id (primary key)
  - title
  - description 
  - url
  - type (article, video, document, etc)
  - created_at

This schema design covers the core entities and relationships based on the provided requirements. It can be further expanded and optimized as more specific details about the functionality are known.

Some key considerations:
- Use appropriate data types and constraints 
- Define indexes on frequently queried columns
- Normalize tables to reduce data redundancy
- Use foreign key constraints to maintain referential integrity
- Consider partitioning or sharding for large tables as the application scales
- Implement secure user authentication and authorization 
- Regularly monitor and optimize query performance

The next steps would be to create the actual SQL statements to generate this schema in MySQL, populate sample data, and start building out the application layer to interact with the database.

Citations:
[1] https://fastercapital.com/content/Revenue-Streams-in-Business-Model-Canvas.html
[2] https://corporatefinanceinstitute.com/resources/accounting/revenue-streams/
[3] https://www.studentstutorial.com/php/signup-login-form-in-php-mysql
[4] https://www.slidegeeks.com/powerpoint/Revenue-Streams
[5] https://www.integrate.io/blog/complete-guide-to-database-schema-design-guide/
[6] https://www.geeksforgeeks.org/how-to-display-logged-in-user-information-in-php/
[7] https://airbyte.com/how-to-sync/instagram-to-mysql-destination
[8] https://dzone.com/articles/mysql-vs-mongodb-the-pros-and-cons-when-building-a
[9] https://fi.co/insight/the-10-most-popular-startup-revenue-models
[10] https://wordpress.org/plugins/user-login-history/
[11] https://blog.logrocket.com/building-simple-login-form-node-js/
[12] https://www.paddle.com/resources/popular-revenue-models
[13] https://www.castordoc.com/how-to/how-to-use-api-integration-in-mysql
[14] https://www.integrate.io/blog/database-schema-examples/
[15] https://docs.plesk.com/en-US/obsidian/administrator-guide/website-management/websites-and-domains/domains-and-dns/adding-subdomains.65180/
[16] https://synergywholesale.com/faq/article/creating-a-staging-environment-in-cpanel/
[17] https://www.youtube.com/watch?v=xJxmdooaZnY
[18] https://thewatch.centreon.com/data-collection-6/mysql-tables-structure-2671
[19] https://dbdiagram.io
[20] https://www.altexsoft.com/blog/software-business-models-examples-revenue-streams-and-characteristics-for-products-services-and-platforms/