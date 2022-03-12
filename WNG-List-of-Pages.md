## Table of Contents

1. [AbstractBookingModal](#AbstractBookingModal)
1. [AbstractSideBarPage](#AbstractSideBarPage)
1. [BookingCanceledPage](#BookingCanceledPage)
1. [BookingConfirmationModal](#BookingConfirmationModal)
1. [BookingCreditCardModal](#BookingCreditCardModal)
1. [BookingCustomerInfoModal](#BookingCustomerInfoModal)
1. [BookingDetailsModal](#BookingDetailsModal)
1. [BookingEmailModal](#BookingEmailModal)
1. [BookingModificationModal](#BookingModificationModal)   
1. [BookingPasswordModal](#BookingPasswordModal)
1. [BookingResetPasswordInfoModal](#BookingResetPasswordInfoModal)
1. [CancelBookingPage](#BookingCanceledPage)
1. [CardinalModal](#CardinalModal)
1. [CloseAccountModal](#CloseAccountModal)
1. [HomePage](#HomePage)
1. [HybridPage](#HybridPage)
1. [MenuPage](#MenuPage)
1. [MyFavoritesPage](#MyFavoritesPage) 
1. [MyLoyaltySpacePage](#MyLoyaltySpacePage)   
1. [MyProfilePage](#MyProfilePage)
1. [MyReservationsPage](#MyReservationsPage)
1. [MyReviewsPage](#MyReviewsPage)
1. [ResetPasswordModal](#ResetPasswordModal)
1. [RestaurantPage](#RestaurantPage)
1. [SearchPage](#SearchPage)
1. [FaceebookLoginPage](#FacebookLoginPage)



## AbstractBookingModal

### List of actions

* closeModal()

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

## AbstractSideBarPage

### List of actions

* closeSidebarPage()

## BookingCanceledPage

### Wireframe

### Screen

![Booking Canceled Page](images/BookingCanceledPage.png)

### List of actions

* bookAnotherRestaurant()
* bookSameRestaurant()

## BookingConfirmationModal

Inherits from [AbstractBookingModal](#AbstractBookingModal)

* confirmBookingWith3dsCode

### Wireframe

### Screen

![Booking Confirmation Modal](images/BookingConfirmationModal.png)

### List of actions

* cancelBooking()
* getDirections()
* hasEarnedYums()
* header()
* hasOffer()
* hasEarnedYums()
* isBookingConfirmed()
* isBookingAwaitingConfirmation()

## BookingCreditCardModal

Inherits from [AbstractBookingModal](#AbstractBookingModal)

### Wireframe

### Screen

![Booking Credit Card Modal](images/BookingCreditCardModal.png)

### List of actions

* confirmBooking()
* confirmBookingWith3dsCode()
* enterCardholderName(name)
* enterCardNumber(cardNumber)
* enterExpirationDate(expirationDate)
* enterSecurityCode(securityCode)
* header()
* hasCreditCardModal()

## BookingCustomerInfoModal

Inherits from [AbstractBookingModal](#AbstractBookingModal)

### Wireframe

[BookingCustomerInfoModal wireframe](https://wireframe.cc/Ly3zn9)

### Screen

![Booking Customer Info Modal](images/customer-info-modal.png)
![Booking Customer Info Modal](images/customer-info-modal-2.png)

### List of actions

* applyPromoCode()
* changeAccount()
* changeInformationLoggedInUser()
* changeInformationNotLoggedInUser()
* checkReceiveOffers()
* checkReceiveOffersOptOut()  
* confirmBooking()
* continueToCreditCardAuthorization()
* enterFirstName(firstName)
* enterLastName(lastName)
* enterPhoneNumber(phoneNumber)
* enterPromoCode(promoCode)
* enterSpecialRequest(specialRequest)
* enterCustomField()  
* getEmail()
* header()
* getNumberOfYumsEarned()
* getUsername()
* hasYumsX2Tag()
* hasEarnYumsMessage()
* hasCustomField()  
* isCreditCardRequired()
* isUserInfoDisplayed()
* isOptOutCheckboxDisplayed()
* selectCountryCode(countryCode)
* uncheckReceiveOffers()
* connectWithFacebook()

## BookingDetailsModal

* hasOfferDiscount(discountRate)

Inherits from [AbstractBookingModal](#AbstractBookingModal)

### URL example

<https://www.thefork.com/restaurant/meilleur-coco-thai-r612273#booking=&hour=20%3A30&partySize=10&date=2020-06-01>

### Wireframe

[BookingDetailsModal wireframe](https://wireframe.cc/vpgXRl)

### Screen

![Booking Details Modal](images/modifyBooking.png)

### Components

* [BookingDate](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#BookingDate)
* [BookingHeader](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#BookingHeader)
* [BookingHour](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#BookingHour)
* [BookingOffer](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#BookingOffer)
* [BookingPax](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#BookingPax)
* [BookingService](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#BookingService)

### List of actions

* hasOfferMenu()
* header()
* continueModifyBooking()  
* getSelectedDate()
* getSelectedHour()
* getSelectedOffer()
* getSelectedPax()
* getSelectedService()
* hasOfferMenu(name)  
* hasOfferMenu()  
* hasNoSpecialOffer()  
* hasBookingModificationTitle
* hasOfferDiscount() 
* isServiceEnabled(service)  
* selectDayFromToday(daysFromToday)
* selectFirstAvailableDate()
* selectFirstAvailableHour()
* selectFirstAvailableOffer()
* selectFirstAvailableService()
* selectHour(Hour)
* selectMenu()
* selectPax(pax)
* selectService(index)

## BookingEmailModal

Inherits from [AbstractBookingModal](#AbstractBookingModal)

### Wireframe

[BookingEmailModal wireframe](https://wireframe.cc/dNyFeL)

### Screen

![Booking Email Modal](images/BookingEmailModal.png)

### List of actions

* continueBooking()
* enterEmail(email)
* header()

## BookingModificationModal

Inherits from [AbstractBookingModal](#AbstractBookingModal)

### Screen

![Booking Password Modal](images/modifyBooking.png)

### List of actions

* modifyMyReservation()

## BookingPasswordModal

Inherits from [AbstractBookingModal](#AbstractBookingModal)

### Screen

![Booking Password Modal](images/BookingPasswordModal.png)

### List of actions

* continueToBookingCustomerInfo()
* enterPassword(password)
* forgotPassword()
* header()

## BookingResetPasswordInfoModal

Inherits from [AbstractBookingModal](#AbstractBookingModal)

### Screen

![Booking Reset Password Modal](images/BookingResetPasswordInfoModal.png)

### List of actions

* isBookingResetPasswordMsgDisplayed()
* header()

## CancelBookingPage

### Screen

![Cancel Booking Page](images/CancelBookingPage.png)

### List of actions

* no()
* yes()

## CardinalModal

### Screen

![Cardinal Modal](images/CardinalModal.png)

### List of actions

* enter3dsCode(code3ds)
* submit()

## CloseAccountModal

### Wireframe

[CloseAccountModal Wireframe](https://wireframe.cc/osDh9r)

### Screen

![Close Account Modal](images/CloseAccountModal.png)

### List of actions

* isAlertVisible()
* isConfirmCloseAccountButtonEnabled()
* confirmCloseAccountSuccessful(password)
* confirmCloseAccountFailed(password)

## HomePage

### URL Example

<https://www.thefork.com/>

### Wireframe

[HomePage Wireframe](https://wireframe.cc/rKNFEF)

### Screen

![Home Page](images/HomePage.png)

### Components

* [Footer](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#Footer)
* [HeaderNoSearch](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#HeaderNoSearch)
* [SearchComponent](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#SearchComponent)

### List of actions

* enterWhat(what)
* enterWhere(where)
* header()
* footer()
* isTextPresentInAutoCompleteResult()  
* launchSearch()
* login(email, password)
* openRestaurantPageFromAutocomplete(name)
* search(what, where)
* selectFromAutocomplete(string)
* selectSearchAllRestaurants()
* selectSearchNearMe()

## HybridPage

### URL Example

<https://www.lafourchette.com/search/?restaurantId=405>

### Screen

![Hybrid Page](images/HybridPage.png)

### Components

* [Footer](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#Footer)
* [HeaderWithSearch](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#HeaderWithSearch)
* [DHP](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#DHP)
* [SearchResultList](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#SearchResultList)

### List Of actions

* book()
* enterDayHourPax(day, hour, pax)
* dhp()
* footer()
* header()
* getRestaurantName()
* searchResultList()
* getSelectedHour()
* modifyBooking()
* selectFirstAvailableHour()
* selectHour(hour)

# MenuPage

### URL Example

<https://www.thefork.com/restaurant/test-restaurant-preset-menu-r675475/menu>

### Screen

![Menu Page](images/MenuPage.png)

### List Of actions

* isAlaCartePresent()
* isBookButtonPresent()
* isDrinksSectionPresent()
* isListAlaCartePresent()

## MyFavoritesPage

### URL Example

<https://www.thefork.com>

### Wireframe

[MyFavoritesPage Wireframe](https://wireframe.cc/beDWJE)

### Screen

![MyFavorites Page](images/MyFavoritesPage.png)

### Components

* [FavoriteItem](https://github.com/lafourchette/e2e-web-tests/wiki/WNG-List-of-Components#FavoriteItem)
* [FavoritesList](https://github.com/lafourchette/e2e-web-tests/wiki/WNG-List-of-Components#Favoriteslist)

### List of actions

* favoritesList()

## MyLoyaltySpacePage

### URL Example

<https://www.thefork.com>

### Screen

![MyLoyaltySpace Page](images/myLoyaltySpacePage.png)

### List of actions

* getYums()
* getPendingYums()

## MyProfilePage

### Screen

![My Profile Page](images/MyProfilePage.png)

### List of actions

* changePassword()
* checkEmailReceiveOffers()
* checkSMSReceiveOffers()
* closeAccount()
* closeMyProfilePage()
* enterBirthday(birthday)
* enterCurrentPassword(password)
* enterEmail(email)
* enterEmailPassword(password)
* enterFirstName(firstName)
* enterLastName(lastName)
* enterNewPassword(password)
* enterPhoneNumber(phoneNumber)
* selectCountryCode(countryCode)
* selectFemale()
* selectMale()
* uncheckEmailReceiveOffers()
* uncheckSMSReceiveOffers()
* updateProfile()
* getFirstName()
* getLastName()
* getPhoneNumber()

## MyReservationsPage

### URL Example

<https://www.thefork.com>

### Wireframe

[MyReservationsPage Wireframe](https://wireframe.cc/beDWJE)

### Screen

![MyReservations Page](images/ReservationsPage.png)

### Components

* [BookingItem](https://github.com/lafourchette/e2e-web-tests/wiki/WNG-List-of-Components#BookingItem)
* [BookingList](https://github.com/lafourchette/e2e-web-tests/wiki/WNG-List-of-Components#bookinglist)

### List of actions

* getBookingList()

## MyReviewsPage

### URL Example

<https://www.thefork.com>

### Wireframe

[MyReviewsPage Wireframe](https://wireframe.cc/beDWJE)

### Screen

![MyReviewsPage Page](images/MyReviewPage.png)

### Components

* [UserSpaceReviewList](https://github.com/lafourchette/e2e-web-tests/wiki/WNG-List-of-Components#UserSpaceReviewList)
* [UserSpaceReviewItem](https://github.com/lafourchette/e2e-web-tests/wiki/WNG-List-of-Components#UserSpaceReviewItem)

### List of actions

* reviewsList()

## ResetPasswordModal

### Screen

![MyReviewsPage Page](images/ResetPaasswordModal.png)

### List of actions

* enterPassword(password)
* updatePassword()

## RestaurantPage

### URL Example

<https://www.thefork.com/restaurant/ao-izakaya-r323811>

### Wireframe

[RestaurantPage Wireframe](https://wireframe.cc/Pz1E8z)

### Screen

![Restaurant Page](images/RestaurantPage.png)

### Components

* [Footer](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#Footer)
* [HeaderWithSearch](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#HeaderWithSearch)
* [RestaurantInfoPanel](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#RestaurantInfoPanel)
* [BookingWidget](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#BookingWidgetl)

### List of actions

* book()
* continueBookingNotLoggedIn()
* continueBookingLoggedIn()
* footer()
* header()
* hasNoSpecialOffer()
* hasOfferDiscount(discountRate)
* hasOfferMenu()
* isMichelinSectionPresent() 
* isMenuSectionPresent()
* isOffersSectionPresent()
* isReviewsSectionPresent()
* isInfoSectionPresent()
* isServiceEnabled(services)
* isAveragePricePresent()
* isMenuListPresent()
* isDietaryOptionsPresent()
* isSeeFullMenuButtonDisplayed()
* getSelectedMenu()
* getSelectedHour()
* getSelectedDate()
* getSelectedPax()
* openHomePage()
* openMenuPage()
* restaurantInfoPanel()
* search(what, where)
* selectFirstAvailableDate()
* selectDayFromToday(daysFromToday)
* selectSpecificDate(day)
* selectFirstAvailableHour()
* selectFirstAvailableBreakfastSlot()
* selectFirstAvailableLunchSlot()
* selectFirstAvailableDinnerSlot()
* selectHour(hour)
* selectPax(pax)
* selectOffer(index)
* selectNoSpecialOffer()
* selectFirstAvailableDiscountOffer()
* selectFirstMenuOffer() 

### List of Navigations

* Redirects to HomePage(<https://thefork.com/)>
* Redirects to BookingDetailsModal
* Redirects to (<https://www.thefork.com/yums)>

## SearchPage

### URL Example

<https://www.thefork.com/search/?cityId=415144>

### Wireframe

[SearchPage Wireframe](https://wireframe.cc/kULmIg)

### Screen

![Search Page](images/SearchPage.png)

### Components

* [DHP](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#DHP)
* [Footer](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#Footer)
* [HeaderWithSearch](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#HeaderWithSearch)
* [SearchMap](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#SearchMap)
* [SearchPagination](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#SearchPagination)
* [SearchResultList](https://github.com/lafourchette/e2e-web-tests/wiki/WNG:-List-of-Components#SearchResultList)

### List of actions

* closeDhp()
* disableSpecialOffers()
* enableSpecialOffers()
* enterDayHourPax(day, hour, pax)
* dhp()
* footer()
* header()
* pagination()
* googleMap()
* searchResultList()
* goToHomePage()
* isBestRestaurantInCityLabelDisplayed()
* isListOfRestaurantsEmpty()
* isMapDisplayed()
* isMarketingBannerDisplayed()
* search(what, where)
* sortBy(sortBy)
* getNumberOfRestaurants()

## FacebookLoginPage

### URL Example

<https://www.facebook.com/login.php?next=https%3A%2F%2Fwww.facebook.com%2Fv3.1%2Fdialog%2Foauth%3Fapp_id%3D224589267619751%26auth_type%3Drerequest%26cbt%3D1596804450847%26channel_url%3Dhttps%253A%252F%252Fstaticxx.facebook.com%252Fx%252Fconnect%252Fxd_arbiter%252F%253Fversion%253D46%2523cb%253Df2e483e35411ddc%2526domain%253Dwww.thefork.com%2526origin%253Dhttps%25253A%25252F%25252Fwww.thefork.com%25252Ff8a7c2ccedf768%2526relation%253Dopener%26client_id%3D224589267619751%26display%3Dpopup%26domain%3Dwww.thefork.com%26e2e%3D%257B%257D%26fallback_redirect_uri%3Dhttps%253A%252F%252Fwww.thefork.com%252F%26locale%3Den_US%26logger_id%3Df1334bc9d4a7a8c%26origin%3D1%26redirect_uri%3Dhttps%253A%252F%252Fstaticxx.facebook.com%252Fx%252Fconnect%252Fxd_arbiter%252F%253Fversion%253D46%2523cb%253Df15472ed661824%2526domain%253Dwww.thefork.com%2526origin%253Dhttps%25253A%25252F%25252Fwww.thefork.com%25252Ff8a7c2ccedf768%2526relation%253Dopener%2526frame%253Df24d3d995fcd26c%26response_type%3Dtoken%252Csigned_request%252Cgraph_domain%26return_scopes%3Dtrue%26scope%3Demail%252Cpublic_profile%26sdk%3Djoey%26version%3Dv3.1&display=popup>

### Screen

![Facebook login Page](images/FacebookLoginPage.png)

### List of actions

* login()
* loginFromSidebar()
* loginWhileBooking()
