# Concept Items
UPA defines several structuring concept items. These concepts help organizing both data and inter-modules dependencies in a multi-tenant/multi-module/plugin-based applications.

``` pre
<PersistenceGroup> Application Namespace
   |
   -----<PersistenceUnit> Datasource Namespace 
           |
           ----- <Package> Module
                    |
                    ----- <Package> Sub Module
                    |
                    ----- <Entity> Entity
                             |
                             ----- <Section> Fields Section
                             |        |
                             |        ----- <Section> Sub Fields Section
                             |        |
                             |        ----- <CompundField> Compund Field
                             |        |        |
                             |        |        ----- <Field> Primitive Field
                             |        |
                             |        ----- <Field> Field
                             |
                             ----- <CompundField> Compund Field
                             |        |
                             |        ----- <Field> Primitive Field
                             |
                             ----- <Field> Field
```



## PersistenceGroup
A PersistenceGrouup represents mainly an application or more specifically an application namespace for multi-tenant applications. It handles a collection of PersistenceUnit objects bound to an Application SecurityManager and an Application SessionManager. Hence all PersisteceUnits in the same PersistenceGroup share the very same security and session tracking mechanisms.
## PersistenceUnit
A Persistence Unit is an object representation a Data Source. It handles object definitions and data access as well. It is also responsible for managing connections to that datasource. PersistenceUnit(s) manage Packages,Entities, Relations, Indexes and Triggers.
## Package
A Package is a logical bundle of sub packages or entities. It is intended for organization purposes. Usually, Entities of the same Business Modules should belong to the same Package. A Package may be composed of other sub packages.
## Entity
An Entity is an Object Representation of a DataSet (relational Table, or View (or none),...) Usually but not always, an Entity is mapped to a Table for Relational Databases.
## Relation
A Relation is an Association between two Entities. Usually but not always, a Relation is mapped to a Relational FOREIGN KEY.
## Index
An Index is a constraint on field values. Usually but not always, an Index is mapped to a Relational INDEX.
## Trigger
A Trigger is a special CallBack Mechanism that should handle Data Modification. Triggers may or may not be mapped to Relational TRIGGERS.
## Section
A Section is an Entity's collection of fields. It is intended for organization purposes. Usually, Fields semantically related should belong to the same Section. A Section may be composed of other sub sections.
## Field
An Entity defines a set of fields. Usually but not always, a field is mapped to a Table Column. Fields may be primitive of compound. Compound fields handle complex fields definition (such as Address). Compound field is very similar to JPA's Embedded/Embeddable concept although define it's unique simple way to solve the same problem. 

# Example
Defining Packages and Section is handled using @Path annotation or "path" property. the following example defines a couple of packages "Tutorial" and "Inventory". "Inventory" is a sub Package of "Tutorial". Product is an Entity defined in "Inventory" package. Product defines three sections "General", "Princing" and "Percentage" (as "Princing"'s child) 
``` java
@Entity(path = "Tutorial/Inventory")
public class Product {
    @Id  @Sequence
    @Field(path="General");
    private int productId;
 
    @Field(path="General");
    private String name;
     
    @Field(path="General");
    private double quantity;
 
    @Field(path="Pricing");
    private double priceTaxFree;
    @Field(path="Pricing");
    private double priceIncludingTax;
    @Field(path="Pricing");
    private double priceTaxValue;
    @Field(path="Pricing/Percentages");
    private double vatPercentage;
}
```

 This produces the following hierarchy 

``` pre
<Package>Tutorial
    |
    -----<Package>Inventory
            |
            -----<Entity>Product
                    |
                    |----<Field>productId
                    |
                    |----<Section>General
                    |       |
                    |       -----<Field>name
                    |       |
                    |       -----<Field>quantity
                    |
                    -----<Section>Pricing
                            |
                            |----<Field>priceTaxFree
                            |
                            |----<Field>priceIncludingTax
                            |
                            |----<Field>priceTaxValue
                            |
                            -----<Section>Percentages
                                    |
                                    ------<Field>vatPercentage
```

 The same Hierarchy could be defined using the @Path annotation 

``` java
@Entity
@Path("Tutorial/Inventory")
public class Product {
    @Id  @Sequence
    @Path("General");
    private int productId;
 
    @Path("General");
    private String name;
     
    @Path("General");
    private double quantity;
 
    @Path("Pricing");
    private double priceTaxFree;
    @Path("Pricing");
    private double priceIncludingTax;
    @Path("Pricing");
    private double priceTaxValue;
    @Path("Pricing/Percentages");
    private double vatPercentage;
}
```