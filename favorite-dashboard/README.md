<h1>
  <span class="headline">Open House II — Data Relationships</span>
  <span class="subhead">See Favorite Listings on the Dashboard</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to show the listings favorited by the current user.


Favorites should help users find properties they want to see again.

<!-- Screenshot: 09-favorites-dashboard.png — Dashboard showing clickable favorite property addresses for one signed-in user. -->

## 1. Update the View

In `views/dashboard.ejs`, keep the Dashboard heading and replace the existing paragraph.

```html
<h2>Favorite Listings</h2>
<% if (favoriteListings.length === 0) { %>
    <p>No favorites yet.</p>
<% } %>
<ul>
    <% favoriteListings.forEach((listing) => { %>
        <li><a href="/listings/<%= listing._id %>"><%= listing.streetAddress %>, <%= listing.city %></a></li>
    <% }) %>
</ul>
```

## 2. Connect the Data

In `controllers/auth.js`, import the Listing model.

```javascript
const Listing = require('../models/listing')
```

Replace `showDashboard`:

```javascript
const showDashboard = async (req, res) => {
    const favoriteListings = await Listing.find({ favoritedByUsers: req.session.user._id })
    res.render('dashboard.ejs', { favoriteListings: favoriteListings })
}
```

When we query an array field with a value, MongoDB can find documents whose array contains that value. Our existing Dashboard route already uses `isSignedIn`, so we do not need a new route.

#### Check your work

Favorite two listings. Open Dashboard and click one of the links. Unfavorite it and return to Dashboard. It should disappear from your favorites list, not from the listings collection.

Commit your work.
