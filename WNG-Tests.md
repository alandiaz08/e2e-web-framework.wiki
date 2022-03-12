# WNG list of tests by feature

## Table of Contents

1. **[AttributionModelTests](#AttributionModelTests)**
   * [cookiesValidationWhenComingFromAd](#cookiesValidationWhenComingFromAd)
   * [cookiesValidationWhenComingFromReferralPage](#cookiesValidationWhenComingFromReferralPage)
1. **[Booking](#Booking)**
   * [bookingCancellation](#bookingCancellation)
   * [bookingForUnknownCustomerWithoutOffer](#bookingForUnknownCustomerWithoutOffer)
   * [selectDhpTimeSlotFromRestaurantPage](#selectDhpTimeSlotFromRestaurantPage)
   * [selectDhpTimeSlotFromSearchPage](#selectDhpTimeSlotFromSearchPage)
   * [bookingLogInWhileBookingWithDiscount](#bookingLogInWhileBookingWithDiscount)
   * [bookingLoginWhileBookingWithMenu](#bookingLoginWhileBookingWithMenu)
   * [bookingLoginWhileBookingWithoutOffer](#bookingLoginWhileBookingWithoutOffer)
   * [bookingModalInDomainNL](#bookingModalInDomainNL)
   * [bookingModalOnHybridPage](#bookingModalOnHybridPage)
   * [bookingModification](#bookingModification)
   * [bookingUsingFacebookAccount](#bookingUsingFacebookAccount)
   * [bookingWhenAlreadyLoggedInAndVerifyYumsX2](#bookingWhenAlreadyLoggedInAndVerifyYumsX2)
   * [bookingWithCustomField](#bookingWithCustomField)
   * [bookingWithDiscountForGroup](#bookingWithDiscountForGroup)
   * [bookingWithDiscountForUnknownCustomer](#bookingWithDiscountForUnknownCustomer)
   * [bookingWithDiscountWhenAlreadyLoggedIn](#bookingWithDiscountWhenAlreadyLoggedIn)
   * [bookingWithMenuForGroup](#bookingWithMenuForGroup)
   * [bookingWithMenuForUnknownCustomer](#bookingWithMenuForUnknownCustomer)
   * [bookingWithMenuWhenAlreadyLoggedIn](#bookingWithMenuWhenAlreadyLoggedIn)
   * [bookingWithoutOfferForGroup](#bookingWithoutOfferForGroup)
   * [bookingWithoutOfferWhenAlreadyLoggedIn](#bookingWithoutOfferWhenAlreadyLoggedIn)
   * [logInAndBookingWithYumsPending](#logInAndBookingWithYumsPending)
   * [optinVerificationBookingModalNewUser](#optinVerificationBookingModalNewUser)
   * [updatingBookingFromEmailLinkLoggedIn](#updatingBookingFromEmailLinkLoggedIn)
   * [updatingBookingFromEmailLinkNotLoggedIn](#updatingBookingFromEmailLinkNotLoggedIn)
   * [cancelBookingFromEmailLinkLoggedIn](#cancelBookingFromEmailLinkLoggedIn)
1. **[Customer](#Customer)**
   * [customerAccountCreationFromSideBar](#customerAccountCreationFromSideBar)
   * [customerAccountClosureWithInvalidPwd](#customerAccountClosureWithInvalidPwd)
   * [customerAccountClosureWithValidPwd](#customerAccountClosureWithValidPwd)
   * [customerEmailModification](#customerEmailModification)
   * [customerLoggedInChangePersonalInfoInBookingModal](#customerLoggedInChangePersonalInfoInBookingModal)
   * [customerLogin](#customerLogin)
   * [customerLoginAndVerifyMyFavorites](#customerLoginAndVerifyMyFavorites)
   * [customerLoginAndVerifyMyReviews](#customerLoginAndVerifyMyReviews)
   * [customerLoginBookingModal](#customerLoginBookingModal)
   * [customerLogInWhileBookingChangePersonalInfoInBookingModal](#customerLogInWhileBookingChangePersonalInfoInBookingModal)
   * [customerLoginWithFacebookFromSidebar](#customerLoginWithFacebookFromSidebar)
   * [customerPersonalInformationModification](#customerPersonalInformationModification)
   * [customerProfilePage](#customerProfilePage)
   * [customerResetPwdInBookingModal](#customerResetPwdInBookingModal)
   * [customerResetPwdFromSidebar](#customerResetPwdFromSidebar)
   * [customerVerifyEmailOffersCheckBox](#customerVerifyEmailOffersCheckBox)
   * [customerVerifyInvalidPwdAlert](#customerVerifyInvalidPwdAlert)
   * [customerWithYumsAndVerifyLoyaltyInformation](#customerWithYumsAndVerifyLoyaltyInformation)
1. **[Imprint](#Imprint)**
   * [imprintBookingUsingCreditCardTfm3Preprod](#imprintBookingUsingCreditCardTfm3Preprod)
   * [imprintBookingUsingCreditCardTfm2Preprod](#imprintBookingUsingCreditCardTfm2Preprod)
   * [imprintNoBookingUsingCreditCardTfm2Prod](#imprintNoBookingUsingCreditCardTfm2Prod)
   * [imprintNoBookingUsingCreditCardTfm3Prod](#imprintNoBookingUsingCreditCardTfm3Prod)
   * [imprintBookingUsingCreditCard3DsTfm3PreProd](#imprintBookingUsingCreditCard3DsTfm3PreProd)
1. **[Map](#Map)**
   * [mapVerifyGenevaRestaurants](#mapVerifyGenevaRestaurants)
   * [mapVerifyWhenBrowserWidthLessThan992px](#mapVerifyWhenBrowserWidthLessThan992px)
   * [mapWith3ResultsAndVerifyRestaurantName](#mapWith3ResultsAndVerifyRestaurantName)
   * [mapWithNoRestaurants](#mapWithNoRestaurants)
1. **[Menu](#Menu)**
   * [menusInRestaurantPage](#menusInRestaurantPage)
   * [noMenusInRestaurantPage](#noMenusInRestaurantPage)
1. **[Michelin](#Michelin)**
   * [michelinRestaurantPageVerification](#michelinRestaurantPageVerification)
   * [searchMichelinStarsRestaurant](#searchMichelinStarsRestaurant)
   * [searchMichelinGuideRestaurants](#searchMichelinGuideRestaurants)
1. **[Search](#Search)**
   * [searchAllRestaurantsInParis](#searchAllRestaurantsInParis)
   * [searchAllRestaurantsNearMeAndSortTheResults](#searchAllRestaurantsNearMeAndSortTheResults)
   * [searchByAddress](#searchByAddress)
   * [searchByCoordinatesAndRadius](#searchByCoordinatesAndRadius)
   * [searchByGoogle](#searchByGoogle)
   * [searchByRestaurantName](#searchByRestaurantName)
   * [searchByTags](#searchByTags)
   * [searchByYumsTags](#searchByYumsTags)
   * [searchForSpecialOffersViaTheQuickFilter](#searchForSpecialOffersViaTheQuickFilter)
   * [searchFromHybridPage](#searchFromHybridPage)
   * [searchInsiderRestaurants](#searchInsiderRestaurants)
   * [searchWithDHP](#searchWithDHP)
   * [searchByPostalCode](#searchByPostalCode)

## AttributionModelTests

### cookiesValidationWhenComingFromAd

[cookiesValidationWhenComingFromAd.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/AttributionModelTests.java#L26)

1. Open Home page with the URL https://www.preprod.thefork.fr/?cc=45103-7c1
1. Assert Cookie Value 'CC' is not null
1. Assert Cookie Value 'source_code' is not null
1. Assert Cookie 'CC' is equal to expected one
1. Assert Cookie 'SC' is equal to expected one

### cookiesValidationWhenComingFromReferralPage

[cookiesValidationWhenComingFromReferralPage.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/cookiesValidationWhenComingFromReferralPage.java#L68)

1. Open Google page
1. Accept cookie
1. Open WNG page from referral
1. Assert Cookie Value 'CC' is not null
1. Assert Cookie Value 'source_code' is not null
1. Assert Cookie 'CC' is equal to expected one
1. Assert Cookie 'SC' is equal to expected one

## Booking

### bookingCancellation

[bookingCancellation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L667)

1. Open a test restaurant page
1. Login from sidebar
1. Close sidebar
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and default offer
1. Click continue
1. Confirm reservation
1. Assert that your reservation is confirmed
1. Open Sidebar
1. Open my Reservation Page
1. Click on Cancel reservation
1. Clicks on Yes, cancel my reservation
1. Assert that the reservation is canceled

### bookingForUnknownCustomerWithoutOffer

[bookingForUnknownCustomerWithoutOffer.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L159)

1. Open a test restaurant page
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and default offer
1. Click continue
1. Enter a random email
1. Enter random first name, last name, telephone, special request and country code FR
1. Check receive offers
1. Confirm the booking
1. Assert that there are 100 earned yums
1. Cancel the booking
1. Try to login with the random email
1. Assert that the Create your password request message is displayed

### selectDhpTimeSlotFromRestaurantPage

[selectDhpTimeSlotFromRestaurantPage.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L107)

1. Search All restaurants in Paris
1. Enter a DHP search: 50 days from now, 20h00, 3 pax
1. Open the restaurant page of the 3rd search result
1. Select the first available hour to book in the restaurant page
1. Click continue in the booking details modal
1. Enter a random email and continue
1. Enter a random promo code, first name, last name, phone number, country code, special request
1. Click on apply promo code
1. Check receive special offers
1. Assert that the number of pax is equal to 3

### selectDhpTimeSlotFromSearchPage

[selectDhpTimeSlotFromSearchPage.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L58)

1. Search All restaurants in Paris
1. Enter a DHP search: 50 days from now, 20h00, 3 pax
1. Open the 2nd timeslot of the 3rd search result
1. Click continue in the booking details modal
1. Enter a random email and continue
1. Enter a random promo code, first name, last name, phone number, country code, special request
1. Click on apply promo code
1. Check receive special offers
1. Assert that the number of pax is equal to 3

### bookingLogInWhileBookingWithDiscount

[bookingLogInWhileBookingWithDiscount.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L713)

1. On the Restaurant Page click on Book button	
1. Fill all the required fields on Booking Details Modal (Select pax, date, service and time)
1. Select first available discount offer option
1. Click on Continue button
1. Fill the Email field with a known email (the account already exist) and Click on Continue button
1. Assert Customer info fields are completed
1. Confirm Booking
1. Close the booking waiting confirmation page
1. Open the reservations from sidebar
1. Assert that the offer is visible on the confirmed reservations
1. Cancel Booking

### bookingLoginWhileBookingWithMenu

[bookingLoginWhileBookingWithMenu.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L923)

1. On the Restaurant Page click on Book button	
1. Fill all the required fields on Booking Details Modal (Select pax, date, service and time)
1. Select Menu offer option
1. Click on Continue button
1. Fill the Email field with a known email (the account already exist) and Click on Continue button
1. Assert Customer info fields are completed
1. Confirm Booking
1. Close the bookingconfirmation page modal
1. Open the reservations from sidebar
1. Assert that the offer has a menu included and is visible on the confirmed reservations
1. Cancel Booking	

### bookingLoginWhileBookingWithoutOffer

[bookingLoginWhileBookingWithoutOffer.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L310)

1. On the Restaurant Page click on Book button	
1. Fill all the required fields on Booking Details Modal (Select pax, date, service and time)
1. Select no offer option
1. Click on Continue button
1. Fill the Email field with a known email (the account already exist) and Click on Continue button
1. Assert Customer info fields are completed
1. Confirm Booking
1. Cancel Booking

### bookingModalInDomainNL

[bookingModalInDomainNL.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L1203)

1. Open a test Restaurant Page with domain NL
1. Get restaurant name
1. Assert that Restaurant name on booking modal in domain NL is "Boston Steak House Anvers"

### bookingModalOnHybridPage

[bookingModalOnHybridPage.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L1177)

1. Open hybrid page
1. Get restaurant name
1. Assert that Restaurant name on booking modal is "Le Grenier Dîner Spectacle Paris"

### bookingModification

[bookingModification.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L600)

1. Open a test restaurant page
1. Login from sidebar
1. Close sidebar
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and default offer
1. Click continue
1. Confirm reservation
1. Open Sidebar
1. Open my Reservation Page
1. Select las confirmed reservation
1. Click on "Modify my reservation"
1. Select 4 pax
1. Select first available date, service, hour and default offer
1. Click continue
1. Click modify my reservation
1. Close modal
1. Open my reservation form sidebar
1. Select last confirmed reservation
1. Assert that reservation has been modified with the new pax 4

### bookingUsingFacebookAccount

[bookingUsingFacebookAccount.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L776)

1. Open the Restaurant Page
1. Click on book
1. Select 2 pax
1. Select first available date, service and hour
1. Click continue
1. Click on Connect with facebook
1. Login on Facebook page
1. Assert that the user email is the expected one

### bookingWhenAlreadyLoggedInAndVerifyYumsX2

[bookingWhenAlreadyLoggedInAndVerifyYumsX2.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L548)

1. Open the Restaurant Page
1. Log in with a test account
1. Open a test restaurant page
1. Click on book
1. Select 2 pax
1. Select first available date, service and hour
1. Continue booking logged in
1. Check receive offers
1. Assert the yums X2 tag is displayed
1. Assert that has the earn yums message is displayed
1. Assert that the amount of yums to be earn is 200 Yums
1. Confirm the booking
1. Cancel booking
1. Click yes
1. Book another restaurant

### bookingWithCustomField

[bookingWithCustomField.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L1281)

1. The user is on Restaurant Page
1. The user click on book button
1. The user take a reservation for 2 pax 
1. The user take reservation only for slot without offer
1. The user click on continue button
1. The user Login with a email
1. The user click on continue button
1. Assert that the Custom Field is displayed on the customer information modal
1. The user fills in the custom field
1. The user confirm the booking
1. Assert the receive of a confirmation email

### bookingWithDiscountForGroup

[bookingWithDiscountForGroup.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L257)

1. The user login from sidebar
1. The user search for restaurant with offer
1. The user is on restaurant page
1. The user click on book button
1. The user take a reservation for 13 pax 
1. The user take reservation only for slot with an offer
1. The user click on continue button
1. The user click on "confirm your booking" button
1. The user close the booking waiting confirmation page
1. The user open the reservations from sidebar
1. Assert that the offer is visible on the pending reservation

### bookingWithDiscountForUnknownCustomer

[bookingWithDiscountForUnknownCustomer.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L838)

1. Open a test restaurant page
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and first available discount offer
1. Click continue
1. Enter a random email
1. Enter random first name, last name, telephone and phone code
1. Confirm the booking
1. Assert that there is a discount on the summary pill
1. Cancel the booking

### bookingWithDiscountWhenAlreadyLoggedIn

[bookingWithDiscountWhenAlreadyLoggedIn.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L1077)

1. Login from sidebar
1. Search for restaurant with offer
1. On the restaurant page click on book button
1. Take a reservation for pax<13 
1. Take reservation only for slot with an offer
1. Click on continue button
1. Click on "confirm your booking" button
1. Assert that the reservation has an offer on the booking confirmation modal
1. Open My Reservations from sidebar
1. Assert that the offer is visible and has an offer
1. Cancel the reservation

### bookingWithMenuForGroup

[bookingWithMenuForGroup.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L880)

1. Open the Restaurant Page
1. Log in with a test account
1. Open a test restaurant page
1. Click on book
1. Select 13 pax
1. Select first available date, service and hour
1. Select menu
1. Continue booking logged in
1. Confirm the booking
1. Close confirmation modal
1. Open sidebar logged in
1. Open my reservations
1. Get last pending booking
1. Assert that the reservation is pending
1. Assert that the reservation has a MENU offer
1. Cancel booking

### bookingWithMenuForUnknownCustomer

[bookingWithMenuForUnknownCustomer.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L985)

1. On the Restaurant Page click on Book button	
1. Fill all the required fields on Booking Details Modal (Select pax, date, service and time)
1. Select Menu offer
1. Assert that the menu offer is displayed
1. Click on Continue button
1. Fill the Email field with a known email (the account already exist) and Click on Continue button
1. Confirm Booking
1. Close the bookingconfirmation page modal
1. Cancel Booking

### bookingWithMenuWhenAlreadyLoggedIn

[bookingWithMenuWhenAlreadyLoggedIn.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L1031)

1. Open the Restaurant Page
1. Log in with a test account
1. Open a test restaurant page
1. Click on book
1. Select 2 pax
1. Select first available date, service and hour
1. Select menu
1. Assert that the offer menu is displayed
1. Continue booking logged in
1. Assert that customer info fields are completed
1. Confirm Booking
1. Cancel Booking
1. Click yes
1. Book another restaurant

### bookingWithoutOfferForGroup

[bookingWithoutOfferForGroup.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L206)

1. Open the Restaurant Page
1. Log in with a test account from sideBar
1. Click on book
1. Select 13 pax
1. Select first available date, service and hour
1. Select a no special offer
1. Confirm the booking
1. Assert awaiting booking confirmation is displayed
1. Open the myReservations from sidebar
1. Get the last pending booking
1. Assert that the last pending booking has no offer
1. Cancel the last pending booking

### bookingWithoutOfferWhenAlreadyLoggedIn

[bookingWithoutOfferWhenAlreadyLoggedIn.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L398)

1. Open the Restaurant Page
1. Log in with a test account
1. Open a test restaurant page
1. Assert that has an accepts yums tag is displayed
1. Click on book
1. Select 1 pax
1. Select first available date, service and hour
1. Select a no special offer
1. Assert that has the earn yums message is displayed
1. Confirm the booking
1. Assert that earned Yums is will be credited is displayed
1. Assert Customer info fields are completed
1. Cancel the booking

### logInAndBookingWithYumsPending

[logInAndBookingWithYumsPending.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L1129)

1. Open a test restaurant page
1. Login from sidebar
1. Close sidebar
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and no special offer
1. Click continue
1. Confirm reservation
1. Open Sidebar
1. Open my loyalty space Page
1. Assert that pending yums is displayed
1. Open my reservation Page
1. Click on Cancel reservation
1. Clicks on Yes, cancel my reservation

### optinVerificationBookingModalNewUser

[optinVerificationBookingModalNewUser.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L485)

1. Open a test restaurant page
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and default offer
1. Click continue
1. Enter a random email
1. Enter random first name, last name, telephone, special request and country code FR
1. Check receive offers
1. Confirm the booking
1. Assert that the optOut checkbox is displayed for new customers
1 Cancel the booking
1. Open a test restaurant page
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and default offer
1. Click continue
1. Assert that the optOut checkbox is not displayed for repeaters

### updatingBookingFromEmailLinkLoggedIn

[updatingBookingFromEmailLinkLoggedIn.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L1316)

1. Open a test restaurant page
1. Open side Bar
1. Login with exciting email 
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and default offer
1. Click continue
1. Confirm the booking
1. Open Koala page
1. Get Confirmation Email
1. Click on Modify booking link
1. Assert Booking modal has Modification title
1. Select new pax
1. Select new date, new service, new hour and no special offer
1. Continue to modify 
1. Confirm Modify booking
1. Delete all reservations via API

### updatingBookingFromEmailLinkNotLoggedIn

[updatingBookingFromEmailLinkNotLoggedIn.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L1375)

1. Open a test restaurant page
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and default offer
1. Click continue
1. Enter a random email
1. Enter random first name, last name, telephone, special request and country code FR
1. Check receive offers
1. Confirm the booking
1. Open Koala page
1. Get Confirmation Email
1. Click on Modify booking link
1. Assert Booking modal has Modification title
1. Select new pax
1. Select new date, new service, new hour and no special offer
1. Continue to modify
1. Confirm Modify booking
1. Delete all reservations via API

### cancelBookingFromEmailLinkLoggedIn

[cancelBookingFromEmailLinkLoggedIn.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/BookingTests.java#L1433)

1. Open a test restaurant page
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and default offer
1. Click continue
1. Enter a random email
1. Enter random first name, last name, telephone, special request and country code FR
1. Check receive offers
1. Confirm the booking
1. Open Koala page
1. Get Confirmation Email
1. Open cancel booking link
1. Confirm booking cancellation
## Customer

### customerAccountCreationFromSideBar

[customerAccountCreationFromSideBar.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L125)

1. Open the Home Page
1. Open the sidebar
1. Enter new email
1. Click continue
1. Enter first name
1. Enter last name
1. Select country code
1. Enter phone number
1. Enter password
1. Click register
1. Assert that the user name in the sidebar is correct

### customerAccountClosureWithInvalidPwd

[customerAccountClosureWithInvalidPwd.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L163)

1. Open the Home Page
1. Open the sidebar
1. Log in with test account
1. Open My Personal Information
1. Click on close account
1. Confirm close account failed with invalid password
1. Assert that invalid password error is displayed

### customerAccountClosureWithValidPwd

[customerAccountClosureWithValidPwd.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L192)

1. Open the Home Page
1. Create new account
1. Open the sidebar
1. Log in with created test account
1. Open My Personal Information
1. Click on close account
1. Confirm close account successful with valid password
1. Open the sidebar
1. Enter the email
1. Click continue
1. Assert that Account Creation Flow is displayed

### customerEmailModification

[customerEmailModification.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L495)

1. Open the Home Page
1. login with a known email
1. Open My Personal Information page
1. Enter new email
1. Enter current password
1. Click on update email
1. Close sidebar
1. Log out
1. Login with new email 
1. Assert that the user name is displayed

### customerLoggedInChangePersonalInfoInBookingModal

[customerLoggedInChangePersonalInfoInBookingModal.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L347)

1. Open restaurant page
1. Open the sidebar
1. Log in with test account
1. Click on book
1. Fill all the required fields on Booking Details Modal
1. Click on Continue button
1. Click on Change your information button
1. Modify the values of the field
1. Complete the booking
1. Cancel the booking
1. Open User Space	
1. Click on My personal information	
1. Assert that the values has been updated

### customerLogin

[customerLogin.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L52)

1. Open the Home Page
1. Log in with a test account
1. Assert that the user name in the header is correct
1. Assert that the user name in the sidebar is correct
1. Assert the number of yums in the sidebar

### customerLoginAndVerifyMyFavorites

[customerLoginAndVerifyMyFavorites.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L610)

1. Click on Log In
1. Enter a known email
1. Click on Continue
1. Enter password
1. Click on Continue
1. Click on “My favourites”
1. Shows a list of favourite restaurants
1. Assert Name of restaurant
1. Assert Type of food restaurant
1. Assert restaurant address
1. Assert Number of Rating 
1. Assert number of comments
1. Assert average price
1. Assert Button of reservation

### customerLoginAndVerifyMyReviews

[customerLoginAndVerifyMyReviews.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L767)

1. Open the Home Page
1. Open the sidebar
1. The user with reviews login from sidebar 
1. The user clicks on "my review" section
1. The reviews are visible on the sidebar

### customerLoginBookingModal

[customerLoginBookingModal.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L685)

1. Open restaurant page
1. Click on book
1. Fill all the required fields on Booking Details Modal
1. Click on Continue button
1. Fill login field and click on continue
1. Click on Change your information button
1. Fill password field and click on continue
1. Close the booking confirmation page
1. Assert that the user name is displayed in the header

### customerLogInWhileBookingChangePersonalInfoInBookingModal

[customerLogInWhileBookingChangePersonalInfoInBookingModal.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L400)

1. Open restaurant page
1. Click on book
1. Fill all the required fields on Booking Details Modal
1. Click on Continue button
1. Fill login field and click on continue
1. Click on Change your information button
1. Fill password field and click on continue
1. Modify the values of the field
1. Complete the booking
1. Cancel the booking
1. Open User Space	
1. Click on My personal information	
1. Assert that the values has been updated

### customerLoginWithFacebookFromSidebar

[customerLoginWithFacebookFromSidebar.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L658)

1. Open home page
1. Open Sidebar
1. Click on connect with facebook button
1. Login on facebook page
1. Assert that user name is the expected one

### customerPersonalInformationModification

[customerPersonalInformationModification.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L240)

1. Open the Home Page
1. Log in with a test account
1. Open the sidebar
1. Open my personal information
1. Select female
1. Enter first name
1. Enter last name
1. Enter birthday
1. Select country code
1. Enter phone number
1. Check receive offers by sms
1. Check receive offers by mail
1. Update profile
1. Close sidebar
1. Assert that the user first name is displayed
1. Assert that the user last name is displayed
1. Assert that the user phone number is displayed

### customerProfilePage

[customerProfilePage.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L77)

1. Open the Home Page
1. Log in with a test account
1. Open the sidebar
1. Open My Personal Information page
1. Select Male
1. Check receive offers by SMS and by Email
1. Enter random first name
1. Enter random last name
1. Enter random birthday
1. Enter country code DE
1. Enter random phone number
1. Enter current password
1. Enter new password
1. Enter email
1. Close My Profile page

### customerResetPwdInBookingModal

[customerResetPwdInBookingModal.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L718)

1. Open restaurant page
1. Click on book
1. Fill all the required fields on Booking Details Modal
1. Click on Continue button
1. Fill login field and click on continue
1. Click on Change your information button
1. Click on forgotten your password button
1. Assert the reset password message is visible
1. Search for the sent email
1. Open reset password link
1. Enter new password
1. Click on update password
1. Login with the new password

### customerResetPwdFromSidebar

[customerResetPwdFromSidebar.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L571)

1. Click on Log In (In the header)
1. Enter a known email
1. Click on Continue
1. Click on forgotten your password
1. Shows screen to reset your password by email
1. Open the inbox and search the email sent by the fork
1. Click on reset password inside the mail
1. TheFork page is opened
1. Enter a new password
1. Click on Continue
1. It shows a message "congratulations your password was reset"
1. Assert that can log in with the new password

### customerVerifyEmailOffersCheckBox

[customerVerifyEmailOffersCheckBox.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L312)

1. Open the Home Page
1. Open the sidebar
1. Log in with test account
1. Open My Personal Information
1. Check the opt-in box "I  agree to receive email offers and communications from TheFork (...)"
1. Click on Update Account button
1. Log out
1. Repeat steps 2-4
1. Assert that the box "I  agree to receive email offers and communications from TheFork" is ticked	

### customerVerifyInvalidPwdAlert

[customerVerifyInvalidPwdAlert.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L543)

1. Open the Home Page
1. login with a known email
1. Enter wrong password
1. Click on continue
1. Assert that the Password is invalid message is displayed

### customerWithYumsAndVerifyLoyaltyInformation

[customerWithYumsAndVerifyLoyaltyInformation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/CustomerTests.java#L861)

1. Click on Log In
1. Enter a known email
1. Click on Continue
1. Enter password
1. Click on Continue
1. Click on User Perfil
1. Click on My Loyalty space
1. Shows My loyalty space
1. Assert “Earn Yums by booking on TheFork”
1. Assert “1 booking on the app = 100 Yums”
1. Assert List “My Yums history”
1. Assert Presence of YUM
1. Click Spend My YUMS
1. Shows Search Page with a list of restaurant that accepts yums

### imprintBookingUsingCreditCardTfm3Preprod

[imprintBookingUsingCreditCardTfm3Preprod.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/ImprintTests.java#L31)

1. Open a TFM3 test restaurant page on preprod
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and no special offer
1. Assert that the credit card needed notification is displayed
1. Click continue
1. Enter email
1. Continue to booking customer info
1. Assert that the credit card needed notification is displayed
1. Continue to credit card authorization
1. Enter card holder name
1. Enter card number
1. Enter expiration date
1. Enter security code
1. Confirm booking
1. Cancel booking
1. Click yes

### imprintBookingUsingCreditCardTfm2Preprod

[imprintBookingUsingCreditCardTfm2Preprod.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/ImprintTests.java#L31)

1. Open a TFM2 test restaurant page on preprod
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and no special offer
1. Assert that the credit card needed notification is displayed
1. Click continue
1. Enter email
1. Continue to booking customer info
1. Assert that the credit card needed notification is displayed
1. Continue to credit card authorization
1. Enter card holder name
1. Enter card number
1. Enter expiration date
1. Enter security code
1. Confirm booking
1. Cancel booking
1. Click yes

### imprintNoBookingUsingCreditCardTfm2Prod

[imprintNoBookingUsingCreditCardTfm2Prod.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/ImprintTests.java#L136)

1. Open a TFM2 test restaurant page on prod
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and no special offer
1. Assert that the credit card needed notification is displayed
1. Click continue
1. Enter email
1. Continue to booking customer info
1. Assert that the credit card needed notification is displayed
1. Continue to credit card authorization
1. Enter card holder name
1. Enter card number
1. Enter expiration date
1. Enter security code
1. Assert that the credit card security code is displayed

### imprintNoBookingUsingCreditCardTfm3Prod

[imprintNoBookingUsingCreditCardTfm3Prod.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/ImprintTests.java#L136)

1. Open a TFM3 test restaurant page on prod
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and no special offer
1. Assert that the credit card needed notification is displayed
1. Click continue
1. Enter email
1. Continue to booking customer info
1. Assert that the credit card needed notification is displayed
1. Continue to credit card authorization
1. Enter card holder name
1. Enter card number
1. Enter expiration date
1. Enter security code
1. Assert that the credit card security code is displayed

### imprintBookingUsingCreditCard3DsTfm3PreProd

[imprintBookingUsingCreditCard3DsTfm3PreProd.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/ImprintTests.java#L203)

1. Open a TFM3 test restaurant page
1. Click on book
1. Select 1 pax
1. Select first available date, service, hour and no special offer
1. Assert that the credit card needed notification is displayed
1. Click continue
1. Enter email
1. Continue to booking customer info
1. Assert that the credit card needed notification is displayed
1. Continue to credit card authorization
1. Enter card holder name
1. Enter card number
1. Enter expiration date
1. Enter security code
1. Click confirm booking with 3DS code
1. Enter 3DS code
1. Click submit
1. Cancel booking
1. Click yes

## Map

### mapVerifyGenevaRestaurants

[mapVerifyGenevaRestaurants.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/MapTests.java#L25)

1. Open the home page
1. Search "Genève, Switzerland"
1. Assert that the label "Best Restaurants in Genève" is displayed
1. Assert that the number of search results is 25
1. Assert that the map is displayed
1. Assert that the number of pins in the map is 25

### mapVerifyWhenBrowserWidthLessThan992px

[mapVerifyWhenBrowserWidthLessThan992px.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/MapTests.java#L130)

1. Open the search page with url ?cityId=415144
1. Assert that the map is displayed
1. Change the browser resolution to 990x1080
1. Assert that the map is not displayed

### mapWith3ResultsAndVerifyRestaurantName

[mapWith3ResultsAndVerifyRestaurantName.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/MapTests.java#L62)

1. Open the search page with coordinates ?coordinates=16.265%2C-61.55099999999999
1. Sort the search results by distance
1. Assert that the map is displayed
1. Assert that the number of results is 3
1. Assert that the first result restaurant name is "Le Pélican"
1. Open the first result restaurant page
1. Assert that the restaurant name in the restaurant pate is "Le Pélican"

### mapWithNoRestaurants

[mapWithNoRestaurants.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/MapTests.java#L104)

1. Open the search page with coordinates ?coordinates=48.316996%2C2.310415&radius=0.6004318453315488
1. Assert that the list of restaurant is empty message is displayed
1. Assert that the number of pins in the map is 0

## Menu

### menusInRestaurantPage

[menusInRestaurantPage.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/MenuTests.java#L26)

1. Enter to restaurant “PRESET_MENU2”
1. Shows Restaurant Page
1. Click on Menu
1. Shows Restaurant menu
1. Assert Average price
1. Assert presence of menu list
1. Assert Dietary options
1. Assert presence of “See à la carte and set menus” button
1. Click on “See à la carte and set menus” button
1. Shows Menu "PRESET_MENU2" Page
1. Assert “à la carte”
1. Assert presence of “Book” Button
1. Assert “Drinks”
1. Assert list of “à la carte”
1. Click on “Drinks”
1. Assert list of “Drinks”

### noMenusInRestaurantPage

[noMenusInRestaurantPage.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/MenuTests.java#L85)

1. Enter to restaurant “CAPSULE_CORP”
1. Shows Restaurant Page
1. Click on Menu
1. Shows Restaurant menu
1. Assert Average price
1. Assert no presence of menu list

## Michelin

### michelinRestaurantPageVerification

[michelinRestaurantPageVerification.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/MichelinTests.java#L103)

1. Open the home page
1. Search "Maison Rostang" in location "Paris, France" and click in autocomplete result
1. Go to info section
1. Go to menu section
1. Go to reviews section
1. Go to offer section
1. Go to Michelin section
1. Assert that the restaurant name is "Maison Rostang"
1. Assert that the restaurant has a 2 starts Michelin tag
1. Assert that the restaurant has an Insider tag
1. Assert that the restaurant has an average price of 175
1. Assert that the restaurant address is "20 Rue Rennequin, 75017 Paris"
1. Assert that the restaurant has the offer "Menu Prestige 198€ Tout Compris, le soir !"
1. Assert that the restaurant has ratings
1. Assert that the restaurant has reviews

### searchMichelinStarsRestaurant

[searchMichelinStarsRestaurant.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/MichelinTests.java#L34)

1. Open the home page
1. Search "Étoilés MICHELIN" in location "Paris, France"
1. Assert that the URL contains the michelin stars tag 4423
1. Assert that each of the 25 search results has Michelin One Star tag or the Two Star tag or the Three star tag

### searchMichelinGuideRestaurants

[searchMichelinGuideRestaurants.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/MichelinTests.java#L73)

1. Open the home page
1. Search for "Sélection du Guide MICHELIN" in location "Paris, France"
1. Assert that the URL contains the michelin guide tag 4397
1. Assert that the Michelin marketing banner is displayed
1. Assert that each of the 25 search results has Michelin One Star tag or the Two Star tag or the Three star tag or the Michelin Plate tag or the Michelin Bib Gourmand tag

## Search

### searchAllRestaurantsInParis

[searchAllRestaurantsInParis.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L206)

1. Open the home page
1. Search "AllRestaurants" in location "Paris, France"
1. Assert that the url contains the tag for the city of Paris cityId 415144
1. Assert that the total number of results > 2000 on the 1st page
1. Assert that the number of map pins is 25
1. Assert that each of the 3 first search result pages (pagination) contain 25 results

### searchAllRestaurantsNearMeAndSortTheResults

[searchAllRestaurantsNearMeAndSortTheResults.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L78)

1. Open the home page
1. Search all restaurants near me
1. In the DHP component, enter 60 days from now, 19h00, 2 pax
1. Assert that there are 25 search results
1. Sort by Distance
1. Assert that there are 25 search results
1. Sort by New Restaurants
1. Assert that there are 25 search results
1. Sort by Offer
1. Assert that there are 25 search results
1. Sort by Popularity
1. Assert that there are 25 search results
1. Sort by Price
1. Assert that there are 25 search results
1. Sort by Rating
1. Assert that there are 25 search results
1. Sort by Relevance
1. Assert that there are 25 search results

### searchByAddress

[searchByAddress.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L360)

1. Click on What
1. Select All restaurants
1. Click on Where
1. Enter « 70 rue Saint Lazare, Paris, France »
1. Click search
1. Assert that url contains ‘search/?coordinates=‘
1. Click on Sort button
1. Select sort by distance
1. Assert that top 5 restaurants have as postal code « 75009 »

### searchByCoordinatesAndRadius

[searchByCoordinatesAndRadius.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L260)

1. Open the search page with url ?coordinates=48.838348%2C2.334979&radius=1.584723597479558
1. Assert that the number of results is equal to 25

### searchByRestaurantName

[searchByRestaurantName.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L182)

1. Open the home page
1. Search "Ao Izakaya" in location "Paris, France"
1. Open the restaurant page from the autocomplete
1. Assert that the restaurant name in the restaurant page is "Ao Izakaya"

### searchByTags

[searchByTags.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L402)

1. Open the home page
1. Search tag "Italien" in location "Paris, France"
1. Assert that autocomplete list contains tag "Italien"
1. Select tag from autocomplete
1. Assert that current url contains tagID = 436
1. Assert that list of result contains minimum five restaurants with tag "italien" 

### searchByYumsTags

[searchByYumsTags.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L453)

1. Open the home page
1. Search tag "Restaurants acceptant mes Yums" in location "Paris, France"
1. Select tag from autocomplete
1. Close Dhp
1. Assert that current url contains tagID = &restaurantTagId[]=831
1. Assert that the yums yellow line is visible on restaurants

### searchForSpecialOffersViaTheQuickFilter

[searchForSpecialOffersViaTheQuickFilter.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L144)

1. Open the home page
1. Search in location "Paris, France"
1. Click on special offers filter
1. Assert that the url contains the tag for the city of Paris cityId "415144" and tag "promotionOnly=true"
1. Assert that the restaurant list has an offer

### searchFromHybridPage

[searchFromHybridPage.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L320)

1. Open the hybrid page with url search/?restaurantId=405
1. In the DHP component, enter 50 days from today, 19h00, 2 pax
1. Assert that the number of results is 25
1. Assert that the restaurant name is "Le Grenier Dîner Spectacle Paris"
1. Select 19h00 in the booking section
1. Click continue in the booking details modal
1. Assert that the hour shown in the booking modal header is 19h00

### searchInsiderRestaurants

[searchInsiderRestaurants.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L283)

1. Open the home page
1. Search "Insider" in location "Paris, France"
1. Assert that each of the 25 results contains the Insider symbol in the picture of the restaurant
1. Log if the restaurant has or doesn't have the Insider Tag

### searchWithDHP

[searchWithDHP.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L32)

1. Open the home page
1. Search all restaurants in location "Paris, France"
1. In the DHP component, enter 50 days from today, 20h30 and 2 pax
1. Assert that the selected hour is 20h30
1. Get the first item in the search result list page
1. Assert that the the first hour in timeslots is 19h30
1. Assert that the last hour in timeslots is 21h30

### searchByPostalCode

[searchByPostalCode.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/wng/SearchTests.java#L542)

1. Open WNG Home page
1. Search All restaurant with Postal code 75001 Paris
1. Select from autocomplete and launch search
1. Assert that the url contains "cityId=415144&areaTagId[]=527"
1. Assert that all Restaurants on the page have the postal code
