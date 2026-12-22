<h1>
  <span class="headline">Open House II — Data Relationships</span>
  <span class="subhead">Embedding vs. Referencing</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to decide when to embed or reference related data.

## 1. Do all relationships need IDs?

MongoDB documents can store arrays and objects. We can put related information directly inside a document. This is called **embedding**.

![Referencing points to a separate User document; embedding places a Question inside Listing](../assets/reference-vs-embedding.png)

MongoDB often favors embedding when the application reads related information together. This lets the application retrieve that information in one database operation.

Relational databases often keep data in separate tables and join them. In MongoDB, we can choose how to group the data based on how the application uses it.

## 2. Which choice works best?

| Consideration | Embed | Reference |
| --- | --- | --- |
| Usually read together | Good fit | May need an extra lookup |
| Child belongs to one parent | Often a good fit | Also possible |
| Same information is shared by many documents | May duplicate information | Often better |
| Child is queried or updated by itself often | May be harder | Often better |
| Child data can grow without a limit | Document may become too large | Often better |

MongoDB has a 16 MiB limit per document. A very long embedded array can become difficult to manage even before that limit.

There is not always a single correct answer. We choose based on how the information will be read, updated, and grow.

## 3. Our application choices

| Data | Choice | Why |
| --- | --- | --- |
| Listing owner | Reference User | The account exists independently and owns many listings. |
| Favorite users | Reference IDs | Many users and listings connect to each other. |
| Questions about a listing | Embed questions in Listing | The questions belong to the property and we want them when we show that property. |
| Question author | Reference User | A user exists independently and can write many questions. |

A document can use both techniques at once. Our Question will be embedded, but its author will be referenced.

## 4. Update the ERD

![Final ERD with embedded Question and its User author reference](../assets/erd-questions.png)

Each Listing contains zero or more Question subdocuments. A Question belongs to that Listing and has one User author. A user can write many questions. For this simple app, questions do not need their own collection.

<!-- ## 🎓 You Do: Decide

Discuss how you would store:
- Several phone numbers belonging to one contact.
- A customer linked to many appointments at a clinic.
- Hundreds of thousands of comments on a popular post.

There may be several valid choices. Explain your reasons in terms of how the data is used. -->
