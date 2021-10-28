## Frontend Routes and Components
* Root
    * App
        * `Navbar`
        * [Main Component]
        * `Footer`

***

The following routes will be defined in the `App` Component and will be rendered as the `[Main Component]` seen above.

## If Not Logged In:
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`

## If Logged In:
* `/my/profile/edit`
    * `ProfileForm`
* `/my/reviews/:id/edit`
    * `ReviewForm`

## Either Logged In or Logged Out:
* `/`
    * `Homepage`
* `/parks/:parkName`
    * `ParkComponent`
    * `TrailIndex`
        * `TrailIndexItem`
* `/trail/:trailName`
    * `Trail Component`
        * `ReviewForm`
        * `ReviewFeed`
            * `ReviewItem`
* `/members/:id`
    * `ProfileComponent`
* `/members/:id/reviews`
    * `ReviewFeed`
        * `ReviewItem`