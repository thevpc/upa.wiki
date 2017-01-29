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
            tracking.addField("creationDate", null, null, TimestampType.DEFAULT)
                    .setInsertFormula("currentTimestamp()");
            tracking.addField("creationUser", null, null, StringType.DEFAULT)
                    .setInsertFormula("currentUser()");
            tracking.addField("modificationDate", null, null, TimestampType.DEFAULT)
                    .setFormula("currentTimestamp()");
            tracking.addField("modificationUser", null, null, StringType.DEFAULT)
                    .setFormula("currentUser()");
            tracking.addField("revision", null, 0L, LongType.DEFAULT)
                    .setUpdateFormula("revision+1");
        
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
