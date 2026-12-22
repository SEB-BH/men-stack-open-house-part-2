<h1>
  <span class="headline">Open House II — Data Relationships</span>
  <span class="subhead">Favorites</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to add and remove a listing from favorites.


## 1. Update our ERD

A user can favorite many listings. A listing can be favorited by many users. This is a **many-to-many relationship**.

![ERD showing ownership and many-to-many favorites](../assets/erd-favorites.png)

Our owner is one User ID. Favorites will be an array of User IDs. The two relationships are separate.

In SQL, a common solution is a join table with a User ID and a Listing ID. In MongoDB, we can store a small array of IDs on each Listing. We store one side of the relationship so we do not have to keep two copies in sync. For a large app where favorites can grow without a limit, a separate collection may be a better choice.

## 2. Add favorites to the Listing model

Add this field inside the listing schema. Remember the comma after owner.

```javascript
favoritedByUsers: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
}]
```

Mongoose creates an empty array by default. Each entry can reference a User.

## 3. Add favorite controls

<!-- Screenshot: 06-favorite-button.png — Show page before favoriting, with a count and Add to Favorites button. -->
<!-- Screenshot: 07-unfavorite-button.png — Same page after favoriting, with updated count and Remove from Favorites button. -->

### Update the View

In Show, after the owner actions, add a favorite count and the buttons. Do not refresh the page until the next steps are finished.

```html
<p><span class="badge"><%= foundListing.favoritedByUsers.length %> favorites</span></p>

<% if (user) { %>
    <% if (userHasFavorited) { %>
        <form action="/listings/<%= foundListing._id %>/favorites?_method=DELETE" method="POST">
            <button type="submit">Remove from Favorites</button>
        </form>
    <% } else { %>
        <form action="/listings/<%= foundListing._id %>/favorites" method="POST">
            <button type="submit">Add to Favorites</button>
        </form>
    <% } %>
<% } else { %>
    <p><a href="/auth/signin">Sign in</a> to favorite this listing.</p>
<% } %>
```

A guest sees the count and a Sign In link. A signed-in user sees a different button depending on the boolean `userHasFavorited`. The forms use the listing ID in the URL. The user ID will come from the session.

The badge class is optional. If you did not style it in Ownership, the count still displays as plain text.

### Connect the Data

Inside the existing `show` controller, after the missing-listing check:

- Start with `userHasFavorited` set to false.
- If the user is signed in, loop through the favorite IDs.
- Set it to true if an ID matches the user's session ID.

```javascript
let userHasFavorited = false

    if (req.session.user) {
        foundListing.favoritedByUsers.forEach((userId) => {
            if (userId.equals(req.session.user._id)) {
                userHasFavorited = true
            }
        })
    }
```

Replace the render line so the view receives the boolean:

```javascript
res.render('listings/show.ejs', { foundListing, userHasFavorited })
```

## 4. Add the Favorite action

### Connect it with a Controller

```javascript
const favorite = async (req, res) => {
    const foundListing = await Listing.findByIdAndUpdate(req.params.listingId, {
        $addToSet: { favoritedByUsers: req.session.user._id }
    })
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    res.redirect(`/listings/${req.params.listingId}`)
}
```

`$addToSet` adds the ID to the array only if it is not already there. This prevents duplicates. The ID comes from the session.

### Export and add the route

Add `favorite` to the existing exports object. Then add this route in `server.js`, above the splat.

```javascript
app.post('/listings/:listingId/favorites', isSignedIn, listingsCtrl.favorite)
```

## 5. Add the Unfavorite action

### Connect it with a Controller

```javascript
const unfavorite = async (req, res) => {
    const foundListing = await Listing.findByIdAndUpdate(req.params.listingId, {
        $pull: { favoritedByUsers: req.session.user._id }
    })
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    res.redirect(`/listings/${req.params.listingId}`)
}
```

`$pull` removes the matching User ID from the array. It does not delete the Listing or User.

### Export and add the route

Add `unfavorite` to the existing exports object. Then add:

```javascript
app.delete('/listings/:listingId/favorites', isSignedIn, listingsCtrl.unfavorite)
```

Both routes use `isSignedIn`. They can only change the favorite belonging to that signed-in user.

## 🎓 You Do: Test favorites

<!-- Screenshot: 08-favorite-ids.png — Compass showing favoritedByUsers with two distinct ObjectIds from two accounts. -->

- Sign in and add a listing to favorites. Check the count and button.
- Remove it. Check the count and button again.
- Favorite the same listing from two different accounts. Open Compass to see both IDs.
- Send the favorite POST again for the same account. The same ID should not appear twice.
- Sign out. The count remains visible but the buttons are replaced by Sign In.
