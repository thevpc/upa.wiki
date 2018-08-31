# Installation
The very first example we are discussing is to use UPA in a maven based java application.
The very fist thing to do is to create your maven pom.xml and add the following dependencies :
```xml
<dependency>
    <groupId>net.vpc.upa</groupId>
    <artifactId>upa-api</artifactId>
    <version>1.2.0.48</version>
</dependency>
<dependency>
    <groupId>net.vpc.upa</groupId>
    <artifactId>upa-impl</artifactId>
    <version>1.2.0.48.0</version>
</dependency>
```
To get theses jar resolved correctly by maven, one should add the master maven repo for UPA which is :

```xml

<repositories>
        <repository>
            <id>vpc-public-maven</id>
            <url>https://raw.github.com/thevpc/vpc-public-maven/master</url>
        </repository>
</repositories>
```

The next thing you need to add to setup a valid UPA project is your favourite jdbc driver. 'derby', 'mysql',"mssqlserver' and 'oracle' are supported.

```xml
<!-- if you are in Web Application -->
<dependency>
  <groupId>org.apache.derby</groupId>
  <artifactId>derby</artifactId>
  <version>10.10.1.1</version>
  <scope>runtime</scope>
</dependency>

```


That's it. You have your first project set up.

# First example
Your first example is to create a Customer Class persisted to a default derby database.
For this we will create 2 classes and one configuration file.

### upa.xml configuration file

The configuration file named "upa.xml" and stored under "/META-INF/upa.xml" (under resources), is the default and only upa configuration file. Mainly it handles databases connection parameters.


``` xml
<?xml version="1.0" encoding="UTF-8"?>
<upa xmlns="http://github.com/thevpc/upa/upa-1.0.xsd" version="1.0">
    <scan types="net.vpc.upa.tutorial.**"/>
            <connection>
                <connectionstring>
                    derby:embedded://localhost/upatutorial;structure=create;username=me;password=never
                </connectionstring>
            </connection>
</upa>
```
Actually this is a very simple example of upa.xml defining a single connection tag with the notable connectionstring tag. We will see later that, an application can handle multiple persistence units and UPA can handle multiple applications at once (for multi-tenant applications for instance).
The second important thing to notice is the form of the connectionstring. Indeed, this is no jdbc url.
Of course, jdbc urls are still supported, but for inter-language portability (upa supports java and C# for now), a standard connection string is provided.
UPA connection strings have (always) the following form :
database://location;parameters
Here database is derby:embedded which means derby rdbms using the embedded driver. I you want to use the default (network) driver, you may want to type "derby:default". If you need mysql, just type "mysql:default".

### Entity Model class
Now let's start java'ing. We create a new class Customer
``` java

package net.vpc.upa.tutorial.model;
import net.vpc.upa.*;
import net.vpc.upa.config.*;
 
@Entity
public class Customer {
 
    @Id @Sequence
    private int customerId;
    private String name;
    private java.sql.Date birthDate;
 
    public int getCustomerId() {
        return customerId;
    }
 
    public void setCustomerId(int customerId) {
        this.customerId = customerId;
    }
 
    public String getName() {
        return name;
    }
 
    public void setName(String name) {
        this.name = name;
    }
 
    public java.sql.Date getBirthDate() {
        return birthDate;
    }
 
    public void setBirthDate(java.sql.Date birthDate) {
        this.birthDate = birthDate;
    }
 
    @Override
    public String toString() {
        return "Customer{" + "customerId=" + customerId + ", name=" + name + ", birthDate=" + birthDate + '}';
    }
   
}

```

You got it, it's very JPA similar, @Entity annotating the class defines an entity class (persisted as Table). The @Id annotation defines the primary key field generated automatically (auto generated) thanks to @Sequence. That's it.  This will create a Table named "CUSTOMER" with 3 columns CUSTOMER_ID as integer, NAME as VARCHAR(255) and BIRTH_DATE as DATE. A good practice is to add @Main annotation on the "name" field for defining the main field of the entity (UPA can define only on Main field per class). If several fields are "important" to consider, they may use @Summary instead of @Main. One can also add some restriction to the field (maximum length perhaps) using @Field annotation.

An example is given here after. 

``` java

package net.vpc.upa.tutorial.model;
import net.vpc.upa.*;
import net.vpc.upa.config.*;
 
@Entity
public class Customer {
 
    @Id @Sequence
    private int customerId;
    @Main @Field(max = "50")
    private String name;
    @Summary
    private java.sql.Date birthDate;
 
    public int getCustomerId() {
        return customerId;
    }
 
    public void setCustomerId(int customerId) {
        this.customerId = customerId;
    }
 
    public String getName() {
        return name;
    }
 
    public void setName(String name) {
        this.name = name;
    }
 
    public java.sql.Date getBirthDate() {
        return birthDate;
    }
 
    public void setBirthDate(java.sql.Date birthDate) {
        this.birthDate = birthDate;
    }
 
    @Override
    public String toString() {
        return "Customer{" + "customerId=" + customerId + ", name=" + name + ", birthDate=" + birthDate + '}';
    }
   
}

```

## Persistence context usage
The last thing to consider for this "Getting Started" is to access to the database and add/remove information. This is actually done using a "PersistenceUnit". UPA supports multiple "PersistenceUnits" but one only is defined as "default" in execution context. It is retrievable using the UPA.getPErsistenceUnit() method.
### Add Customer
To add a customer, here is the simplest example
``` java
public void createCustomer(Customer customer) {
    UPA.getPersistenceUnit().persist(customer);
}
```
### Update Customer
To update a customer, here is the simplest example
``` java
public void updateCustomer(Customer customer) {
    UPA.getPersistenceUnit().merge(customer);
}
```
### Delete Customer
To delete a customer, here is the simplest example
``` java
public void removeCustomer(Customer customer) {
    UPA.getPersistenceUnit().remove(customer);
}
```

### Search for Customers
To search for all customers
``` java
public List<Customer> findAllCustomers() {
    return UPA.getPersistenceUnit().findAll();
}
```
### Search for Customers
To search for all customers by name
``` java
public List<Customer> findAllCustomersByName(String name) {
    PersistenceUnit pu=UPA.getPersistenceUnit();
    return pu.createQueryBuilder(Customer.class)
           .byField("name",name)
           .getResultList();
}
```


Retrieve all ids of customer is as simple as follows. Native Query will not be spoiled with retrieval of other columns.  
``` java
public List<String> findIdListNames() {
    return UPA.getPersistenceUnit()
    .createQuery("Select c from Customer c")
    .getIdList();
}
``` 
# WEB Project
If you are willing to use UPA in a Web application context, perhaps the easiest way to start with is to add the following dependency (note that not other considerations are ever required to distinguish between Web Managed and non Managed contexts.
[pom.xml]
```xml
<dependency>
    <groupId>net.vpc.upa</groupId>
    <artifactId>upa-web</artifactId>
    <version>1.1.0.0.0</version>
</dependency>
```
And add the UPA Context interceptor that handles session managements for each http request 
[web.xml]
``` xml
<listener>
        <listener-class>net.vpc.upa.web.UPAServletContextListener</listener-class>
</listener>
``` 