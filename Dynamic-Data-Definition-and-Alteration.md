# Dynamic Data Definition and Alteration
One of the main features of UPA is runtime Data Definition and Alteration. Let's make it clear, this features should not be used is common cases. However when dealing with mutable data model, using vertical relational mapping (field values as rows) on an immutable relational data model is all what you would'nt want to get. 
``` java
//create Persistence Group
PersistenceGroup cat = UPA.getContext().addPersistenceGroup("mycat");
 
//create Persistence Unit
PersistenceUnit sm = cat.addPersistenceUnit("manual");
//Define connexion string
sm.getParameters().setString(UPA.CONNECTION_STRING,
    "derby:embedded://testdb/manual;structure=create"
);
 
//create new entity from Cass
sm.addEntity(Client.class);
 
//start persistence unit
sm.start();
 
//open session
Session s = sm.openSession();
 
//start Definition Transaction
sm.beginStructureModification();
Entity entity = sm.getEntity("Client");
//add Field named "contactName" to the class Client
entity.addField(new DefaultFieldBuilder()
                .setName("contactName")
                .addModifier(UserFieldModifier.SUMMARY)
                .setDataType(TypesFactory.STRING)
                );
//commit Definition Transaction
sm.commitStructureModification();
 
//create Persistence Group
PersistenceGroup cat = UPA.getContext().addPersistenceGroup("mycat");
 
//create Persistence Unit
PersistenceUnit sm = cat.addPersistenceUnit("manual");
 
//create instance from Entity Manager
Client c = entity.createEntity();
 
//generate id (Primary key is not a sequence,
//but UPA is still able to suggest an Id
int key = entity.nextId();
c.setId(key);
 
c.setFirstName("Hammadi");
sm.beginTransaction(TransactionType.REQUIRED);
//insert the instance
sm.persist(c);
 
//use typeless/unstructured Record to retrieve added fields
Document found0 = sm.createQueryBuilder(Client.class)
        .setId(key).getDocument();
log.info("Found " + found0);
found0.setString("contactName", "Alia");
 
Client c2 = entity.getConverter().documentToObject(found0);
 
 
sm.merge(c2);
 
Document found = sm.createQueryBuilder(Client.class)
        .setId(key).getDocument();
 
 
sm.remove(RemoveOptions.byId(key));
 
found = sm.createQueryBuilder(Client.class)
    .setId(key).getRecord();
 //none found  actually

sm.commitTransaction();
s.close();

```