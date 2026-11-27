## Task 1 – Web Application with RDS 

### Scenario
Host a web application on an EC2 instance and store customer data in Amazon RDS. The app is publicly accessible; the database is private and accepts connections only from the application server.

### Architecture

![Task 1 architecture](/Task%201/Task-1.png)

### Output

### Database Output
![](/Task%201/Databse%20table%20.png)

### Browser Terminal
![](/Task%201/op.png)

## Task 2 – Secure Three-Tier Architecture

### Scenario
Separate the web, application and database layers. Public users reach only the web layer; the application and database layers are not directly reachable from the internet.

### Architecture

![Task 2 architecture](/Task%202/task-2.png)

### Output

### Resource Map
![](/Task%202/resource%20map.png)
### Database Creation
![](/Task%202/DB-table.png)
### Connecting through public to private(Bastion Host)
![](/Task%202/Connencion.png)
