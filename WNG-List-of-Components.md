## Table of content

1. [AbstractRestaurantInfo](#AbstractRestaurantInfo)
1. [BookingCalendar](#BookingCalendar)
1. [BookingDate](#BookingDate)
1. [BookingHeader](#BookingHeader)
1. [BookingHeaderWithInfo](#BookingHeaderWithInfo)
1. [BookigHour](#BookingHour)
1. [BookingOffer](#BookingOffer)
1. [BookingPax](#BookingPax)
1. [BookingService](#BookingService)
1. [BookingWidget](#BookingWidget)
1. [BookingWidgetCalendar](#BookingWidgetCalendar)
1. [BookingWidgetHour](#BookingWidgetHour)
1. [BookingWidgetOffer](#BookingWidgetOffer)
1. [BookingWidgetPax](#BookingWidgetPax)
1. [BookingWidgetStepper](#BookingWidgetStepper)
1. [DHP](#DHP)
1. [Footer](#Footer)
1. [GoogleMap](#GoogleMap)
1. [GoogleMapInfoWindow](#GoogleMapInfoWindow)
1. [HeaderNoSearch](#HeaderNoSearch)
1. [HeaderWithSearch](#HeaderWithSearch)
1. [RestaurantInfoPanel](#RestaurantInfoPanel)
1. [SearchComponent](#SearchComponent)
1. [SearchPagination](#SearchPagination)
1. [SearchResultItem](#SearchResultItem)
1. [SearchResultList](#SearchResultList)
1. [SidebarLoggedIn](#SidebarLoggedIn)
1. [SidebarNotLoggedIn](#SidebarNotLoggedIn)
1. [BookingItem](#BookingItem)
1. [BookingList](#BookingList)
1. [FavoritesList](#FavoritesList)
1. [FavoriteItem](#FavoriteItem)
1. [UserSpaceReviewList](#UserSpaceReviewList)
1. [UserSpaceReviewItem](#UserSpaceReviewItem)

## AbstractRestaurantInfo

### List of actions

* getAveragePrice()
* getCuisine()
* getNumberOfReviews()
* getOffer()
* getRating()
* getRestaurantAddress()
* getRestaurantName()
* hasAcceptsYumsTag()
* hasCuisineTag()
* hasInsiderTag()
* hasMichelinBibGourmandTag()
* hasMichelinOneStarTag()
* hasMichelinPlateTag()
* hasMichelinThreeStarTag()
* hasMichelinTwoStarTag()
* hasOffer()
* hasRating()
* hasReview()
* hasYumsX2Tag()

## BookingCalendar

### Image

![Booking Calendar](images/BookingCalendar.png)

### List of actions

* selectDate(yyyy-mm-dd)
* selectFirstAvailableDate()

## BookingDate

### Image

![Booking Date](images/BookingDate.png)

### Wireframe

[BookingDatewireframe](https://wireframe.cc/13pEUe)

### List of actions

* getSelectedDate()
* selectFirstAvailableDate()
* selectDayFromToday(n)

## BookingHeader

### Image

![Booking Header](images/BookingHeader.png)

### List of actions

* getRestaurantName()

## BookingHeaderWithInfo

Inhertis from [BookingHeader](#BookingHeader)

### Image

![Booking Header With Info](images/BookingHeaderWithInfo.png)

### Wireframe

### List of actions

* getDate()
* getHour()
* getOffer()
* getPax()

## BookingHour

### Image

Example 1:  
![Example 1](images/BookingHour.png)

Example 2:  
![Example 1](images/BookingHour2.png)

### Wireframe

[BookingHour wireframe](https://wireframe.cc/VJ6kyd)

### List of actions

* getSelectedHour()
* selectFirstAvailableHour()
* selectHour(hour)

## BookingOffer

### Image

![Booking Offer](images/BookingOffer.png)

### Wireframe

[BookingOffer wireframe](https://wireframe.cc/02Qtfo)

### List of actions

* getSelectedOffer()
* selectNoSpecialOffer()
* selectOffer(n)

## BookingPax

### Image

![Booking Pax](images/BookingPax.png)

### Wireframe

[BookingPax wireframe](https://wireframe.cc/PquspT)

### List of actions

* getSelectedPax()
* selectPax(n)

## BookingService

### Image

![Booking Service](images/BookingService.png)

### Wireframe

[BookingService wireframe](https://wireframe.cc/oC6qUj)

### List of actions

* getSelectedService()
* selectFirstAvailableService()
* selectService(n)

## BookingWidget

### List of actions

* selectFirstAvailableDate()
* selectDateFromToday(daysFromToday)
* selectSpecificDay(dayOfWeek)
* selectFirstAvailableHour()
* selectFirstAvailableBreakfastSlot()
* selectFirstAvailableLunchSlot()
* selectFirstAvailableDinnerSlot()
* isServiceEnabled(services)
* selectHour(hour)
* selectPax(pax)
* selectOffer(index)
* selectNoSpecialOffer()
* selectFirstAvailableDiscountOffer()
* selectFirstAvailableMenuOffer()
* getSelectedMenu()
* hasOfferMenu()
* hasOfferDiscount(discountRate)
* hasNoSpecialOffer()
* book()
* goToDateStep()
* goToHourStep()
* goToPaxStep()
* goToOfferStep()
* getSelectedHour()
* getSelectedDate()
* getSelectedPax()

## BookingWidgetCalendar

### Image

![Booking Widget Calendar](images/BookingWidgetCalendar.png)

### List of actions

* selectFirstAvailableDay()
* selectDate(stringDate)
* selectDateFromToday(daysFromToday)
* selectSpecificDate(day)

## BookingWidgetHour

### Image

![Booking Widget Hour](images/BookingWidgetHour.png)

### List of actions

* selectFirstAvailableHour()
* selectFirstAvailableBreakfastSlot()
* selectFirstAvailableLunchSlot()
* selectFirstAvailableDinnerSlot()
* isServiceEnabled(service)
* selectHour(hour)

## BookingWidgetOffer

### Image

![Booking Widget Offer](images/BookingWidgetOffer.png)

### List of actions

* selectOffer(index)
* selectNoSpecialOffer()
* hasNoSpecialOffer()
* getSelectedOffer()
* selectFirstDiscountOffer()
* hasOfferDiscount(discountRate)
* selectFirstMenuOffer()
* getSelectedMenu()
* hasOfferMenu()

## BookingWidgetPax

### Image

![Booking Widget Pax](images/BookingWidgetStepper.png)

### List of actions

* selectPax(pax)
* goToDateStep()
* goToHourStep()
* goToPaxStep()
* goToOfferStep()
* getSelectedHour()
* getSelectedDate()
* getSelectedPax()

## DHP

### Image

![DHP](images/DHP.png)

### Wireframe

[DHP wireframe](https://wireframe.cc/qi4SzS)

### List of navigations

Redirect to "TheFork - Restaurants list. ([SearchResultItem](https://m.lafourchette.com/search/?cityId=415144&date=2020-04-16&hour=1230&partySize=3))

### List of actions

* closeDhpMenu()
* getSelectedDate()
* getSelectedHour()
* getSelectedPax()
* openDateMenu()
* openHourMenu()
* openPaxMenu()
* selectDate(date)
* selectHour(time)
* selectPax(pax)

## Footer

### Image

![Footer](images/Footer.png)

### Wireframe

[Footer wireframe](https://wireframe.cc/Geaucu)

### List of navigations

* Redirect to "TheFork - Restaurants bookings" download page on App Store.
* Redirect to "TheFork - Restaurants bookings" download page on Play Store.
* Redirect to About page (<https://about.thefork.com).>
* Redirect to Contact page (<https://thefork.com/contact).>
* Redirect to TheFork Manager referral page (<https://www.theforkmanager.com/b2c-referral?cc=b2c-referral).>
* Redirect to FAQ page (<https://support.lafourchette.com/).>
* Redirect to Careers page (<https://careers.thefork.com/global/en).>
* Redirect to Loyalty Program page (<https://thefork.com/yums).>
* Redirect to Terms of Use and Privacy Policy page (<https://thefork.com/legal).>
* Redirect to Cookie policy page (<https://thefork.com/cookie-policy).>
* Redirect to Cookie consent page (<https://info.evidon.com/pub_info/17012?v=1&nt=0&nw=true)>
* Redirect to MICHELIN Guide Partnership page(<https://guide.michelin.com/).>

### List of actions

## GoogleMap

### Image

![Google Map](images/SearchMap.png)

### Wireframe

[GoogleMap Wireframe](https://wireframe.cc/CW3u3p)

### List of actions

* getNumberOfPins()
* getOffer(n)
* getRating(n)
* hasOffer(n)
* getPin(n)

## GoogleMapInfoWindow

### Image

![Google Map Info Window](images/SearchMapInfoWindow.png)

### Wireframe

[GoogleMapInfoWindow wireframe](https://wireframe.cc/OVxSRJ)

### List of navigations

* Restaurant Page (example: <https://www.thefork.com/restaurant/chez-viviane-r423501)>

### List of actions

* getAveragePrice()
* getCuisine()
* getNumberOfReviews()
* getOffer()
* getRating()
* getRestaurantName()
* hasOffer()
* openRestaurantPage()

## HeaderNoSearch

### Image

![Header No Search](images/HeaderNoSearch.png)

### Wireframe

[HeaderNoSearch wireframe](https://wireframe.cc/qoQWd7)

### List of actions

* getUsername()
* getYums()
* openSidebarLoggedIn()
* openSidebarNotLoggedIn()

## HeaderWithSearch

Inherits from [HeaderNoSearch](#HeaderNoSearch)

### Image

![Header With Search](images/HeaderWithSearch.png)

### Wireframe

[HeaderWithSearch wireframe](https://wireframe.cc/qoQWd7)

### List of navigations

* HomePage (www.thefork.com)

### List of actions

* getSearchComponent()
* goToHomePage()
* search(what, where)

## RestaurantInfoPanel

Inherits from [AbstractRestaurantInfo](#AbstractRestaurantInfo)

### Image

![Restaurant Info Panel](images/RestaurantInfoPanel.png)

### List of actions

* book()
* getSelectedHour()
* modifyBooking()
* selectFirstAvailableHour()
* selectHour()

## SearchComponent

### Image

Example 1:  
![Example 1](images/SearchComponent.png)

Example 2:  
![Example 2](images/SearchComponent2.png)

### Wireframe

[SearchComponent wireFrame](https://wireframe.cc/t4zic7)

### List of actions

* enterWhat(what)
* enterWhere(where)
* launchSearch()
* openRestaurantPageFromAutocomplete(restaurantName)
* search(what, where)
* selectAllRestaurants()
* selectFromAutocomplete(keyword)
* selectNearMe()

## SearchPagination

### Image

![Search Pagination](images/SearchPagination.png)

### Wireframe

[SearchPagination wireframe](https://wireframe.cc/2TIRDC)

### List of navigations

Reloads the same Search Page

### List of actions

* getCurrentPage()
* nextPage()
* previousPage()

## SearchResultItem

Inherits from [AbstractRestaurantInfo](#AbstractRestaurantInfo)

### Image

![Search Result Item](images/SearchResultItem.png)

### Wireframe

[SearchResultItem wireframe](https://wireframe.cc/LcnMSw)

### List of navigations

* Restaurant Page (example: <https://www.thefork.com/restaurant/salento-montmartre-r347725>)
* Restaurant Page with the Booking Flow 1 modal

### List of actions

* bookTimeslot(n)
* getTimeslotHour(n)
* getTimeslotOffer(n)
* hasInsiderPicture()
* hasPicture()
* hasTimeslotOffer()
* openRestaurantPage()

## SearchResultList

### Image

![Search Result List](images/SearchResultList.png)

### Wireframe

[SearchResultList wireframe](https://wireframe.cc/geCNgK)

### List of actions

* getNumberOfItems()
* getResult(n)

## SidebarLoggedIn

### Image

![Sidebar Logged In](images/SidebarLoggedIn.png)

### Wireframe

[SidebarLoggedIn wireFrame](https://wireframe.cc/aCaJuQ)

### List of actions

* closeSidebar()
* getUserName()
* getYums()
* logOut()
* openMyFavorites()
* openMyLoyaltySpacePage()
* openMyPersonalInformation()
* openMyReservations()

## SidebarNotLoggedIn

### Image

![Sidebar Not Logged In](images/SidebarNotLoggedIn.png)

### Wireframe

* [SidebarNotLoggedIn1 wireFrame](https://wireframe.cc/rjpUQ1)
* [SidebarNotLoggedIn2 wireFrame](https://wireframe.cc/reAe4r)

### List of actions

* clickLoginButtonSuccessfull()
* clickLoginButtonUnsuccessfull()
* closeSidebar()
* continueToPasswordScreen()
* continueToTheAccountCreationScreen()
* enterEmail(email)
* enterFirstName(firstName)
* enterLastName(lastName)
* enterPassword(password)
* enterPhoneNumber(phoneNumber)
* forgotPassword()
* goBackToEmailScreen()
* login(email, password)
* registerAccount()
* selectCountryCode(countryCode)
* connectWithFacebook()

## BookingItem

### Image

![Booking Item](images/BookingItem.png)

### Wireframe

* [BookingItem wireFrame](https://wireframe.cc/fgw9bM)

### List of actions

* getBookingStatus()
* getOffer()
* getRestaurantAddress()
* getRestaurantName()
* canBeCanceled()

## BookingList

### Image

![Booking List](images/BookingList.png)

### Wireframe

* [BookingList wireFrame](https://wireframe.cc/aVT3NU)

### List of actions

* getBooking()
* getNumberOfBooking()
* getLastPendingBooking()

## FavoritesList

### Image

![FavoritesList](images/FavoritesList.png)

### Wireframe

* [FavoritesList wireFrame](https://wireframe.cc/aVT3NU)

### List of actions

* getFavoriteRestaurant(int index)
* getFavoriteRestaurant(String restaurantName)
* getNumberOfFavorites()

## FavoriteItem

### Image

![FavoriteItem](images/FavoriteItem.png)

### Wireframe

* [FavoriteItem wireFrame](https://wireframe.cc/aVT3NU)

### List of actions

* getRestaurantName()
* getRestaurantAddress()
* getRestaurantCuisine()
* hasCuisine()
* getRestaurantRating()
* hasRating()
* getRestaurantCommentsCount()
* hasComments()
* getRestaurantAveragePrice()
* hasBookButton()
* getRestaurantOffer()
* hasOffer()

## UserSpaceReviewList

### Image

![UserSpaceReviewList](images/MyReviewPage.png)

### Wireframe

* [UserSpaceReviewList wireFrame](https://wireframe.cc/aVT3NU)

### List of actions

* getReviewItem(index)
* getReviewItem(restaurantName)
* getNumberOfReviews()

## UserSpaceReviewItem

### Image

![UserSpaceReviewItem](images/MyReviewItem.png)

### Wireframe

* [UserSpaceReviewItem wireFrame](https://wireframe.cc/aVT3NU)

### List of actions

* getRestaurantName()
* getRestaurantAddress()
* hasReviewPoints()
* hasReviewComments()
* getBookingDate()
* hasBookingDate()
* getBookingHour()
* hasBookingHour()
* getPax()
* hasBookingPax()