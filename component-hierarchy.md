# React Component Hierarchy
## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## NavBar
* NavBar
  * Components:
    * `SessionButtonsContainer` + `SessionButtons`
    * `SearchFormContainer` + `SearchForm`
    * State: `session`

**Note:** All other components are rendered in MainPage

## Home
* `HomeContainer` + `Home`
  * Route: `/#/`
  * Components:
    * `Search`

## Businesses
* `BusinessIndexContainer` + `BusinessIndex`
  * Route: `/#/businesses`
  * State: `businesses`
  * Components:
    * `BusinessIndexItem`
      * State: `business[:id]`

* `BusinessShowContainer` + `BusinessShow`
   * Route: `/#/businesses/:businessId`
   * State: `business[:id]`
   * Components:
     * `ReviewIndexContainer`


* `BusinessFormContainer` + `BusinessForm`
  * Route: `/#/businesses/new`
  * State: `business`

## Reviews
* `ReviewIndexContainer` + `ReviewIndex`
  * State: `users`, `reviews`
  * Components:
    * `ReviewIndexItem`
      State: `user`, `review`

* `ReviewFormContainer` + `ReviewForm`
  * Route: `/reviews/new`
  * State: `user[:id]`, `review`, `business[:id]`

## Search
* `SearchFormContainer` + `SearchForm`
   * State: `search`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.session`




