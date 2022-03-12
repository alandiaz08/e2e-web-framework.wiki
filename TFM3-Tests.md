# TFM3 list of tests by feature

## Table of Contents

1. **[AdvancedSearchTests](#AdvancedSearchTests)**
   * [advancedSearchCustomerDemoTest](#advancedSearchCustomerDemoTest)
   * [advancedSearchReservationsDemoTest](#advancedSearchReservationsDemoTest)
1. **[AdvancedSettingsTests](#AdvancedSettingsTests)**
   * [advancedSettings](#advancedSettings)
1. **[AlaCarteMenuTests](#AlaCarteMenuTests)**
   * [editAlaCarteMenu](#editAlaCarteMenu)
   * [editAlaCarteMenuSection](#editAlaCarteMenuSection)
1. **[BillingInformationTests](#BillingInformationTests)**
   * [billingInformationIframeTest](#billingInformationIframeTest)
1. **[BookingModuleTests](#BookingModuleTests)**
   * [bookingGreyModuleFreeRestaurant](#bookingGreyModuleFreeRestaurant)
   * [bookingWhiteModuleProRestaurant](#bookingWhiteModuleProRestaurant)
   * [bookingGreyModuleFreeRestaurantLoginValidation](#bookingGreyModuleFreeRestaurantLoginValidation)
   * [bookingWhiteModuleWithCustomFieldsTfm2](#bookingWhiteModuleWithCustomFieldsTfm2)
1. **[CalendarTests](#CalendarTests)**
   * [openADateOnCalendar](#openADateOnCalendar)
   * [quickCloseService](#quickCloseService)
   * [quickDisableOnlineReservations](#quickDisableOnlineReservations)
   * [viewReservationsFromCalendarForAService](#viewReservationsFromCalendarForAService)
1. **[CommunicationCustomizationTests](#CommunicationCustomizationTests)**
   * [templateModificationDemoTest](#templateModificationDemoTest)
1. **[CustomerInfoTests](#CustomerInfoTests)**
   * [createNewCustomer](#createNewCustomer)
   * [customerDeletion](#customerDeletion)
   * [customerExport](#customerExport)
   * [customerImport](#customerImport)
   * [verifyCustomerInformation](#verifyCustomerInformation)
   * [verifyEmptyCustomerList](#verifyEmptyCustomerList)
1. **[CustomReservationFieldsTests](#CustomReservationFieldsTests)**
   * [createReservationFields](#createReservationFields)
1. **[DrinkMenuTests](#DrinkMenuTests)**
   * [addDrinksMenu](#addDrinksMenu)
1. **[InventoryManagementTests](#InventoryManagementTests)**
   * [chooseInventoryTimeslots](#chooseInventoryTimeslots)
   * [inventoryCustomMealDuration](#inventoryCustomMealDuration)
   * [averageMealByPartySize](#averageMealByPartySize)
1. **[InvoicesTests](#InvoicesTests)**
   * [invoicesIframeTest](#invoicesIframeTest)
1. **[LanguageChangeTests](#LanguageChangeTests)**
   * [changeTfmLanguage](#changeTfmLanguage)
1. **[PhotoTests](#PhotoTests)**
   * [addPhotos](#addPhotos)
1. **[PresetMenuTest](#PresetMenuTest)**
   * [presetMenuCreationAndDeletion](#presetMenuCreationAndDeletion)
   * [presetMenuEdition](#presetMenuEdition)
   * [nonBookablePresetMenuCreationAndDeletion](#nonBookablePresetMenuCreationAndDeletion)
   * [forcedMenuCreationAndDeletion](#forcedMenuCreationAndDeletion)
1. **[PromotionsTests](#PromotionsTests)**
   * [createPromotion](#createPromotion)
   * [createAndDeletePromotion](#createAndDeletePromotion)
   * [editAnOffer](#editAnOffer)
   * [offerHistory](#offerHistory)
1. **[ReservationListTests](#ReservationListTests)**
   * [reservationList](#reservationList)
1. **[NotificationsManagementTests](#NotificationsManagementTests)**
   * [interactWithNotificationOnlineGroupReservation](#interactWithNotificationOnlineGroupReservation)
   * [interactWithNotificationOnlineReservation](#interactWithNotificationOnlineReservation)
1. **[ReservationManagementTests](#ReservationManagementTests)**
   * [createTfmReservation](#createTfmReservation)
   * [cancelTfmReservation](#cancelTfmReservation)
   * [groupBookingDeclination](#groupBookingDeclination)
   * [groupBookingConfirmation](#groupBookingConfirmation)
   * [editOfflineReservation](#editOfflineReservation)
   * [editOnlineReservation](#editOnlineReservation)
   * [optinAndAllergiesCustomerCard](#optinAndAllergiesCustomerCard)
1. **[ReservationStatusManagementTests](#ReservationStatusManagementTests)**
   * [changeStatusOfBooking](#changeStatusOfBooking)
   * [changeStatusOfBookingToNoShow](#changeStatusOfBookingToNoShow)
   * [reconfirmBookingFromEmail](#reconfirmBookingFromEmail)
   * [verifyBookingReconfirmationStatus](#verifyBookingReconfirmationStatus)   
1. **[RestaurantListingTest](#RestaurantListingTest)**
   * [completeRestaurantPresentation](#completeRestaurantPresentation)
1. **[RestaurantSwitchTest](#RestaurantSwitchTest)**
   * [restaurantSwitch](#restaurantSwitch)
1. **[SearchTests](#SearchTests)**
   * [searchCustomerDemoTest](#searchCustomerDemoTest)
   * [searchReservationDemoTest](#searchReservationDemoTest)
1. **[ServiceManagementTests](#ServiceTests)**
   * [createAndDeleteService](#createAndDeleteService)
   * [createServiceNote](#createServiceNote)
   * [editService](#editService)
   * [serviceReservation](#serviceReservation)
   * [verifyServiceCreationAndClosure](#verifyServiceCreationAndClosure)
1. **[UserManagementTests](#UserManagementTests)**
   * [createUser](#createUser)
   * [createAdministratorUser](#createAdministratorUser)
   * [createManagerUser](#createManagerUser)
   * [createWaiterUser](#createWaiterUser)
1. **[UserProfileTests](#UserProfileTests)**
   * [editUserProfile](#editUserProfile)
   * [changePassword](#changePassword)
1. **[WalkInTests](#WalkInTests)**
   * [newWalkIn](#newWalkIn)
1. **[WalkMeTests](#WalkMeTests)**
   * [walkMe](#walkMe)

## AdvancedSearchTests

### advancedSearchCustomerDemoTest

[advancedSearchCustomerDemoTest.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/advancedsearch/AdvancedSearchTests.java#L23)

1. Login in TFM3
1. Open Search Autocomplete
1. Open Advanced Search Page
1. Show Customers
1. Enter Fake Customer Information
1. Assert that there is no customer for email

### advancedSearchReservationsDemoTest

[advancedSearchReservationsDemoTest.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/advancedsearch/AdvancedSearchTests.java#L55)

1. Login in TFM3
1. Open Search Autocomplete
1. Open Advanced Search Page
1. Show Reservations
1. Enter Fake Customer Information
1. Assert that there is no customer for email

## AdvancedSettingsTests

### AdvancedSettings

[advancedSettings.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/AdvancedSettingsTests.java#L19)

1. Login in TFM3
1. Open the Side menu
1. Open the Advanced Settings page
1. Disable Queueing Walkin
1. Manage Reservation With Timeslots Of 15min
1. Accept Waiting
1. Set Number People
1. Allow Send Reconfirmation
1. Send Scheduled Reconfirmation
1. Check Sms Reconfirmation
1. Display Seating Duration
1. Allow Seating Preferences
1. Disable Send Reconfirmation

## AlaCarteMenuTests

### editAlaCarteMenu

[editAlaCarteMenu.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/AlaCarteMenuTests.java#L75)

1. Login in TFM3
1. Open the Side menu
1. Open A la carte menu page
1. Edit menu
1. Add a new section
1. Set section name
1. Get Dish by index
1. Set dish name
1. Remove the dish
1. Get section by index
1. Delete section
1. Get section by index
1. Set section name
1. Cancel changes

### editAlaCarteMenuSection

[editAlaCarteMenuSection.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/alaCarteMenuTests.java#L22)

1. Login in TFM3
1. Open the Side menu
1. Open A la carte menu page
1. Get Dish name
1. Assert that dish name is the expected one
1. Get section by name
1. Get dish with index 1
1. Get dish description 
1. Get section by index 1
1. Edit the section
1. Add a new dish inside the section
1. Set dish name
1. Set dish price
1. Set description
1. Remove the new dish

## BillingInformationTests

### billingInformationIframeTest

[billingInformationIframeTest.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/billinginformation/BillingInformationTests.java#L23)

1. Login in TFM3
1. Open the Side menu
1. Open Billing Page
1. Assert that Billing Information Page title is displayed

## BookingModuleTests

### bookingGreyModuleFreeRestaurant

[bookingGreyModuleFreeRestaurant.java](https://github.com/lafourchette/e2e-webtests/blob/master/src/test/java/java/tfm/BookingModuleTests.java#L95)

1. Login in Tfm3
1. Open Top Main Menu
1. Open Side Menu
1. Open Booking Module Page
1. Select Grey Label Booking Module
1. Open Module Code Link Grey Label
1. set Module Layout
1. get Module Code
1. Go to booking Module Confirmation Page
1. Select Next Month
1. Select Day
1. Select Hour 20:00
1. Select Pax
1. Enter the First Name
1. Enter the Last Name
1. Enter Email
1. Enter Phone Number
1. Book
1. Assert that The booking has been confirmed
1. Go to Koala
1. Get Last Email Sent
1. Assert that email is a confirmation email

### bookingWhiteModuleProRestaurant

[bookingWhiteModuleProRestaurant.java](https://github.com/lafourchette/e2e-webtests/blob/master/src/test/java/java/tfm/BookingModuleTests.java#L30)

1. Login in Tfm3
1. Open Top Main Menu
1. Open Side Menu
1. Open Booking Module Page
1. Select White Label Booking Module
1. Open Module Code Link White Label
1. set Module Layout
1. get Module Code
1. Go to booking Module Confirmation Page
1. Select Next Month
1. Select Day
1. Select Hour 20:00
1. Select Pax
1. Enter the First Name
1. Enter the Last Name
1. Enter Email
1. Enter Phone Number
1. Book
1. Assert that The booking has been confirmed
1. Go to Koala
1. Get Last Email Sent
1. Assert that email is a confirmation email

### bookingGreyModuleFreeRestaurantLoginValidation

[bookingGreyModuleFreeRestaurantLoginValidation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/bookingmodule/BookingModuleTests.java#L138)

1. Login in Tfm3
1. Open Top Main Menu
1. Open Side Menu
1. Open Booking Module Page
1. Select White Label Booking Module
1. Open Module Code Link White Label
1. set Module Layout
1. get Module Code
1. Go to booking Module Confirmation Page
1. Select Next Month
1. Select Day
1. Select Hour 20:00
1. Select Pax
1. Open Login
1. Enter Email
1. Enter Password
1. Validate Account
1. Book
1. Assert that The booking has been confirmed
1. Go to Koala
1. Get Last Email Sent
1. Assert that email is a confirmation email

### bookingWhiteModuleWithCustomFieldsTfm2

[bookingWhiteModuleWithCustomFieldsTfm2.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/bookingmodule/BookingModuleTests.java#L181)

1. Open module page with a link(https://module.lafourchette.com/fr_FR/module/580225-8ab69)
1. Select pax, date and hour
1. Fill customer information
1. Assert that CF is displayed
1. Fill the customer CF
1. Clicks on Book
1. Assert that a confirmation email is received

## CalendarTests

### openADateOnCalendar

[openADateOnCalendar.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/CalendarTest.java#L44)

1. Login in Tfm3
1. Open Top Main Menu
1. Open Calendar main page
1. Select date

### quickCloseService

[quickCloseService.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/CalendarTest.java#L64)

1. Login in Tfm3
1. Open Top Main Menu
1. Open Calendar main page
1. Quick open service
1. Quick close service

### quickDisableOnlineReservations

[quickDisableOnlineReservations.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/CalendarTest.java#L88)

1. Login in Tfm3
1. Open Top Main Menu
1. Open Calendar main page
1. Quick enable an online reservation
1. Quick disable online reservation

### viewReservationsFromCalendarForAService

[viewReservationsFromCalendarForAService.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/CalendarTest.java#L23)

1. Login in Tfm3
1. Open Top Main Menu
1. Open Calendar main page
1. Select service
1. View reservation list

## CommunicationCustomizationTests

### templateModificationDemoTest

[templateModificationDemoTest.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/communicationscustomization/CommunicationCustomizationTests.java#L24)

1. Login in Tfm3
1. Open Top Main Menu
1. Open Side Menu
1. Open Communications Customization Page
1. Get Communications Types List
1. Get Type
1. Edit template 
1. Fill Section
1. Save Template Changes
1. Get Communications Types List
1. Get Type
1. Edit Template 
1. On Template Customization Page get text from section
1. Reset template
1. Save template changes
1. Assert that the edited section has the expected value

## CustomerInfoTests

### createNewCustomer

[createNewCustomer.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/CustomerInfoTests.java#L79)

1. Login in TFM3
1. Open the Side menu
1. Open Customer Info Page
1. Create a new customer
1. Enter the first name
1. Enter the last name
1. Select country code
1. Enter email
1. Select Language
1. Enter customer note
1. Confirm customer creation
1. Search Customer
1. Assert the customer's full name
1. Assert the customer's phone
1. Assert the customer's email

### customerDeletion

[customerDeletion.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/CustomerInfoTests.java#L155)

1. log in to TFM3
1. Open side menu
1. Select language English
1. Create a reservation
1. Select booking days from tomorrow
1. Select 2 Pax
1. Select Service dinner
1. Select Hour 18H00
1. Enter the First Name
1. Enter the Last Name
1. Enter Phone
1. Enter Email
1. Save
1. Search booking by first name and last name
1. Open Personal Information
1. Delete customer
1. Search booking by first name and last name
1. Assert the customer name is "Deleted customer"
1. Search booking "Deleted customer"
1. Cancel booking with reason

### customerExport

1. Login in TFM3
1. Open the Side menu
1. Open Customer Info Page
1. Click on Customer Export
1. Open notification menu
1. Download customer file
1. Assert that the notification message is "Customer export complete"

### customerImport

1. Login in TFM3
1. Open the Side menu
1. Open Customer Info Page
1. Click on Customer Import and Import the file "customer-import-qa.csv"
1. Assert that the notification message is "Customer import complete"

### verifyCustomerInformation

[verifyCustomerInformation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/CustomerInfoTests.java#L33)

1. Login in TFM3
1. Open the Side menu
1. Open Customer Info Page
1. Assert the customer's name
1. Assert the customer's phone
1. Assert the customer's email
1. Assert the customer's reservation
1. Assert Tfm Booking Status

### verifyEmptyCustomerList

[verifyEmptyCustomerList.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/CustomerInfoTests.java#L128)

1. Login in TFM3
1. Open the Side menu
1. Open Customer Info Page
1. Search Customer
1. Assert that the search result list is empty

## CustomReservationFieldsTests

### createReservationFields

[createReservationFields.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/customreservationfields/CustomReservationFieldsTests.java#L24)

1. Login in TFM3
1. Open the Side menu
1. Open custom reservation fields
1. Create new field
1. Enter question info
1. Select content type
1. Enter label
1. Select TheFork
1. Create
1. Get Field List
1. Get Field Item
1. Get question info
1. Assert that the question is the same
1. Unpublish field

## DrinkMenuTests

### addDrinksMenu

[addDrinksMenu.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/DrinksMenuTests.java#L17)

1. Login in TFM3
1. Open the Side menu
1. Open Drinks Menu Page
1. Enter Min Price Glass Of Wine
1. Enter Max Price Glass Of Wine
1. Enter Min Price Bottle Of Wine
1. Enter Max Price Bottle Of Wine
1. Enter Price For Still Water One Liter
1. Enter Price For Still Water Half Liter
1. Enter Min Price Glass Of Champagne
1. Enter Min Price Bottle Of Champagne
1. Enter Price Coffee
1. Confirm the Menu

## InventoryManagementTests

### chooseInventoryTimeslots

[chooseInventoryTimeslots.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/inventory/InventoryManagementTests.java#L35)

1. Login in TFM3
1. Open Top Main Menu
1. Open Side Menu
1. Open Advanced Settings Page
1. Manage Reservation With Times lots Of 15 Minutes
1. Save
1. Cancel the Manage Reservation
1. Open Top Main Menu
1. Create a Reservation
1. Select Booking Days From tomorrow
1. Select Pax 
1. Select Service Dinner
1. Select Hour 20:15
1. Enter the First Name
1. Enter the Last Name
1. Enter a Phone number
1. Enter Email
1. Save
1. Search Booking By First Name and Last Name
1. Update time slots to 30 min 
1. Cancel the reservation
1. Assert that the booking time

### inventoryCustomMealDuration

[inventoryCustomMealDuration.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/inventory/InventoryManagementTests.java#L109)

1. Login in Tfm3
1. Cancel all booking
1. Open the side menu
1. Logout in tfm3
1. Open a test restaurant page
1. Click on the book button
1. Select 2 pax
1. Select the first available date, service "dinner" and hour "19H00"
1. Fill the Email field with a known email (the account already exist) and Click on the Continue button
1. Confirm the booking
1. Login in Tfm3
1. Open notification menu
1. Search the booking by first name and last name
1. Edit the reservation
1. Select meal duration "2H00" and save
1. Open the side menu
1. Logout in tfm3
1. Open a test restaurant page
1. Click on the book button
1. Select 2 pax
1. Select the first available date, service "dinner" and hour "21H00"
1. Assert that the booking time is "21H00"

### averageMealByPartySize

[averageMealByPartySize.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/inventory/InventoryManagementTests.java#L187)

1. In WNG on the restaurant page (/restaurant/the-osiris-r538857):
1. Click on the book button
1. Complete the booking details  for 1 pax 
1. Click on the Continue button
1. Fill the Email field with a customer 1 known email
1. Confirm Booking
1. Reset browser 
1. In WNG on the restaurant page (/restaurant/the-osiris-r538857) 
1. Click on the book button for a second reservation
1. Complete the booking details  for 9 pax
1. Click on the Continue button
1. Fill the Email field with a customer 2 known email
1. Confirm Booking
1. Login in TFM3 with the restaurant
1. Follow notification by customer 1 full name
1. Edit reservation
1. Assert meal duration "90" minutes is selected on ReservationPage
1. Cancel changes on ReservationPage
1. Follow notification by customer 2 full name
1. Edit reservation
1. Assert meal duration "180" minutes is selected on ReservationPage
1. Update reservation date to "current day"
1. Change meal duration to "150"
1. Save changes
1. Cancel both reservations

## InvoicesTests

### invoicesIframeTest

[invoicesIframeTest.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/invoices/InvoicesTests.java#L23)

1. Login in TFM3
1. Open Top Main Menu
1. Open Side Menu
1. Open Invoices Page
1. Assert that Invoices page title is displayed

## LanguageChangeTests

### changeTfmLanguage

[changeTfmLanguage.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/language/LanguageChangeTests.java#L24)

1. Login in TFM3
1. Open Top Main Menu
1. Open Side Menu
1. Select Language
1. Assert the language <Language> is displayed on tfm

## PhotoTests

### addPhotos

[addPhotos.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/photos/PhotoTests.java#L24)

1. Login in TFM3
1. Open Top Main Menu
1. Open Side Menu
1. Open Photos Page
1. Delete All Photos
1. Upload Image
1. Assert that the photo is displayed in the list

## PresetMenuTests

### createPresetMenuFromScratchOfflineReservation

[createPresetMenuFromScratchOfflineReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/PresetMenusTests.java#L311)

1. Login in TFM3
1. Create a reservation
1. Select booking day from today
1. Select pax
1. Select service
1. Select hour
1. Enter the first name
1. Enter the last name
1. Enter email
1. Add custom preset menu
1. Enter the custom preset menu price
1. Get course list
1. Assert That the number of courses is 3 by default
1. Preset menu course list
1. Enter dish name Starter
1. Enter dish name Main course
1. Enter dish name Dessert
1. Enter custom preset menu note
1. Save custom preset menu for a new reservation
1. Assert on the Create reservation page whether the menu has been added
1. Send email and save
1. Assert the reservation details and preset menu on the booking item
1. logout
1. Open the email on koala
1. get last received menu email
1. Assert the preset menu details on the email
1. Login back in TFM3
1. Select the next day
1. Select service
1. Booking list
1. Search booking by first name and last name
1. Edit booking
1. Edit custom preset menu
1. Enter the custom preset menu price
1. Save custom preset menu for edit reservation
1. Save reservation
1. Search booking by first name and last name
1. Assert whether the custom preset menu price has been updated on the booking item
1. Send preset menu by email
1. Logout
1. Get last received menu email
1. Assert the preset menu details on the email after the update
1. Login back in TFM3
1. Select the next day
1. Select service
1. Booking list
1. Search booking by first name and last name
1. Edit booking
1. Delete custom preset menu
1. Save
1. Booking list
1. Search booking by first name and last name
1. Assert whether the custom preset menu has been deleted
1. Cancel booking with reason

### createPresetMenuFromScratchOnlineReservation

[createPresetMenuFromScratchOnlineReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/PresetMenusTests.java#L217)

1. Open the Restaurant Page
1. Click on the book button
1. Select 2 pax
1. Select the first available date, service, and hour
1. Click continue
1. Enter email
1. Continue to booking customer info
1. Confirm booking
1. Login in TFM3
1. Open notification menu
1. Get notification by first name and last name
1. Accept
1. Get selected booking in the list
1. Edit booking
1. Add custom preset menu
1. Enter the custom preset menu price 
1. Get course list
1. Assert That the number of courses is 3 by default
1. Preset menu course list
1. Enter dish name Starter
1. Enter dish name Main course
1. Enter dish name Dessert
1. Enter custom preset menu note
1. Save custom preset menu for a new reservation
1. Assert on the Create reservation page whether the menu has been added
1. Send an email and save
1. Assert the reservation details and preset menu on the booking item
1. logout
1. Open the email on koala
1. get last received menu email
1. Assert the preset menu details on the email
1. Login back in TFM3
1. Select the next day
1. Select service
1. Booking list
1. Search booking by first name and last name
1. Edit booking
1. Edit custom preset menu
1. Enter the custom preset menu price
1. Save custom preset menu for edit reservation
1. Save reservation
1. Search booking by first name and last name
1. Assert whether the custom preset menu price has been updated on the booking item
1. Send preset menu by email
1. Logout
1. Get last received menu email
1. Assert the preset menu details on the email after update
1. Login back in TFM3
1. Select the next day
1. Select service
1. Booking list
1. Search booking by first name and last name
1. Edit booking
1. Delete custom preset menu
1. Save
1. Booking list
1. Search booking by first name and last name
1. Assert whether the custom preset menu has been deleted
1. Cancel booking with reason

### createPresetMenuFromTemplateOnlineReservation

[createPresetMenuFromTemplateOnlineReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/PresetMenusTests.java#L393)

1. Open the Restaurant Page
1. Click on the book
1. Select 2 pax
1. Select the first available date, service, and hour
1. Click continue
1. Enter email
1. Continue to booking customer info
1. Confirm booking
1. Login in TFM3
1. Open notification menu
1. Get notification by first name and last name
1. Accept
1. Get selected booking in the list
1. Edit booking
1. Add custom preset menu
1. Select the preset menu template 
1. Save custom preset menu for an edit reservation
1. Assert on the edit reservation page whether the menu has been added
1. Send an email and save
1. Assert the reservation details and preset menu on the booking item
1. logout
1. Open the email on koala
1. get last received menu email
1. Assert the preset menu details on the email
1. Login back in TFM3
1. Select the next day
1. Select service
1. Booking list
1. Search booking by first name and last name
1. Open preset menu link
1. Assert the preset menu details on the dialog box
1. Cancel booking with reason

### presetMenuCreationAndDeletion

[presetMenuCreationAndDeletion.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/PresetMenusTests.java#L73)

1. Login in TFM3
1. Open Side menu 
1. Open Preset Menu page
1. Create new preset menu
1. Select preset menu type "Generic preset menu"
1. Enter preset Menu name: "QA MENU"
1. Enter Price
1. Enter Starter, Main Course and Dessert Name
1. Add dish to each section and enter there names
1. Clicks on Next to go to Preset menu validity page
1. Enable Preset Menu available during reservation process
1. Submit 
1. Assert that the Preset menu has been added
1. Assert "Bookable for online reservation" is visible
1. Open restaurant page on WNG
1. Assert on Menu section that Preset menu "QA MENU" is Present 
1. Clicks on Book
1. Select pax, day and service
1. Assert that Preset menu "QA MENU" is displayed on offer section
1. Confirm booking
1. Assert that received email contains preset-menu « QA MENU »
1. Login in TFM3 and open Preset Menu page
1. Select created Preset Menu "QA MENU"
1. Unpublish menu 
1. Enable included expired preset menu
1. Delete created preset menu "QA MENU"
1. Assert that the menu "QA MENU" has been deleted
1. Open restaurant page on WNG
1. Clicks on Book
1. Select pax, day and service
1. Assert that Preset menu "QA MENU" is not displayed on offer section

### presetMenuEdition

[presetMenuEdition.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/PresetMenusTests.java#L142)

1. Login in Tfm3
1. Open Top Main Menu
1. Open Side Menu
1. Open Present Menu Page
1. Get the preset menu list
1. Get menu by name
1. Edit preset menu
1. Select menu type
1. Enter menu name
1. Enter menu price
1. Include drinks
1. Open preset menu validity page
1. Get service section list
1. Select service
1. Select All
1. Submit preset menu
1. Get the preset menu list
1. Get menu by name
1. Assert preset menu name
1. Assert preset menu price
1. Assert preset menu type

### nonBookablePresetMenuCreationAndDeletion

[nonBookablePresetMenuCreationAndDeletion.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/PresetMenusTests.java#L266)

1. Login in TFM3
1. Open Side menu 
1. Open Preset Menu page
1. Create new preset menu
1. Select preset menu type "Generic preset menu"
1. Enter preset Menu name: "QA MENU"
1. Enter Price
1. Enter Starter, Main Course and Dessert Name
1. Add dish to each section and enter there names
1. Clicks on Next to go to Preset menu validity page
1. Disable Preset Menu available during reservation process
1. Submit 
1. Assert that the Preset menu has been added
1. Assert "Bookable for online reservation" is not visible
1. Open restaurant page on WNG
1. Assert on Menu section that Preset menu "QA MENU" is Present 
1. Clicks on Book
1. Select pax, day and service
1. Assert that Preset menu "QA MENU" is NOT displayed on offer section
1. Login in TFM3 and open Preset Menu page
1. Select created Preset Menu "QA MENU"
1. Unpublish menu 
1. Enable included expired preset menu
1. Delete created preset menu "QA MENU"
1. Assert that the menu "QA MENU" has been deleted

### forcedMenuCreationAndDeletion

[forcedMenuCreationAndDeletion.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/PresetMenusTests.java)

1. Login in TFM3
1. Open Side menu
1. Open Preset Menu page
1. Make sure that no Preset menus are already created
1. Create new preset menu
1. Select preset menu type "Generic preset menu"
1. Enter preset Menu name: "QA FORCED MENU"
1. Enter Price
1. Enter Starter, Main Course and Dessert Name
1. Add dish to each section and enter there names
1. Click on Next to go to Preset menu validity page
1. Enable Preset Menu available during reservation process
1. Enable the Preset menu for all services only on Saturday and Sunday
1. Activate the checkbox : ‘Hide the standard ‘à la carte’ proposition and other offers when this preset menu is available (imposed preset menu)’
1. Click on Submit
1. Assert that the Preset menu has been added
1. Assert "Bookable for online reservation" is visible
1. Open restaurant page on WNG
1. Assert on Menu section that Preset menu "QA FORCED MENU" is Present
1. Clicks on Book
1. Select pax, day (not Saturday and not Sunday) and service
1. Assert that Preset menu "QA FORCED MENU" is not displayed on offer section and that ‘make a reservation without a special offer’ offer is available
1. Select pax, day (Saturday or Sunday) and service
1. Assert that only the Preset menu "QA FORCED MENU" is displayed on offer section (‘make a reservation without a special offer’ offer is not available)
1. Confirm booking
1. Assert that received email contains preset-menu « QA FORCED MENU »
1. Login in TFM3 and open Preset Menu page
1. Select created Preset Menu "QA FORCED MENU"
1. Unpublish menu
1. Enable included expired preset menu
1. Delete created preset menu "QA FORCED MENU"
1. Assert that the menu "QA FORCED MENU" has been deleted
1. Open restaurant page on WNG
1. Clicks on Book
1. Select pax, day (Sunday or Saturday) and service
1. Assert that Preset menu "QA FORCED MENU" is not displayed on offer section and that ‘make a reservation without a special offer’ offer is available

## PromotionsTests

### createPromotion

[createPromotion.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/promotions/PromotionsTest.java#L46)

1. Login in TFM3
1. Open Side menu 
1. Open Promotions
1. Get the promotion number before creating a new promotion
1. Create New promotions 
1. Select offer discount rate "40%"
1. Set promotion on all date : select Schedule Always
1. Select offer service "Breakfast"
1. Disable offer service "Lunch"
1. Disable offer service "Dinner"
1. Unselect All days for offer service "Breakfast"
1. Select "Sunday"
1. Enter "15" covers for Sunday
1. Select Minimum Reservation Limit : "5"
1. Select Maximum Reservation Limit : "15"
1. Publish promotion
1. Assert that the promotion has been added 
1. Unpublished the promotion
1. Select include expired promotions
1. Delete promotion

### createAndDeletePromotion

[createAndDeletePromotion.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/promotions/PromotionsTest.java#L106)

1. Login in TFM3
1. Open Side menu 
1. Open Promotions 
1. Create New promotions 
1. Select offer discount rate "30%"
1. Set promotion on specific date : start date "tomorrow"
1. Select offer service "Dinner"
1. Publish promotion
1. Assert that the offer "30% has been added
1. On WNG restaurant page Clicks on book
1. Select pax : 2, Select day : "tomorrow", Select service : "Dinner" 
1. Assert that the offer "30%" is enabled on the offer section
1. Confirm booking
1. Assert that received email contains offer « 30% »
1. Login in TFM3 and open Promotion page
1. Select created offer "30%"
1. Unpublish offer
1. Assert on WNG that the offer "30%" is not enabled 
1. On TFM enable included expired promotions
1. Delete created offer "30%"
1. Assert that the offer "30%" has been deleted
1. Assert On WNG, on booking funnel that the offer "30%" has been deleted 

### editAnOffer

[editAnOffer.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/promotions/PromotionsTest.java#L229)

1. Login in TFM3
1. Open Side menu 
1. Open Promotions page
1. Open Promotions 
1. Select the edited offer 
1. Edit offer
1. Select new(different than current one)  "30%" offer discount rate 
1. Select offer service "Lunch"
1. Save changes
1. Assert that the offer has been updated to "30%" 
1. On WNG restaurant page Clicks on book
1. Select pax : 2, Select day : "tomorrow", Select service : "Lunch" 
1. Assert that the edited offer "30%" is enable on the service
1. Confirm booking
1. Assert that received email contains the edited offer

### offerHistory

[offerHistory.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/promotions/PromotionsTest.java#L321)

1. Login in TFM3
1. Open Side menu 
1. Open Promotions
1. Create New promotions 
1. Select offer discount rate "50%"
1. Select Schedule to specific period
1. Select Initial Date From Today
1. Select Final Date From Today
1. Disable offer service "Breakfast"
1. Disable offer service "Lunch"
1. Select offer service "Dinner"
1. Publish promotion
1. LogOut on TFM3
1. Open restaurant "Special offer"
1. Click on book
1. Select pax "4"
1. Select day from today
1. Select service "Dinner"
1. Select first available hour
1. Assert that the offer 50% is enabled on the offer section
1. Select first available discount offer
1. Continue on booking not logged in
1. Enter email
1. Continue to booking customer info
1. Confirm booking
1. Login in TFM3
1. Open Side menu 
1. Open Promotions
1. Edit promotion with discount rate "50%"
1. Select discount rate "30%"
1. Save promotion
1. Assert that the promotion has been updated
1. Open booking main page
1. Select next day and select service "Dinner"
1. Searching booking with first name and last name
1. Assert that the reservation includes the offer information
1. Cancel booking with reason "asked by customer"
1. Open Side menu 
1. Open Promotions
1. Unpublished the promotion
1. Select include expired promotions
1. Delete promotion

## ReservationListTests

### reservationList

[reservationList.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservationlist/ReservationListTests.java)

1. Login in TFM3
1. Open Side menu 
1. Open Reservation List
1. Assert that the reservation list preview is present
 
## NotificationsManagementTests

### interactWithNotificationOnlineGroupReservation

[interactWithNotificationOnlineGroupReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/NotificationsManagementTests.java)

1. Open a test restaurant page
1. Click on the book button
1. Select 13 pax
1. Select next date, service dinner, first available hour, and no offer
1. Click continue
1. Enter email
1. Confirm the booking
1. Assert the customer receives a pending confirmation email
1. Assert the restaurant receives an email with the subject "New group request"
1. Login in Tfm3
1. Follow notification by customer name
1. Accept the request
1. Assert reservation status is «Reserved »
1. Open WNG home page
1. Login in User Space
1. Open My reservations
1. Cancel last customer reservation
1. Login in Tfm3
1. Follow notification by customer name
1. Assert reservation status is «Canceled »
1. Assert the restaurant receives an email with the subject "Reservation canceled,......"

### interactWithNotificationOnlineReservation

[interactWithNotificationOnlineReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/NotificationsManagementTests.java)

1. Open a test restaurant page
1. Click on the book button
1. Select 2 pax
1. Select next date, service dinner, first available hour, and no offer
1. Click continue
1. Enter email
1. Confirm the booking
1. Assert the customer receives a confirmation email
1. Assert the restaurant receives a new reservation email
1. Login in Tfm3
1. Follow notification by customer name
1. Assert reservation status is «Reserved »
1. Open WNG home page
1. Login in User Space
1. Open My reservations
1. Cancel last customer reservation
1. Login in Tfm3
1. Follow notification by customer name
1. Assert reservation status is «Canceled »

## ReservationManagementTests

### createTfmReservation

[createTfmReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationManagementTests.java)

1. Login in TFM3
1. Open Top Main Menu
1. Create a Reservation
1. Select booking days from today
1. Select Pax
1. Select Hour
1. Enter Table Information
1. Enter Note About This Reservation
1. Enter First Name
1. Enter Last Name
1. Enter Phone
1. Enter Email
1. Enter Customer Note
1. Save
1. Assert that the Customer has Status
1. Assert that the Customer has booking time
1. Assert the Customer note
1. Assert the Customer reservation note

### cancelTfmReservation

[cancelTfmReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationManagementTests.java)

1. Login in Tfm3
1. Open Top Main Menu
1. Create a Reservation
1. Select Booking Days From Today
1. Select Pax
1. Select Service
1. Select Hour
1. Enter First Name
1. Enter Last Name
1. Enter Phone Number
1. Save
1. Search Booking By First Name And Last Name
1. Cancel Booking
1. Get Status
1. Assert the customer booking has been canceled on TFM
1. Go to Koala
1. Get Last Email Sent
1. Assert that the email is a cancellation email

### groupBookingDeclination

[groupBookingDeclination.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationManagementTests.java)

1. Create group booking through thefork-api
1. Accepting a group reservation on TFM3
1. Login in Tfm3
1. Open Top Main Menu
1. Open Booking Main Page
1. Select the next day
1. Select Service Dinner
1. Search Booking By First Name and Last Name
1. Get the status which should be to confirm
1. Decline group reservation
1. Go to Koala
1. Assert the email is a declination email

### groupBookingConfirmation

[groupBookingConfirmation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationManagementTests.java)

1. Delete all reservation
1. Create Reservation through thefork-api
1. Accepting a group reservation on TFM3
1. Login in Tfm3
1. Open Top Main Menu
1. Open Booking Main Page
1. Select the next day
1. Select Service Dinner
1. Search Booking By First Name and Last Name
1. Get the status which should be to confirm
1. Accept group reservation
1. Go to Koala
1. Assert the customer has the status
1. Assert the email is a confirmation email
1. Login in Tfm3
1. Open Top Main Menu
1. Open Booking Main Page
1. Select next day
1. Select Service Dinner
1. Search Booking By First Name and Last Name
1. Cancel By Other Type

### editOfflineReservation

[editOfflineReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationManagementTests.java)

1. Login in TFM3
1. Open Top Main Menu
1. Create a reservation
1. Select booking day from today
1. Select pax
1. Select service
1. Select hour
1. Enter the first name
1. Enter last name
1. Enter the phone number
1. Enter email
1. Save
1. Select service
1. Search booking by first name and last name
1. Edit booking
1. Select a new booking day
1. Select new pax
1. Select new service
1. Select new hour
1. Save
1. Assert booking status is reserved

### editOnlineReservation

[editOnlineReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationManagementTests.java)

1. Create reservation through thefork-api
1. Edit reservation on TFM3
1. Login in Tfm3
1. Click Next Day
1. Open Top Main Menu
1. Open Notification Menu
1. Get Notification
1. Get Selected Booking In List
1. Edit Booking
1. Select new pax
1. Select Service Lunch
1. Save
1. Assert the booking status

### optinAndAllergiesCustomerCard

[optinAndAllergiesCustomerCard.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationManagementTests.java)

1. Delete All reservation through TFM API
1. Login in Tfm3
1. Create Reservation
1. Select day tomorrow
1. Select pax 2
1. Select hour 13h00
1. Enter FirstName, lastName, phoneNumber, and email
1. Add more information
1. Select Allergies PEANUT
1. Check Opt-in receive emails and SMS
1. Save added information
1. Save 
1. Search booking by firstName and lastName
1. Edit Reservation
1. See more information
1. Assert the Allergies value
1. Assert that opt-in checkBox is checked
1. Uncheck opt-in receive emails and SMS checkbox
1. Save edited information
1. Save
1. Search booking by firstName and lastName
1. Edit Reservation
1. See more information
1. Assert that opt-in checkBox is unchecked

## ReservationStatusManagementTests

### changeStatusOfBooking

[changeStatusOfBooking.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationStatusManagementTests.java)

1. Create a reservation
1. Select booking day
1. Select booking hour
1. Select booking pax
1. Enter the First Name
1. Enter the Last Name
1. Enter a phone number
1. Enter Email
1. Save Reservation
1. Get the customer booking from the Main page
1. Set the customer booking status as arrived
1. Assert the customer booking status is "arrived"
1. Get the customer booking from the Main page
1. Set the customer booking status as left
1. Assert the customer booking status is left
1. Get the customer booking from the Main page
1. Set the customer booking status as reserved
1. Assert the customer booking status is reserved
1. Get the customer booking from the Main page
1. Cancel booking

### changeStatusOfBookingToNoShow

[changeStatusOfBookingToNoShow.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationStatusManagementTests.java)

1. Create a reservation
1. Select booking day
1. Select booking hour
1. Select booking pax
1. Enter the First Name
1. Enter the Last Name
1. Enter the phone number
1. Enter Email
1. Save Reservation
1. Get the customer booking from the Main page
1. Set the customer booking status as no show
1. Assert the customer booking status is no show
1. Get the customer booking from the Main page
1. Cancel booking

### reconfirmBookingFromEmail

[reconfirmBookingFromEmail.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationStatusManagementTests.java)

1. Login in Tfm3
1. Create Reservation
1. Select day tomorrow
1. Select pax 2
1. Select hour 12h00
1. Enter FirstName, lastName, phoneNumber, and email
1. Save 
1. Select service lunch
1. Search booking by firstName and lastName
1. Ask for reconfirmation
1. Enable email reconfirmation
1. Click confirm
1. Open the side menu
1. Logout
1. Open koala
1. Get the last email
1. Assert that the email subject does correspond to a reconfirmation email
1. Open the email
1. Open reconfirmation reservation link
1. Assert that the reservation was reconfirmed through the mail link
1. Login back in Tfm3
1. Click the next day
1. Select service lunch
1. Search booking by firstName and lastName
1. Assert reservation status is « Reconfirmed »

### verifyBookingReconfirmationStatus

[verifyBookingReconfirmationStatus.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/reservations/ReservationStatusManagementTests.java)

1. Login in Tfm3
1. Create a Reservation
1. Select booking days from today
1. Select Pax
1. Select Hour
1. Enter Table Information
1. Enter Note About This Reservation
1. Enter First Name
1. Enter Last Name
1. Enter Phone
1. Enter Email
1. Enter Customer Note
1. Save
1. Select Service
1. Ask For Reconfirmation
1. Enable Email Reconfirmation
1. Confirm
1. Assert the booking status

## RestaurantListingTest

### completeRestaurantPresentation

[completeRestaurantPresentation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/RestaurantListingTest.java#L18)

1. Login in Tfm3
1. Open Top Main Menu
1. Create a Reservation
1. Select Booking Days From Today
1. Select Pax
1. Select Service
1. Select Hour
1. Enter First Name
1. Enter the Last Name
1. Enter Phone Number
1. Save
1. Ask for reconfirmation
1. Opening koala to validate the email
1. Assert that the email is a reconfirmation email
1. Assert that the reservation was reconfirmed through the mail link
1. Assert the booking status

## RestaurantSwitchTest

### restaurantSwitch

[restaurantSwitch.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/restaurantswitch/RestaurantSwitchTest.java)

1. Login in Tfm3
1. Switch to Restaurant 1 in case Restaurant 2 is displayed
1. Open Top Main Menu
1. Create a Reservation
1. Select Booking Days From Today
1. Select Pax
1. Select Service
1. Select Hour
1. Enter First Name
1. Enter the Last Name
1. Enter Phone Number
1. Save
1. Switch to restaurant 2
1. Assert that booking list is empty
1. Switch to restaurant 1
1. Get customer name from booking list
1. Assert that the customer name in the list is the expected one
1. Search booking for customer
1. Cancel booking

## SearchTests

### searchCustomerDemoTest

[searchCustomerDemoTest.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/search/SearchTests.java)

1. Login in Tfm3
1. Switch to Restaurant 1 in case Restaurant 2 is displayed
1. Open Top Main Menu
1. openSearchAutocomplete
1. Enter customer info
1. Click on autoComplete
1. Search customer results List
1. Get first customer
1. Open customer details

### searchReservationDemoTest

[searchReservationDemoTest.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/search/SearchTests.java)

1. Login in Tfm3
1. Switch to Restaurant 1 in case Restaurant 2 is displayed
1. Open Top Main Menu
1. openSearchAutocomplete
1. Enter customer info
1. Click on autoComplete
1. Search reservation results List
1. Get first reservation
1. Edit booking

## ServiceTests

### createAndDeleteService

[createAndDeleteService.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/RestaurantListingTest.java#L39)

1. log in to TFM3
1. Click the Restaurant set up menu on the side menu and click on services.
1. Delete all the created services
1. Click on Create New Service.
1. Enter the service name as "Service-test".
1. Set the service to be active always.
1. Set the service start time and end time.
1. Set the last guest arrival time.
1. Click on next.
1. Select Do not assign bookings to the table.
1. Enter the number of seats.
1. Set the average meal duration and click on next.
1. Enable online reservations.
1. Set the minimum and maximum pax for the online reservations.
1. Enable group reservations.
1. Set the minimum and maximum pax for group reservations.
1. Click on next and publish the service.
1. Assert the newly created service is Present
1. Delete the newly created service

### createServiceNote

[createServiceNote.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/RestaurantListingTest.java#L175)

1. Login to TFM3
1. Delete all services notes
1. Open Calendar service menu
1. Create a note
1. Enter service note
1. Enable important note
1. Select period always
1. Select specific service
1. Enable lunch service
1. Enable dinner service
1. Click save
1. Assert the number of notes
1. Assert that the note content are the same

### editService

[editService.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/RestaurantListingTest.java#L115)

1. Login to TFM3
1. Open the side menu
1. Open service page
1. Get a service item
1. Edit service item
1. Enter the service name
1. Select service startTime and EndTime
1. Select date "tomorrow" or "day after tomorrow"
1. Check all day of week
1. Go to the review and publish the page and click on save
1. Assert the edited service is present in the list

### serviceReservation

[serviceReservation.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/RestaurantListingTest.java#L344)

1. log in to TFM3
1. Open the side menu
1. Open service page
1. Delete service if is present
1. Create a new service
1. Enter the service name
1. Select service startTime and EndTime
1. Select the last guest arrival time
1. Select service schedule always
1. Click next
1. Click on "do not assign bookings to table"
1. Enter the number of seats
1. Select average meal duration "30 min"
1. Check all day of week
1. Open the "review and publish page" and click on save
1. Assert the service is the same
1. Open booking MainPage
1. Create a reservation
1. Set booking days from today
1. Set pax
1. Select booking service
1. Set the hour
1. Set customer information (first name, last name, phone number & email)
1. Confirm the reservation
1. Open the side menu
1. Open service page
1. Get service list
1. Get service item by name
1. Delete service item

### verifyServiceCreationAndClosure

[verifyServiceCreationAndClosure.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/RestaurantListingTest.java#L233)

1. Login in TFM3
1. Open Side Menu
1. Open Services Page
1. Create a new service
1. Check if the service is created
1. Assert that the service is displayed in the list
1. logout
1. Navigate to WNG to check if the timeslot of the service is available
1. Assert if the service is enabled
1. Go to Tfm3 and close the service
1. Check if the service is closed on the booking main page on TFM3
1. Go back to WNG to check if the service is not available anymore
1. Assert that whether the service is disabled on WNG on the timeslot

## UserManagementTests

### createUser

[createUser.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/UserManagementTests.java#L34)

1. Login in TFM3
1. Open the Side menu
1. Open Users page
1. Create New user
1. Enter the first name
1. Enter the last name
1. Enter email
1. Select country code
1. Enter the phone number
1. Enter password
1. Confirm password
1. Select role
1. Create User
1. Get User
1. Click on change password
1. Get User
1. Click on edit user
1. Set Role
1. Get User
1. Click on "set role"
1. Get User
1. Delete user

### createAdministratorUser

[createAdministratorUser.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/UserManagementTests.java#L98)

1. Login in TFM3
1. Open Side menu
1. Open Users page
1. Delete all users
1. Create New user
1. Enter the first name
1. Enter the last name
1. Enter email
1. Select country code
1. Enter phone number
1. Enter password
1. Confirm password
1. Select role
1. Click Create
1. Open the side menu
1. Logout
1. Login with new user Administrator in TFM3
1. Open the side menu
1. Open users page
1. Assert that customer has access to the user's page
1. Assert that customer is ADMIN  

### createManagerUser

[createManagerUser.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/UserManagementTests.java#L162)

1. Login in TFM3
1. Open the Side menu
1. Open Users page
1. Delete all users
1. Create New user
1. Enter first name
1. Enter last name
1. Enter email
1. Select country code
1. Enter phone number
1. Enter password
1. Confirm password
1. Select role
1. Click Create
1. Open the side menu
1. Logout
1. Login with new user Manage in TFM3
1. Open the side menu
1. Open users page
1. Assert that customer has no access to the Invoice menu
1. Open booking main page 
1. Open restaurant account menu
1. Open account manage page
1. Assert that customer is MANAGE  

### createWaiterUser

[createWaiterUser.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/UserManagementTests.java#L214)

1. Login in TFM3
1. Open Side menu
1. Open Users page
1. Delete all users
1. Create New user
1. Enter first name
1. Enter the last name
1. Enter email
1. Select country code
1. Enter the phone number
1. Enter password
1. Confirm password
1. Select role
1. Click Create
1. Open the side menu
1. Logout
1. Login with new user Waiter in TFM3
1. Open the side menu
1. Open users page
1. Assert that customer has no access to the Invoice menu
1. Open booking main page 
1. Open restaurant account menu
1. Open account manage page
1. Assert that customer is WAITER

## UserProfileTests

### editUserProfile

[editUserProfile.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/users/UserProfileTests.java)

1. Login in TFM3
1. On top main menu open Restaurant account menu
1. Open Manage Account Page
1. Update first name
1. Update last name
1. Update phoneNumber
1. Save
1. Assert whether the user name has been updated on the top main menu
1. On top main menu open Restaurant account menu
1. Open Restaurant Account Menu
1. Open Manage Account Page
1. Assert whether the user details have been updated

### changePassword

[changePassword.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/users/UserProfileTests.java)

1. Login in TFM3
1. On top main menu open Restaurant account menu
1. Open Manage Account Page
1. Change Password to new one
1. Enter Password
1. Save to change password
1. Login with the updated password
1. Assert that the user name is the same
1. On top main menu open Restaurant account menu
1. Open Manage Account Page
1. Change Password to old one
1. Enter Password
1. Save to change Password

## WalkInTests

### newWalkIn

[newWalkIn.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/WalkInTests.java#L36)

1. Login in TFM3
1. Open Top Main Menu
1. Create WalkIn
1. Select Meal Duration
1. Select Pax
1. Enter Email
1. Enter the First Name
1. Enter the Last Name
1. Enter Restaurant Note
1. Enter Table
1. Save
1. Assert that the booking status is Arrived
1. Assert the email
1. Assert the note
1. Assert the number of pax
1. Assert the table name

## WalkMeTests

### walkMe

[walkMe.java](https://github.com/lafourchette/e2e-web-tests/blob/master/src/test/java/tfm/WalkMeTests.java#L20)

1. Login in TFM3
1. Click the WalkMe button
1. Assert that the WalkMe modal is displayed