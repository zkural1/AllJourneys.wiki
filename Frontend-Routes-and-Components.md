## Frontend Routes and Components
* Root
    * App
        * `Navbar`
        * [Main Component]
        * `Footer`

***

The following routes will be defined in the `App` Component and will be rendered as the `[Main Component]` seen above.

* `/`
    * `Homepage`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/parks/park_name`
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
    * `ReviewIndex`
        * `ReviewItem`
* `/my/profile/edit`
    * `ProfileForm`
* `/my/reviews/:id/edit`
    * `ReviewForm`