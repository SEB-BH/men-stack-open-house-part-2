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
| `type` | An ObjectId stores the same kind of ID as a MongoDB document. |
| `ref: 'User'` | Tells Mongoose which model the ID references. |
| `required: true` | A new listing must have an owner. |

## 2. Create a listing with an owner

### Connect the Data

In the `create` function in `controllers/listings.js`, add this line just before `Listing.create()`.

```javascript
listingData.owner = req.session.user._id
```

We can read this session because the Create route already uses `isSignedIn`.

**Why the session?** The browser should not be allowed to choose which user's ID owns the listing. Do not add an owner input to New or Edit. Leave the owner out of the Update data object.

### Test your work

<!-- Screenshot: 01-owner-id.png — Compass showing the owner ObjectId on a new listing, with the matching User ID. -->

Sign in and create a **new** listing. In Compass, confirm it contains an owner ObjectId. Compare it to the User's `_id`.

Old listings will not automatically get an owner. Keep them read-only for now, or assign a known creator's actual ObjectId using Compass. Do not assign a listing to a random user. Use new, owned listings for the next tests.

## 3. Display the owner's username

<!-- Screenshot: 02-listed-by.png — Show page displaying the owner username below the property info. -->

### Update the View

In `views/listings/show.ejs`, underneath the price, add:

```html
<% if (foundListing.owner) { %>
    <p>Listed by <%= foundListing.owner.username %></p>
<% } else { %>
    <p>Owner not assigned</p>
<% } %>
```

### Connect the Data

Change the first line inside the `show` controller:

```javascript
const foundListing = await Listing.findById(req.params.listingId).populate('owner', 'username')
```

The database stores only the owner's ID. Mongoose's `populate()` finds the User document so the view can display its username.

We ask for the username (and the ID is included by default). We do not need the user's password.

**Check:** Open a listing. It should show who listed the property. In Compass the owner field is still just an ObjectId.

## 4. Only the owner can edit or delete

<!-- Screenshot: 03-owner-actions.png — Owner viewing their own Show page with Edit and Delete buttons. -->
<!-- Screenshot: 04-other-user-actions.png — Second signed-in user viewing the same listing without Edit/Delete. -->

### Update the View

On the Show page, change the condition around `.actions` from `if (user)` to:

```html
<% if (user && foundListing.owner && foundListing.owner._id.equals(user._id)) { %>
```

Keep the action div and the closing EJS tag as they are.

`user` must exist, `foundListing.owner` must exist, and the owner's ID must equal the signed-in user's ID. We use `equals()` because MongoDB IDs are objects and the session may contain the ID as a string.

### Optional: add a badge

Display a Your listing label when the user is the owner.

<details>
<summary><strong>💡 Suggested badge</strong></summary>

<p><strong>views/listings/show.ejs – after the owner information</strong></p>
<pre><code class="language-html">&lt;% if (user &amp;&amp; foundListing.owner &amp;&amp; foundListing.owner._id.equals(user._id)) { %&gt;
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
