<a href="https://github.com/Agaditya1000" target="_blank">
  <img src="https://img.shields.io/badge/GitHub-Agaditya1000-black?style=for-the-badge&logo=github" 
       alt="Aditya Kumar Gupta | GitHub Profile" 
       style="width: 250px; height: 55px;" width="250" height="55"/>
</a>

# E-Commerce Project (Spring Boot)

## What’s New
- Hibernate setup: auto-creates database and tables upon startup
- Clean architecture with service layers and DAOs
- Fixed bugs (product images, security, etc.)
- Supports both **IntelliJ IDEA** and **Eclipse**
- Code redesigned for better modularity and reuse
- ⚠️ Work in progress: cart logic and some endpoints may still have issues

---

## Quick Start
1. Clone the repo:
   ```bash
   git clone https://github.com/Agaditya1000/E-commerce-project-springBoot.git
   ```
2. Open it in IntelliJ (recommended) or Eclipse  
   - IntelliJ: open as a **Maven project**, ensure it's recognized as Spring Boot, and fix working directory so views load properly (see [Web Directories](#web-directories)).  
3. Switch to the `JtProject` directory.  
4. Configure database credentials in `src/main/resources/application.properties` (see [Database](#database)).  
5. Run the `main` method in `JtSpringProjectApplication.java`.  
6. Navigate to [http://localhost:8080/](http://localhost:8080/).

**Default credentials (after running `basedata.sql`):**  
- Admin → `admin / 123`  
- User → `lisa / 765`

---

## Database Setup
Use **MySQL** or **MariaDB**. Configure in `application.properties`:

```properties
db.url=jdbc:mysql://[host]:[port]/ecommjava?createDatabaseIfNotExist=true
db.username=[username]
db.password=[password]
```

Avoid using `root`; create a dedicated user with permissions.

If you encounter this error:
```
java.lang.IllegalArgumentException: Could not resolve placeholder 'db.driver'
```
— update the `mysql-connector-java` version in `pom.xml` according to your MySQL version and reload your Maven project.

Don't forget to run the `basedata.sql` script to load initial data.

---

## Web Directories (IntelliJ Fix)
Spring Boot might not detect `src/main/webapp/views` by default. To fix:
1. Go to **Edit Configurations…** in IntelliJ.
2. Select `JtSpringProjectApplication`.
3. Set the **Working directory** to `$MODULE_WORKING_DIR$`.
4. Apply and rerun — JSP views should load correctly now.

---

## Workflow Overview

![Workflow](https://github.com/jaygajera17/E-commerce-project-springBoot/assets/81226571/69951cb7-65e2-4225-8681-2542859aaec6)

- **Controller**: Handles endpoints and routes data to views.  
  ```java
  @GetMapping("login")
  public String adminlogin() {
      return "adminlogin";
  }
  ```
  This maps `/login` to the `adminlogin.jsp` view.
- **Models**: Represent entities and relationships.
- **Views**: JSP files that display data passed from controllers.

---

## Endpoints
- `/` — Home  
- `/register` — User registration  
- `/admin/products` — Product management  
- `/admin/customers` — Customer management  
- `/admin/categories` — Category management  
- `/admin/dashboard` — Admin dashboard

---

## Resources
- [Maven Official Guide](https://maven.apache.org/guides/index.html)  
- [Spring Boot Maven Plugin](https://docs.spring.io/spring-boot/docs/2.6.4/maven-plugin/reference/html/)  
- Spring Guides:
  - [Serving Web Content with Spring MVC](https://spring.io/guides/gs/serving-web-content/)
  - [Building REST Services](https://spring.io/guides/gs/rest-service/)

---

## Previews

![Preview 1](https://github.com/jaygajera17/E-commerce-project-springBoot/assets/81226571/02a04d3c-1fc9-418c-b231-639f6525d07e)  
![Preview 2](https://github.com/jaygajera17/E-commerce-project-springBoot/assets/81226571/24c4451b-43a6-4c23-a78a-786eab4303b0)  
![Preview 3](https://github.com/jaygajera17/E-commerce-project-springBoot/assets/81226571/93c1baeb-326c-450f-867e-a883900a6644)

---

## Author
**Aditya Kumar Gupta** — Full Stack Web Developer  
Based in Chennai, India  
Explore my work on [GitHub](https://github.com/Agaditya1000)

