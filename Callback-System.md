# Callback System Introduction
UPA is very feature rich for what concerns callbacks The following examples shows how to add dynamically five tracking fields to ALL declared entities. The ```entityAdded``` is called each time an Entity is registered within the Framework. 
The fields are added to the section (created if not found) named "Tracking".
In the example, define a method named ```entityAdded``` (this is user defined name that could be changed) to which we add ```@OnCreate``` annotation and define ```EntityDefinitionEvent``` parameter.

In the method we start retrieving the entity firing the event. To that entity we add a new section (a collection of fields) in which we declare the fields.
The first Field ```createDate``` is defined as a ``` Timestamp``` formula. Actually it is an Insert Formula (evaluated only upon creation). The expression evaluated is the pre-defined ```currentTimestamp()``` UPQL function.
The field 'revision' is defined as a 'sequence' formula, initialized to ```0L``` and incremented on each update using the ```setUpdateFormula("revision+1")``` expression.

``` java
@Callback
public class TrackingSupport  {
    @OnCreate
    public void entityAdded(EntityDefinitionEvent event) {
        
            Entity entity = event.getEntity();
            Section tracking = entity.addSection("Tracking");
        tracking.addField(new DefaultFieldBuilder().setName("creationDate")
                          .setDataType(TimestampType.DEFAULT)
                          .setPersistFormula("currentTimestamp()"));

        tracking.addField(new DefaultFieldBuilder().setName("creationUser")
                          .setDataType(StringType.DEFAULT)
                          .setPersistFormula("currentUser()"));

        tracking.addField(new DefaultFieldBuilder().setName("modificationDate")
                          .setDataType(TimestampType.DEFAULT)
                          .setFormula("currentTimestamp()"));

        tracking.addField(new DefaultFieldBuilder().setName("modificationUser")
                          .setDataType(StringType.DEFAULT)
                          .setFormula("currentUser()"));

        tracking.addField(new DefaultFieldBuilder().setName("revision")
                         .setDefaultObject(0L).setDataType(LongType.DEFAULT)
                         .setUpdateFormula("revision+1"));
        
    }
}
```

# Callback Systems
## Definition Callback System
### @OnPreCreate and @OnCreate
#### Description
#### Specifications
#### Examples

### @OnPreAlter and @OnAlter
#### Description
#### Specifications
#### Examples

### @OnPreDrop and @OnDrop
#### Description
#### Specifications
#### Examples

### @OnPreInitialize and @OnInitialize
#### Description
#### Specifications
#### Examples

## Data Callback System
### @OnPrePersist and  @OnPersist
#### Description
#### Specifications
#### Examples

### @OnPreUpdate and  @OnUpdate
#### Description
#### Specifications
#### Examples

### @OnPreUpdateFormula and OnUpdateFormula
#### Description
#### Specifications
#### Examples

### @OnPreRemove and @OnRemove
#### Description
#### Specifications
#### Examples

### @OnPreReset and @OnReset
#### Description
#### Specifications
#### Examples
