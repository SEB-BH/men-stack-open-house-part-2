<h1>
  <span class="headline">Open House II — Data Relationships</span>
  <span class="subhead">Formatting Currency</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to display consistent BHD prices in the views.


## 1. Display a readable price

We store price as a Number so we can sort, compare, or calculate with it. Format it only when displaying it.

Try this in the console:

```javascript
const formatter = new Intl.NumberFormat('en-BH', {
    style: 'currency',
    currency: 'BHD'
})

console.log(formatter.format(175000))
```

BHD uses three fractional digits by default. The exact spacing may vary by runtime.

## 2. Update the Index View

Replace only the price paragraph inside the listing card.

```html
<p class="price"><%= new Intl.NumberFormat('en-BH', { style: 'currency', currency: 'BHD' }).format(listing.price) %></p>
```

## 3. Update the Show View

Replace only the price paragraph on the Show page.

```html
<p class="price"><%= new Intl.NumberFormat('en-BH', { style: 'currency', currency: 'BHD' }).format(foundListing.price) %></p>
```

Keep the value in the Edit number input unformatted.

## 🎓 You Do: Check both prices

<!-- Screenshot: 13-formatted-currency.png — Index and Show prices with thousands separators and three decimal places. -->

- Create a listing with a price containing three decimal places.
- Check Index and Show.
- Check Compass. Price should still be a Number.
- Edit the listing and confirm the number input still accepts the value.

Commit the final version of Open House.
