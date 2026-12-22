<h1>
  <span class="headline">Open House II — Data Relationships</span>
  <span class="subhead">Favorites</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to add and remove a listing from favorites.

## 1. Update our ERD

Think about how favorites work:

- A user can favorite many listings.
- A listing can be favorited by many users.

This is a **many-to-many relationship**.

![ERD showing ownership and many-to-many favorites](../assets/erd-favorites.png)

We now have two separate relationships between our User and Listing models:

| Field | Stores |
| --- | --- |
| `owner` | One User ID |
| `favoritedByUsers` | An array of User IDs |

We only need to store the favorites relationship in one model. This avoids having to update two documents every time a user favorites a listing.

## 2. Update the Listing model

Inside our listing schema, add the following field:

```javascript
favoritedByUsers: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
}]
```

Notice how similar this is to our `owner` field. The main difference is that we are using square brackets to create an **array of references**.

Each time a user favorites a listing, we will add their ID to this array.

Mongoose creates an empty array by default.

## 3. Create an Add to Favorites button

Let's start by building the interface.  We want to **display how many total users have favorited the listing** and we want a button which will make a **POST** request.  Since `<a>` tags only make GET requests, we'll have to make a form with just a button in it, simliar to delete.

In `views/listings/show.ejs`, after the owner actions, add:

```html
<p>0 favorites</p>

<% if (user) { %>
    <form action="" method="POST">
        <button type="submit">Add to Favorites</button>
    </form>
<% } else { %>
    <p><a href="/auth/signin">Sign in</a> to favorite this listing.</p>
<% } %>
```

This button does not render a new page, so we only need one route and one controller function - that controller function will need to push the signed-in users's id into the favorites array of the specific listing.  We will get the user's id from the session middleware, but we also need the listing ID in our form's action so that our server knows **which listing** the user wants to favorite.  That means our route's path will look something like this:

```js
/listings/:listingId/favorites
```

Let's add this path to our `action` and create a matching route and controller function!

```js
<form action="/listings/<%= listing._id %>/favorites" method="POST">
```


## 4. Connect the button to a controller

In our listings controller, create a new function:

```javascript
const favorite = (req, res) => {
    res.send('Favorite controller is working!')
}
```

For now, we are not going to interact with our database. We simply want to make sure clicking our button calls the correct controller function.

Add `favorite` to the existing exports object.

### Create the route

In `server.js`, above the splat, add:

```javascript
app.post('/listings/:listingId/favorites', isSignedIn, listingsCtrl.favorite)
```

We use the `isSignedIn` middleware because only signed-in users should be able to favorite listings.

### Check your work

Return to a listing's Show page and click **Add to Favorites**.

You should see:

> Favorite controller is working!

We have successfully connected our form, route and controller.

## 5. Identify the listing and the user

Before we can update our database, we need to answer two questions:

1. Which listing is being favorited?
2. Which user is favoriting it?

Luckily, we already have access to both IDs!

Update our controller:

```javascript
const favorite = (req, res) => {
    console.log(req.params.listingId)
    console.log(req.session.user._id)

    res.send('Favorite controller is working!')
}
```

Click **Add to Favorites** again and check your terminal.

You should see two IDs.

| Code | What it gives us |
| --- | --- |
| `req.params.listingId` | The listing we need to update |
| `req.session.user._id` | The user we need to add to the favorites array |

Notice that we don't need to send the User ID through the form. Our server already knows who is signed in.

> 💡 Getting the User ID from the session also prevents someone from changing another user's favorites by submitting a different User ID.

## 6. Update the database

We now have everything we need to update the listing.

### Introducing `$addToSet`

In JavaScript, we can use `.push()` to add an item to an array.

MongoDB has an update operator called `addToSet` that also adds an item to an array, but with one important difference: it only adds the item if it is not already present.

Why is this useful?

We don't want the same user to favorite a listing multiple times and increase its favorites count.

Replace our temporary controller with:

```javascript
const favorite = async (req, res) => {
    const foundListing = await Listing.findById(req.params.listingId)

    if (!foundListing) {
        return res.render('error.ejs', { message: 'Listing not found.' })
    }

    foundListing.favoritedByUsers.addToSet(req.session.user._id)

    await foundListing.save()

    res.redirect(`/listings/${req.params.listingId}`)
}
```

Let's break down what happens:

1. Find the listing using its ID.
2. Add the signed-in user's ID to its `favoritedByUsers` array.
3. Display an error if the listing doesn't exist.
4. Redirect the user back to the Show page.

Redirecting allows the Show controller to retrieve the updated listing, so our favorites count will reflect the change.

<!-- Instructor: Pause here to demonstrate how the array changes in Compass and why clicking the button twice does not create a duplicate ID. -->

