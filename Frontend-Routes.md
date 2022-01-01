## Organization for Frontend Components:
+ Root
    + App
      + `MainNav`
      + [Main Component]
      + `Footer`

---

The following routes will be defined in the `App` Component and will render the components as the [Main Component] above.

## If not logged in:
+ `/`
  + `Homepage`
    + `LoginHeader`
+ `login`
  + `LoginForm`
+ `signup`
  + `SignUpForm`

## Either:
+ `/parks/:parkName`
  + `Park Component`
  + `TrailIndex`
    + `TrailIndexItem`
      + `TrailName`
      + `Description`
      + `Photo`
+ `/trails/:trailName`
  + `Trail Component`
    + `Description`
    + `Photos`
    + `ReviewForm`
    + `ReviewIndex`
      + `ReviewIndexItem`
+ `/members/:id`
  + `Profile Component`
    + `Bio`
    + `Reviews`
    + `Photos`
+ `/members/:id/reviews`
  + `ReviewIndex`

## If logged in:
+ `/my/profile/edit`
  + `ProfileForm`

## Modals:
+ Edit review
+ Delete review
