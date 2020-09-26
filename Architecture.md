We will use the MVVM (Model, View, View-Model) Architecture.

# Models:
* Movie: id, name, description, image
* User: id, username, email, passwordhash, salt
* Category: id, name

# Views and View-Models:
* Matching: where you match with movies and allow category filter  
  * The Moviecards will be done with [SwipeCardView](https://github.com/markolazic88/SwipeCardView) from @Markolazic88
* choose Friend: where you choose the other user to match with
* Matches: where you will see your matches with the other user and allow to change the other user
* Login: duh

## Menu
* Matching
* choose Friend/Matches