We can now successfully favorite a listing!

## 7. Create a Remove from Favorites button

We need a way for users to change their minds.

Below our Add to Favorites form, inside the same signed-in user condition, add a second form:

```html
<form action="/listings/<%= listing._id %>/favorites?_method=DELETE" method="POST">
    <button type="submit">Remove from Favorites</button>
</form>
```

Notice that we are using method override to send a DELETE request.

We are deleting the **favorite relationship**, not the listing itself.

For now, it is okay that both buttons appear at the same time. We will fix this later.

## 8. Connect the Remove from Favorites button

Let's repeat the same process we used for our first button.

In our listings controller, create a new function:

```javascript
const unfavorite = (req, res) => {
    res.send('Unfavorite controller is working!')
}
```

Add `unfavorite` to the existing exports object.

In `server.js`, add:

```javascript
app.delete('/listings/:listingId/favorites', isSignedIn, listingsCtrl.unfavorite)
```

### Check your work

Click **Remove from Favorites**.

You should see:

> Unfavorite controller is working!

## 9. Remove the user from the favorites array

### Introducing `pull`

MongoDB's `pull` operator removes matching items from an array.

| Operator | Purpose |
| --- | --- |
| `addToSet` | Add a value without creating duplicates |
| `pull` | Remove matching values |

Replace the temporary `unfavorite` controller:

```javascript
const unfavorite = async (req, res) => {
    const foundListing = await Listing.findById(req.params.listingId)

    if (!foundListing) {
        return res.render('error.ejs', { message: 'Listing not found.' })
    }

    foundListing.favoritedByUsers.pull(req.session.user._id)

    await foundListing.save()

    res.redirect(`/listings/${req.params.listingId}`)
}
```

Notice how similar our two controller functions are.

The main difference is the MongoDB operator we are using to update our array.

## **10. Determine if the user has favorited the listing**

Our feature works, but we have a small problem with our interface. Both buttons are always visible!

Ideally:

- If the user has favorited the listing, show **Remove from Favorites**.
- Otherwise, show **Add to Favorites**.

How can we determine which button to display?

We need to check whether the signed-in user's ID is already inside the listing's `favoritedByUsers` array.

Let's do this inside our existing `show` controller, after the missing-listing check.

Start by creating a boolean:

```js
let userHasFavorited = false
```

Next, if the user is signed in, use `.includes()` to check whether their ID is in the array:

```js
if (req.session.user) {
    userHasFavorited = foundListing.favoritedByUsers.includes(req.session.user._id)
}
```

Remember that `.includes()` returns a boolean:

- `true` if the user's ID is in the array.
- `false` if the user's ID is not in the array.

We store this result in `userHasFavorited` so that we can later use it to determine which button to display.

> 💡 Mongoose arrays support `.includes()` when comparing ObjectIds with their string equivalents.

### **Check your work**

Add a temporary console log below the `if` statement:

```js
console.log(userHasFavorited)
```

Favorite and unfavorite the listing. Confirm that the value changes between `true` and `false`.

## 11. Conditionally display the correct button

Now that our controller knows whether the user has favorited the listing, we need to share that information with our EJS view.  Let's also make our page reflect the actual number of favorites.

Update the render line in the `show` controller:

```javascript
res.render('listings/show.ejs', {
    listing: foundListing,
    userHasFavorited: userHasFavorited
})
```

Inside `views/listings/show.ejs`, replace our favorites section with:

```html
<p><%= listing.favoritedByUsers.length %> favorites</p>

<% if (user) { %>
    <% if (userHasFavorited) { %>
        <form action="/listings/<%= listing._id %>/favorites?_method=DELETE" method="POST">
            <button type="submit">Remove from Favorites</button>
        </form>
    <% } else { %>
        <form action="/listings/<%= listing._id %>/favorites" method="POST">
            <button type="submit">Add to Favorites</button>
        </form>
    <% } %>
<% } else { %>
    <p><a href="/auth/signin">Sign in</a> to favorite this listing.</p>
<% } %>
```

We are making two decisions:

1. Is the user signed in?
2. Has the user already favorited this listing?

We are also using `.length` to display how many User IDs are stored in the favorites array.

<!-- Screenshot: 06-favorite-button.png — Show page before favoriting. -->
<!-- Screenshot: 07-unfavorite-button.png — Show page after favoriting. -->

#### Check your work

Let's confirm that our many-to-many relationship works correctly.

- Sign in with one account and favorite a listing.
- Sign in with another account and favorite the same listing.
- Check that the favorites count is 2.
- Open MongoDB Compass and confirm that the array contains both User IDs.
- Remove the listing from your favorites using one account.
- Confirm that the other user's ID remains in the array.
- Sign out and confirm that the count is still visible, but the buttons are not.

Commit your work.