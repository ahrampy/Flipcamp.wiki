## Component Structure
* `Root`
  * `App`
    * `Navbar`
    * (Main Component)
    * `Footer`

## Main Components
* `/`
  * `Splash` (Search, SiteIndex, Map)
* `/signin`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/sites/new`
  * `SiteForm`
* `/sites/:id/edit`
  * `SiteForm`
* `/sites/:id` (Info, Reviews, Bookings, Map)
  * `SiteShow`
* `/bookings`
  * `BookingsIndex` (for Current User)