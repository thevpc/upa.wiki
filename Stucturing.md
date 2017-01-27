# Concept Items
UPA defines several structuting concept items
## PersistenceGroup
PersistenceGroup is a collection of PersistenceUnit objects.
## PersistenceUnit
A Persistence Group is an Object representation a Relational DataSet. PersistenceUnit(s) manage Packages,Entities, Relations and Indexes.
## Package
A Package is a logical bundle of sub packages or entities. It is entended for organization purpuses. Usually, Entities of the same Business Modules should belong to the same Package. A Package may be composed of other sub packages.
## Entity
An Entity s an Object Representation of a relational Tables or View (or none) Usually but not always, a Relation is mapped to a Table.
## Relation
A Relation is an Association between two Entities. Usually but not always, a Relation is mapped to a Relational FOREIGN KEY.
## Index
An Index is a constraint on field values Usually but not always, an Index is mapped to a Relational INDEX.
## Trigger
A Trigger is a special CallBack Mechanism that should handle Data Modification. Triggers may or may be not mapped to a Relational TRIGGERS.
## Section
A Section is a Table part of fields. It is entended for organization purpuses. Usually, Fields semantically related should belong to the same Section. A Section may be composed of other sub sections.
## Field
An Entity defines a set of fields. Usually but not always, a field is mapped to a Table Column. Fields may be primitive of compound. Compound fields handle complex fields definition (such as Address). Compound field is very similar to JPA's Embedded/Embeddable concept although define it unique simple way to solve the same problem. 

# Example
Defining Packages and Section is defined using @Path annotation of "path" property. the following example define a couple of packages "Tutorial" and "Inventory". "Inventory" is a sub Package of "Tutorial". Product is an Entity defined in "Inventory". Product defines three sections "General", "Princing" and "Percentage" (as "Princing"'s child) 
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

 the same Hierarchy could be defined using the @Path annotation 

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