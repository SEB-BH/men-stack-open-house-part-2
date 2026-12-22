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

Suppose you create two property listings. Both should belong to you.

If we copied your username into both listing documents, we might need to update both if you change it. We can store your User ID instead.

![One-to-many User and Listing relationship](../assets/erd-ownership.png)

- One user can own zero, one, or many listings.
- Each new listing has one owner.

This is a **one-to-many relationship**. On the diagram, `1` means exactly one, and `0..*` means zero or more. The owner field references a User document.

If you know SQL, an owner reference is similar to a foreign key. MongoDB does not automatically enforce the existence of a related document like a SQL foreign key constraint can.

Let's use our Open House application as an example.

## **In MongoDB**

Imagine we have a `User` document:

![listing-user-owner](./assets/listing-user-owner.png)

<!-- ```
{
  _id: ObjectId("507f1f77bcf86cd799439011"),
  username: "fatima"
}
```

And a `Listing` document:

```
{
  title: "Apartment in Juffair",
  owner: ObjectId("507f1f77bcf86cd799439011")
}
``` -->

>The `owner` property stores the ID of the user who owns the listing.
>
>The owner reference connects the listing to the user.

MongoDB will not automatically check whether:

- The user actually exists when we create a listing.
- The user still exists when we retrieve a listing.
- A user owns any listings before we delete their account.

Even if we define our Mongoose schema using `required` like this:

```
owner: {
  type: mongoose.Schema.Types.ObjectId,
  ref: 'User',
  required: true
}
```

`required: true` means that an owner ID must be provided. It does **not** mean that a user with that ID must exist.

Similarly, `ref: 'User'` tells Mongoose which model to use when populating the reference. It does not enforce the relationship.

## **In SQL**

With a properly configured foreign key constraint, the database itself can enforce these relationships.

| Action                                    | MongoDB (by default) | SQL (with a foreign key constraint)               |
| ----------------------------------------- | -------------------- | ------------------------------------------------- |
| Create a listing with a valid owner       | Allowed              | Allowed                                           |
| Create a listing with a nonexistent owner | Allowed              | Rejected                                          |
| Delete a user who owns listings           | Allowed              | Rejected or handled according to configured rules |
| Automatically check that the owner exists | No                   | Yes                                               |

This concept is called **referential integrity** - ensuring that relationships between records remain valid.

## **What does this mean for us as developers?**

When using MongoDB, we are responsible for writing the application logic that keeps these relationships valid.

For example, if we add a feature that allows users to delete their accounts, we need to decide what happens to their property listings. MongoDB will not automatically delete them or prevent the account from being deleted.

Without this logic, we could end up with **orphaned documents** - listings that reference users who no longer exist.

## 3. Why store the owner on the Listing?

Each listing has one owner, so storing a single User ID on the Listing is simple. We can find the listings belonging to any user by searching that field. We do not have to keep a second list of listing IDs on User.

Other designs are possible. This one only stores the relationship in one place.

Next, we will implement this relationship.
