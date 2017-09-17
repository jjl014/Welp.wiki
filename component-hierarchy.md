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
* 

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
     * 


* `BusinessFormContainer` + `BusinessForm`

## Reviews
* `ReviewIndexContainer` + ReviewIndex`
  * State: `users`, `reviews`
  * Components:
    * `ReviewIndexItem`
      State: `user`, `review`

## Search
* `SearchFormContainer` + `SearchForm`
   * State: `search`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.session`




