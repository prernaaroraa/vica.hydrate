# **VICA HYDRATE – Packaged Alkaline Water Startup (Digital Platform)**

## **Project Overview**

VICA HYDRATE is a startup-focused project that combines a **premium packaged alkaline water business model** with a **web-based digital platform**. The project demonstrates how modern software engineering can support startup operations including product display, customer interaction, and scalability.

The system is designed using **Spring Boot MVC architecture** with a database-driven backend and a responsive frontend interface.

---

## **Key Features**

* Dynamic product catalog for alkaline water products
* Customer inquiry and contact module
* Compliance and quality information display
* Scalable architecture for future e-commerce integration
* Clean and responsive user interface

---

## **Technology Stack**

### **Frontend**

* HTML
* CSS
* Thymeleaf

### **Backend**

* Java
* Spring Boot
* Spring MVC

### **Database**

* MySQL
* JPA / Hibernate

### **Tools**

* Eclipse / Spring Tool Suite (STS)
* MySQL Workbench
* UML Tools (Draw.io / Lucidchart)

---

## **Project Structure**

```
VICA-HYDRATE/
│
├── src/main/java/
│   ├── controller/
│   │   └── HomeController.java
│   ├── entity/
│   │   ├── Product.java
│   │   └── Inquiry.java
│   ├── repository/
│   ├── service/
│
├── src/main/resources/
│   ├── templates/
│   │   ├── index.html
│   │   ├── products.html
│   │   ├── about.html
│   │   ├── contact.html
│   │   └── compliance.html
│   ├── static/
│   │   ├── css/
│   │   └── images/
│   └── application.properties
│
└── pom.xml
```

---

## **Modules Description**

### **Home Module**

Displays brand overview, featured products, and startup introduction.

### **About Module**

Provides information about the VICA HYDRATE brand, mission, and product philosophy.

### **Products Module**

Shows product catalog including size, price, and features with dynamic data rendering.

### **Compliance Module**

Displays certifications, water standards, and regulatory compliance details.

### **Contact & Inquiry Module**

Allows users to submit inquiries which are stored in the database for lead management.

---

## **System Architecture**

The system follows a **Three-Tier Architecture**:

1. **Presentation Layer** – User Interface (HTML, CSS, Thymeleaf)
2. **Application Layer** – Business Logic (Spring Boot, MVC)
3. **Data Layer** – Database (MySQL, Hibernate)

---

## **How to Run the Project**

1. Clone the repository:

```
git clone <repository-url>
```

2. Open the project in IDE (Eclipse / STS / IntelliJ)

3. Configure database in `application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/vica_hydrate
spring.datasource.username=root
spring.datasource.password=your_password
```

4. Run the Spring Boot application:

```
Run as Spring Boot App
```

5. Open browser:

```
http://localhost:8080
```

---

## **Database Overview**

### **Product Table**

* product_id
* name
* price
* size
* description

### **Inquiry Table**

* inquiry_id
* name
* email
* message

---

## **Future Enhancements**

* Add full e-commerce functionality
* Integrate payment gateway
* Develop mobile application
* Subscription-based delivery model
* Expand product range (250 mL, 1L, 2L, 20L)
* Multi-brand beverage platform

---

## **Project Objectives**

* Develop a startup model for alkaline water
* Implement a digital platform for business support
* Apply software engineering principles (MVC, UML)
* Analyze feasibility and scalability

---

## **Author**

**VICA HYDRATE Project**

---

## **License**

This project is developed for academic purposes and demonstration of startup + software integration.

---

## **Conclusion**

VICA HYDRATE demonstrates how a traditional product-based startup can be enhanced using modern digital technologies, resulting in a scalable and future-ready business model.

