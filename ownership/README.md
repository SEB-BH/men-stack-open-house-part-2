<h1>
  <span class="headline">Open House II — Data Relationships</span>
  <span class="subhead">Ownership</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to connect listings to owners and protect ownership on the server.


## 1. Update the Listing model

Add this field to `models/listing.js`, inside the listing schema. Remember the comma after the previous field.

```javascript
owner: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
}
```

| Property | What it means |
| --- | --- |
| `type: mongoose.Schema.Types.ObjectId,` | An ObjectId stores the ID of a MongoDB document. |
| `ref: 'User'` | Tells Mongoose which model the ID references. |
| `required: true` | A new listing must have an owner. |

## 2. Create a listing with an owner

### Connect the Data

Every time a `Listing` is created, we must manually ADD the currently logged in user's ID to the object we're posting to the database (`req.body`)

In the `create` function in `controllers/listings.js`, add this line just before `Listing.create()`.

```javascript
req.body.owner = req.session.user._id
```

**Why the session?** The session belongs to the _logged in user_.

We can read this session because the Create route already uses `isSignedIn`.


### Test your work

<!-- Screenshot: 01-owner-id.png — Compass showing the owner ObjectId on a new listing, with the matching User ID. -->

Sign in and create a **new** listing. In Compass, confirm it contains an owner ObjectId. Compare it to the User's `_id`.

Old listings will not automatically get an owner. **It is best to delete any old listings which do not have an owner.** Use new, owned listings for the next tests.

## 3. Display the owner's username

<!-- Screenshot: 02-listed-by.png — Show page displaying the owner username below the property info. -->

### Connect the Data

Now that our `Listings` are being saved with an `owner` we can display that owner on the show page.  However, the database stores only the owner's ID. Mongoose's `populate()` finds the User document so the view can display its username.

Change the first line inside the `show` controller:

```javascript
const foundListing = await Listing.findById(req.params.listingId).populate('owner', 'username')
```

We ask for the username (and the ID is included by default). We do not need the user's password.

### Update the View

In `views/listings/show.ejs`, underneath the price, add:

```html
<p>Listed by <%= listing.owner.username %></p>
```

**Check:** Open a listing. It should show who listed the property. In Compass the owner field is still just an ObjectId.

## 4. Only the owner can edit or delete

<!-- Screenshot: 03-owner-actions.png — Owner viewing their own Show page with Edit and Delete buttons. -->
<!-- Screenshot: 04-other-user-actions.png — Second signed-in user viewing the same listing without Edit/Delete. -->

Try logging in as a different user - can you edit and delete a listing that doesn't belong to you?  We'll solve that problem on both the client side and server side by 1) hiding the edit and delete buttons from users who do not own the listing and 2) putting some logic in our controller which checks if the logged in user owns the listing before committing any changes to the database.

### Update the View

On the Show page, change the condition around `.actions` from `if (user)` to:

```html
<% if (user && listing.owner && listing.owner._id.equals(user._id)) { %>
```

Keep the action div and the closing EJS tag as they are.

`user` must exist, `listing.owner` must exist, and the owner's ID must equal the signed-in user's ID. We use `equals()` because MongoDB IDs are objects and the session may contain the ID as a string.

### Optional: add a badge

Display a Your listing label when the user is the owner.

<details>
<summary><strong>💡 Suggested badge</strong></summary>

<p><strong>views/listings/show.ejs – after the owner information</strong></p>
<pre><code class="language-html">&lt;% if (user &amp;&amp; listing.owner &amp;&amp; listing.owner._id.equals(user._id)) { %&gt;
    &lt;p&gt;&lt;span class="badge"&gt;Your listing&lt;/span&gt;&lt;/p&gt;
&lt;% } %&gt;</code></pre>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.badge {
    background: var(--accent);
    color: var(--text);
    padding: 0.25rem 0.5rem;
    border-radius: 0.5rem;
}</code></pre>

</details>
<br>

### Protect the Controller

The EJS condition only hides controls. We also need to check ownership on the server.

In `edit`, `update`, and `deleteListing`, add the following immediately after the existing check for a missing listing. Keep the original database query in all three functions (do not populate there).

```javascript
if (!foundListing.owner || !foundListing.owner.equals(req.session.user._id)) {
        return res.status(403).render('error.ejs', { message: 'Only the owner can do this.' })
    }
```

If the user does not own the property, stop the request and display our error page. 403 means the user is not allowed to perform the action.

For example, your edit function should look like this:

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – complete edit function</strong></p>
<pre><code class="language-javascript">const edit = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    if (!foundListing.owner || !foundListing.owner.equals(req.session.user._id)) {
        return res.status(403).render('error.ejs', { message: 'Only the owner can do this.' })
    }
    res.render('listings/edit.ejs', { foundListing })
}</code></pre>

</details>
<br>

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – complete update function</strong></p>
<pre><code class="language-javascript">const update = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    if (!foundListing.owner || !foundListing.owner.equals(req.session.user._id)) {
        return res.status(403).render('error.ejs', { message: 'Only the owner can do this.' })
    }

    const listingData = {}
    listingData.streetAddress = req.body.streetAddress
    listingData.city = req.body.city
    listingData.price = req.body.price
    listingData.size = req.body.size
    listingData.image = req.body.image || '/images/property-placeholder.svg'
    await Listing.findByIdAndUpdate(req.params.listingId, listingData, { runValidators: true })
    res.redirect(`/listings/${req.params.listingId}`)
}</code></pre>

</details>
<br>

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – complete deleteListing function</strong></p>
<pre><code class="language-javascript">const deleteListing = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    if (!foundListing.owner || !foundListing.owner.equals(req.session.user._id)) {
        return res.status(403).render('error.ejs', { message: 'Only the owner can do this.' })
    }
    await Listing.findByIdAndDelete(req.params.listingId)
    res.redirect('/listings')
}</code></pre>

</details>
<br>

## 🎓 You Do: Test ownership

<!-- Screenshot: 05-forbidden-edit.png — Error page (403) when a signed-in second user types another owner’s Edit URL. -->

- Sign in as Fatima and create a listing. Edit it.
- Sign in as Sara and open the same listing. There should be no Edit or Delete buttons.
- As Sara, enter Fatima's Edit URL directly. You should see an error message.
- If using Postman, try sending a PUT or DELETE with Sara's session. Expect 403.
- Return to Fatima's account and confirm editing and deleting still work.

Authentication answers **who are you?** Authorization answers **are you allowed to do this?**

Commit your work.
