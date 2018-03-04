
To search for customers by name
``` java
public List<Customer> findCustomers(Customer prototype) {
    return UPA.getPersistenceUnit()
    .createQueryBuilder(Customer.class)
    .byPrototype(prototype)
    .getResultList();
}
```

UPA make it very simple to retrieve a single column too. 
``` java
public List<String> findCustomerNames() {
    return UPA.getPersistenceUnit()
    .createQuery("Select name from Customer c order by c.name asc")
    .getValueList(0);
}
```

Search customer by prototype

``` java
public List<Customer> findCustomers(Customer prototype) {
    return UPA.getPersistenceUnit()
    .createQueryBuilder(Customer.class)
    .byPrototype(prototype)
    .getResultList();
}
``` 
Here is an example of how to retrieve any other type. 

``` java
public static class Header {
 
    private int code;
    private String label;
 
    public Header() {
    }
 
    public int getCode() {
        return code;
    }
 
    public void setCode(int code) {
        this.code = code;
    }
 
    public String getLabel() {
        return label;
    }
 
    public void setLabel(String label) {
        this.label = label;
    }
}
 
public List<Header> findCustomerHeaders() {
    return UPA.getPersistenceUnit()
    .createQuery("Select c.id code, c.name label from Client c order by c.name")
    .getResultList(Header.class);
}
``` 
