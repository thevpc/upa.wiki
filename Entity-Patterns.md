TO.DO
### @Entity
#### Description
Entities are the default Mapping Items in UPA. One Entity is usually mapping to a single RDBMS Table.
#### Specifications
@Entity is applicable to Java Classe to define an UPA Entity. The annotation is defined mainly by :  

Annotation attribute | Description
------------ | -------------
name         | Entity Name, this is an internal name
short name   | short name is an auxiliary Name, it could (or could not) used to generated naming items related to this entity by prefixing this name
idType       | Type of Identity Class (if using Complex Id of creating a Document/Record Unstructured Type)
modifiers  and excludeModifiers | Tags for customizing Entity behaviour (enabling/excluding update feature for instance)
path         | Entity 'Package path' as '/' separated package names
listOrder | 'order by' expressions for 'default' select queries
archivingOrder | archiving order is the default order used when importing/exporting items

#### Examples
Simple Example : 
``` java

@Entity
public class Custmer{
 @Id private int id;
 private String name;
 //get/set
}
```

Example with default list ordering : 
``` java

@Entity(listOrder='name asc')
public class Custmer{
 @Id private int id;
 private String name;
 //get/set
}

//Customers are ordered by 'name' ascending order
List<Customer> all=UPA.getPersistenceUnit().findAll(Customer.class)
```

### @Entity Mapping Object
#### Description
The same annotation could be used to define a Mapping Object instead of a simple Entity. 
A Mapping Object is a class responsible of describing ORM Mapping rules without spoiling the Model Class with UPA related annotations. That's to say, finally one can (xml free) separate responsibilities of Access Layer (DAL) and DTO (Value Object/ Model Class). The Model class become a simple Pojo class, with no annotation on it. The MO class will be responsible of producing all ORM rules in a per field manner (based on the field name). 
To Map the MO to the DTO class, entityType attribute in @Entity should point to the DTO class.
 
#### Specifications

Annotation attribute | Description
------------ | -------------
entityType   | if defined, this class will a "Mapping Object" instead of being an entity Itself.
idType       | Type of Identity Class (if using Complex Id of creating a Document/Record Unstructured Type)
modifiers  and excludeModifiers | Tags for customizing Entity behaviour (enabling/excluding update feature for instance)
useEntityTypeFields | When true (default) the Entity Class (entityType attribute defined) is parsed for fields
useEntityTypeModifiers | When true (default) the Entity Class (entityType attribute defined) is parsed for modifiers
useEntityTypeExtensions |  When true (default) the Entity Class (entityType attribute defined) is parsed for modifiers  

#### Examples

In the following example an entity named 'TheCustomer' mapped by default to a 'THE_CUSTOMER' Table.
The Entity will handle 4 fields : 
* id  : defined as in in Customer and annotated as @Id in CustomerMO
* name : defined in Customer and not overridden or removed in CustomerMO 
* number as String : defined as int in Customer but changed to String in CustomerMO 
* lastName as String : not defined in Customer  but added by CustomerMO

Note that 'desc' will not be defined in TheCustomer Entity because 'removed' in CustomerMO using the @Ignore annotation
Note also that fields in an MO abject could be _static_ or _non static_ . That may be defined as type FieldDesc which helps not 'changing' the field type by the selector.


``` java

@Entity(entityClass=Custmer.class,name='TheCustomer')
public class CustmerMO{
 private static @Id FieldDesc id;

 private private String number;
 private String lastName;

 @Ignore
 private FieldDesc desc;
}

public class CustmerMO{
 private int id;
 private int number;
 private String name;
 private String desc;
}

```



### @Partial
#### Description
#### Specifications
#### Examples

### @View
#### Description
#### Specifications
#### Examples

### @UnionEntity
#### Description
#### Specifications
#### Examples

### @Singleton
#### Description
#### Specifications
#### Examples

### @Hierarchy
#### Description
#### Specifications
#### Examples
