# Lab 2 – Full-stack Cloud-native Development (CST8915)
---

## Demo Video
video demo: [YouTube Link](https://youtu.be/IlNO5DCLH1A)

---
## Reflection Questions

### 1. What changes did I make to the `order-service` and `product-service`?
I changed both services to use environment variables for RabbitMQ connection string and port settings. This indicates that the apps can function well in a variety of settings and don't have any hard-coded parameters. Additionally, I verified that the order-service's Azure virtual machine (VM) was connected to RabbitMQ.
### 2. Why use environment variables instead of hard-coding values?
The app is more adaptable and secure thanks to environment variables. Sensitive information, such as passwords, is not shown by the code, and you may modify settings without touching it.

### 3. Why have separate repositories for each service?
Every service can  operate independently since it has its own repository. Maintaining, updating, and deploying services independently is simpler. This facilitates conflict-free teamwork on multiple services at the same time.
---
## Links to Service Repositories

- **Order Service:** [https://github.com/anil0015/order-service-lab2]
- **Product Service:** [https://github.com/anil0015/product-service-lab2] 
- **Store Front:** [https://github.com/anil0015/store-front-lab2]
