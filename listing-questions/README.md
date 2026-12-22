<h1>
  <span class="headline">Open House II — Data Relationships</span>
  <span class="subhead">Questions on Listings</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create and display questions inside a Listing document.


A listing can have many questions. Users can read questions, and signed-in users can ask them.

## 1. Prepare the Show page

<!-- Screenshot: 10-ask-question-form.png — Show page with Questions heading, question input and Post Question button. -->

### Update the View

Below the favorites section in `views/listings/show.ejs`, add:

```html
<section class="questions">
    <h2>Questions</h2>
    <p>Questions will appear here.</p>

    <% if (user && foundListing.owner) { %>
        <form action="/listings/<%= foundListing._id %>/questions" method="POST">
            <label for="text">Ask a question</label>
            <textarea id="text" name="text" rows="3" required></textarea>
            <button type="submit">Post Question</button>
        </form>
    <% } else if (!foundListing.owner) { %>
        <p>This listing needs an owner before questions can be posted.</p>
    <% } else { %>
        <p><a href="/auth/signin">Sign in</a> to ask a question.</p>
    <% } %>
</section>
```

The form reuses our existing form and button styles. We ask for the question text only. We will get the author from the session.

We use a temporary paragraph before connecting the questions array. An old listing without an owner cannot accept questions until the owner is assigned.

## 2. Make the Question schema

Inside `models/listing.js`, below the mongoose import but above the listing schema, add:

```javascript
const questionSchema = new mongoose.Schema({
    text: {
        type: String,
        required: true
    },
    author: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    }
}, { timestamps: true })
```

Add this field inside the existing listing schema after favorites:

```javascript
questions: [questionSchema]
```

We created a schema, not a separate Mongoose model. Each Question is a subdocument inside a Listing. The text is embedded, and the author is a reference to a User.

## 3. Save a question

### Connect it with a Controller

Create `controllers/questions.js`:

```javascript
const Listing = require('../models/listing')

const create = async (req, res) => {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }

    if (!foundListing.owner) {
        return res.status(400).render('error.ejs', { message: 'This listing needs an owner first.' })
    }

    const questionData = {}
    questionData.text = req.body.text
    questionData.author = req.session.user._id

    foundListing.questions.push(questionData)
    await foundListing.save()
    res.redirect(`/listings/${req.params.listingId}`)
}

module.exports = { create }
```

Find the parent Listing, create the question, push it into the array, and save the parent document. We also prevent a question from being saved on an older listing that has no owner.

### Add the route

Import the controller near the other imports in `server.js`.

```javascript
const questionsCtrl = require('./controllers/questions')
```

Add this route above the splat:

```javascript
app.post('/listings/:listingId/questions', isSignedIn, questionsCtrl.create)
```

**Check:** Sign in, open an owned listing, and submit a question. Check Compass: the text and author ID should appear inside the Listing's questions array.

## 4. Display the questions

<!-- Screenshot: 11-questions-list.png — Show page after posting questions from different users with text and author usernames. -->

### Update the View

Replace the temporary Questions paragraph with the following loop:

```html
<% if (foundListing.questions.length === 0) { %>
    <p>No questions yet.</p>
<% } %>
<% foundListing.questions.forEach((question) => { %>
    <article class="question">
        <p><%= question.text %></p>
        <% if (question.author) { %>
            <p>Asked by <%= question.author.username %></p>
        <% } else { %>
            <p>Asked by a former user</p>
        <% } %>
    </article>
<% }) %>
```

### Connect the Data

Update the query on the first line of the existing `show` function in the listings controller.

```javascript
const foundListing = await Listing.findById(req.params.listingId).populate('owner', 'username').populate('questions.author', 'username')
```

`questions.author` is the author field inside each embedded question. We can populate references inside subdocuments. Keep the rest of the Show controller unchanged.

### Optional: Style the questions

Give question articles a background, padding, and space between them.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.question {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 0.5rem;
    padding: 1rem;
    margin-bottom: 1rem;
}</code></pre>

</details>
<br>

## 🎓 You Do: Test questions

<!-- Screenshot: 12-compass-questions.png — Compass expanded questions array showing text, embedded _id, and author ObjectId. -->

- Sign in as Sara and ask a question on Fatima's listing.
- Sign in as Fatima and read the question.
- Ask another question and check both authors.
- Open Compass and expand the questions array.
- Sign out. You should still see questions, but not the form.
- Delete a practice listing with a question while signed in as the owner. Its embedded questions disappear with it; the users still exist.

Commit your work.
