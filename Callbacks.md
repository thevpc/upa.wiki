UPA is very feature rich for what concerns callbacks The following examples shows how to add dynamically five tracking fields to ALL declared entities. the entityAdded is called each Time an Entity is registered within the Framework. 

``` java
@Callback
public class TrackingSupport extends DefinitionListenerAdapter implements EntityDefinitionListener {
    @Override
    public void entityAdded(EntityDefinitionEvent event) {
        if (event.isAfter()) {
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
}
```