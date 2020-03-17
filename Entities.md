### Entities
In Tsorm, every object we want to store in a database is an **Entity**. 
To use entities, make every object you want to store subclass `Entity`. By design, all persistent data in an entity should be immutable. This ensures that for every change to an entity, a new entity is created and can be persisted. This design choice discourages deeply nested references to entities leading to unnecessary database operations. It also catches all changes to entities.

There are several rules for entity subclasses: 
* Every entity has an integer primary key (**pk**). This is provided in the `Entity` parent class.
* All fields to be persisted must be marked final. This ensures immutability
* Any time one of these fields is to be changed, a new instance should be created.
* Fields to persist must be a primitive, a String or a wrapper around a single primitive or String (e.g. Timestamp, UUID)


### Example
```java
public class Car extends Entity {
    public final int year;
    public final String model;
    // Reference to the company that made the car
    public final int companyPk;



    public Car(int pk, int year, String model, int companyPk) {
        super(pk);
        this.year = year;
        this.model = model;
        this.companyPk = companyPk;
    }
}
```
