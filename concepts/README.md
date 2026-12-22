<h1>
  <span class="headline">Open House II — Data Relationships</span>
  <span class="subhead">Concepts: ERDs and References</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to describe relationships between User and Listing using an ERD.


## 1. What is an ERD?

An **Entity-Relationship Diagram (ERD)** is a picture of the data in an application. It shows the entities, their fields, and the connections between them.

We have two entities: User and Listing.

![User and Listing with no relationship yet](../assets/erd-entities.png)

MongoDB creates an `_id` for each document automatically. It identifies a document in its collection. If you know SQL, this is similar to a primary key.

## 2. Why connect our data?

Suppose Fatima creates two properties. Both should belong to Fatima.

If we copied her username into both listing documents, we might need to update both if she changes it. We can store her User ID instead.

![One-to-many User and Listing relationship](../assets/erd-ownership.png)

- One user can own zero, one, or many listings.
- Each new listing has one owner.

This is a **one-to-many relationship**. On the diagram, `1` means exactly one, and `0..*` means zero or more. The owner field references a User document.

If you know SQL, an owner reference is similar to a foreign key. MongoDB does not automatically enforce the existence of a related document like a SQL foreign key constraint can.

## 3. Why store the owner on the Listing?

Each listing has one owner, so storing a single User ID on the Listing is simple. We can find the listings belonging to any user by searching that field. We do not have to keep a second list of listing IDs on User.

Other designs are possible. This one only stores the relationship in one place.

🎓 **You Do:** Sketch the two entities and the one-to-many ownership relationship. Compare your ERD with the diagram above.

Next, we will implement this relationship.
