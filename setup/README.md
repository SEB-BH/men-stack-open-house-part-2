<h1>
  <span class="headline">Open House II — Data Relationships</span>
  <span class="subhead">Setup</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to verify that the Part I application is ready for data relationships.


Open the **same Open House application** from Part I. Do not clone the auth template again.

If you did not complete Part I, clone the completed Part I solution code which is linked on the [main page](../README.md). Follow the instructions in the template's README for setup. Use your own `.env` values and install dependencies.

<!-- Instructor: insert a link to the completed Part I solution repository here. -->

### Start your application

```bash
nodemon server.js
```

Open [http://localhost:3000](http://localhost:3000).

## Check your application

- [ ] I can sign up, sign in and sign out.
- [ ] I can browse listings and view one listing.
- [ ] I can create, update and delete listings when signed in.
- [ ] I cannot open New or Edit when signed out.
- [ ] I have a Listing model and a User model in the same database.
- [ ] I have `views/error.ejs`.
- [ ] My listing routes are above the `/*splat` route.

Keep your existing styles. The optional logo, favicon, gradient and spinner are not required.

> Our Part I checkpoint protects routes, but every signed-in user can still edit any listing. We will fix that first.
