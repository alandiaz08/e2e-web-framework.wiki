## Table of Contents

1. [AbstractUserInformationPage](#AbstractUserInformationPage)
1. [AlaCarteMenuDish](#AlaCarteMenuDish)
1. [AlaCarteMenuDishEditable](#AlaCarteMenuDishEditable)
1. [AlaCarteMenuEdit](#AlaCarteMenuEdit)
1. [AlaCarteMenuSection](#AlaCarteMenuSection)
1. [AlaCarteMenuSectionEditable](#AlaCarteMenuSectionEditable)
1. [AlaCarteMenuSectionList](#AlaCarteMenuSectionList)
1. [AlaCarteMenuSectionEditableList](#AlaCarteMenuSectionEditableList)
1. [AskForReconfirmationModal](#AskForReconfirmationModal)
1. [BookingModuleHeader](#BookingModuleHeader)
1. [BookingModulePopUp](#BookingModulePopUp)
1. [CalendarServiceMenu](#CalendarServiceMenu)
1. [CalendarDay](#CalendarDay)
1. [CalendarDateActions](#CalendarDateActions)
1. [CalendarMonth](#CalendarMonth)
1. [CalendarNavigator](#CalendarNavigator)
1. [CalendarMonthYearPicker](#CalendarMonthYearPicker)
1. [CalendarServiceActions](#CalendarServiceActions)
1. [CommsTypeItem](#CommsTypeItem)
1. [CommsTypeList](#CommsTypeList)
1. [CustomerDetailsEdit](#CustomerDetailsEdit)
1. [CustomerDetailsInfo](#CustomerDetailsInfo)
1. [CustomerDetailsStatistic](#CustomerDetailsStatistic)   
1. [CustomerInfoSearch](#CustomerInfoSearch)
1. [CustomerResultsItem](#CustomerResultsItem)
1. [CustomerResultList](#CustomerResultList)
1. [DayAndPaxEditor](#DayAndPaxEditor)
1. [DayPicker](#DayPicker)
1. [FieldDetailForm](#FieldDetailForm)
1. [FieldDisplayForm](#FieldDisplayForm)
1. [FieldManageRestaurants](#FieldManageRestaurants)
1. [FieldList](#FieldList)
1. [FieldItem](#FieldItem)
1. [FilterByCreationDate](#FilterByCreationDate)
1. [FilterByCustomers](#FilterByCustomers)  
1. [ImportCustomer](#ImportCustomer)
1. [ImportCustomersReport](#ImportCustomersReport)
1. [ModuleLogin](#ModuleLogin)
1. [NotificationItem](#NotificationItem)
1. [NotificationList](#NotificationList)
1. [NotificationMenu](#NotificationMenu)
1. [PhotoItem](#PhotoItem)
1. [PhotoList](#PhotoList)
1. [PresetMenuCourseItem](#PresetMenuCourseItem)
1. [PresetMenuCourseList](#PresetMenuCourseList)   
1. [PresetMenuItem](#PresetMenuItem)
1. [PresetMenuList](#PresetMenuList)
1. [PromotionForm](#PromotionForm)
1. [PromotionItem](#PromotionItem)
1. [PromotionList](#PromotionList)
1. [ReservationDate](#ReservationDate)
1. [ReservationDetailsForm](#ReservationDetailsForm)
1. [ReservationDetailsSidebar](#ReservationDetailsSidebar)
1. [ReservationHour](#ReservationHour)
1. [ReservationPax](#ReservationPax)
1. [ReservationListMainColumns](#ReservationListMainColumns)
1. [ReservationListExtraRows](#ReservationListExtraRows)
1. [ReservationListEditForm](#ReservationListEditForm)
1. [ReservationService](#ReservationService)
1. [ServiceItem](#ServiceItem)
1. [ServiceList](#ServiceList)
1. [ServiceWizard](#ServiceWizard)
1. [ServiceDetailsForm](#ServiceDetailsForm)
1. [ServiceSeatsAvailableForm](#ServiceSeatsAvailableForm)
1. [ServiceSettings](#ServiceSettings) 
1. [ServicesSectionList](#ServicesSectionList)
1. [ServicesSectionItem](#ServicesSectionItem)
1. [ServiceOnlineAvailabilityForm](#ServiceOnlineAvailabilityForm)
1. [ServiceReviewAndPublishForm](#ServiceReviewAndPublishForm)
1. [SideMenu](#SideMenu)
1. [TfmBookingItem](#TfmBookingItem)
1. [TfmBookingList](#TfmBookingList)
1. [TfmPagination](#TfmPagination)   
1. [TfmTelephoneField](#TfmTelephoneField)
1. [TopMainMenu](#TopMainMenu)
1. [UserInformation](#UserInformation)
1. [UserManagementList](#UserManagementList)
1. [UserManagementItem](#UserManagementItem)

## AbstractUserInformationPage

* submit()
* cancel()

## AlaCarteMenuDish

![AlaCarteMenuDish](images/tfm3/AlaCarteMenuDish.png)

* getName()
* getDescription()
* getPrice()

## AlaCarteMenuDishEditable

![AlaCarteMenuDishEditable](images/tfm3/ALaCarteMenuDishListEditable.png)

* setName(dishName)
* setDescription(description)
* setPrice(String price)
* getName()
* getDescription()
* getPrice()
* remove()

## AlaCarteMenuEdit

![AlaCarteMenuEdit](images/tfm3/ALaCarteMenuEdit.png)

* aLaCarteMenuSectionList()
* addNewSection()
* save()
* cancel()

## AlaCarteMenuSection

![AlaCarteMenuSection](images/tfm3/ALaCarteMenuSection.png)

* getSectionName()
* editSection()
* getNumberOfDish()
* getDish(index)
* getDish(dishName)

## AlaCarteMenuSectionEditable

![AlaCarteMenuSectionEditable](images/tfm3/ALaCarteMenuSectionEditable.png)

* getSectionName()
* setSectionName(sectionName)
* addNewDish()
* deleteSection()
* getNumberOfDishes()
* getDish(index)
* getDish(dishName) 

## AlaCarteMenuSectionList

![AlaCarteMenuSectionList](images/tfm3/AlaCarteMenuSectionList.png)

* getNumberOfSections()
* getSectionName(name)
* getSection(index)

## AlaCarteMenuSectionEditableList

![AlaCarteMenuSectionEditableList](images/tfm3/ALaCarteMenuSectionListEditable.png)

* getSection(int index)
* getSection(String sectionName)
* getNumberOfSections()

## AskForReconfirmationModal

* checkReconfirmByEmail()
* uncheckReconfirmByEmail()
* checkReconfirmBySms()
* uncheckReconfirmBySms()
* setEmail(string)
* setPhoneNumber(string)
* confirm()

## BookingModuleHeader

![BookingModuleHeader](images/tfm3/BookingModuleHeader.png)

* getRestaurantName()
* getRestaurantAddress()

## BookingModulePopUp

![BookingModulePopUp](images/tfm3/bookingModulePopUp1.png)

![BookingModulePopUp](images/tfm3/bookingModulePopUp2.png)

* acceptTermsAndConditions()
* confirm()
* cancel()
* acceptPrivacyPolicyLinkInsertion()
* createImage()

## CalendarServiceMenu

![CalendarServiceMenu](images/tfm3/CalendarServiceMenu.png)

* viewToday
* selectDate(Date)
* nextDay
* previousDay
* selectService(index)
* selectService(name)
* getServicePax(index)
* getServicePax(name)
* getSelectedDate()
* stopOnlineReservations
* closeService

## CalendarDateActions

![CalendarDateActions](images/tfm3/CalendarDateActions.png)

* closeAllServices()
* openAllServices()

## CalendarMonth

![CalendarMonth](images/tfm3/CalendarMonth.png)

* getSpecificDate()
* isSpecificDatePresent()

## CalendarDay

![CalendarDay](images/tfm3/CalendarDay.png)

* brunch()
* lunch()
* dinner()
* date()

## CalendarNavigator

![CalendarNavigator](images/tfm3/CalendarNavigator.png)

* today()
* goToPreviousMonth()
* goToNextMonth()
* changeToDifferentMonthAndYear()

## CalendarMonthYearPicker

![CalendarMonthYearPicker](images/tfm3/MonthPicker.png)

* goToNextYear()
* goToPreviousYear()
* pickJanuary()
* pickFebruary()
* pickMarch()
* pickApril()
* pickMay()
* pickJune()
* pickJuly()
* pickAugust()
* pickSeptember()
* pickOctober()
* pickNovember()
* pickDecember()

## CalendarServiceActions

![CalendarServiceActions](images/tfm3/CalendarActions.png)

* getNumberOfreservations()
* getServiceTime()
* viewReservationsList()
* createReservation()
* stopOnlineReservations()
* editSpecificDay()
* closeService()
* createClosurePeriod()

## CommsTypeItem

![CommsTypeItem](images/tfm3/CommsTypeItem.png)

* getCommsType()
* getCommsTypeAttribute()
* isSendingEnabled()
* enableSending()
* disableSending()
* getReservationOrigin()
* setReservationOrigin()
* getSendMethod()
* templateEdit()

## CommsTypeList

![CommsTypeList](images/tfm3/CommsTypeList.png)

* getType(index)
* getType(type)
* getNumberOfCommsTypes()

## CustomerDetailsEdit

![CustomerDetailsEdit](images/tfm3/CustomerDetailsEdit.png)

* addMoreInfo
* enterEmail(email)
* enterFirstName(firstName)
* enterLastName(lastName)
* enterNoteOnCustomer(note)
* enterPhoneNumber(phoneNumber)
* addMoreInformation()

## CustomerDetailsInfo

![CustomerDetailsInfo](images/tfm3/CustomerDetailsInfo.png)

* seeMoreInformation()

## CustomerDetailsStatistic

![CustomerDetailsStatistic](images/tfm3/CustomerDetailsStatistic.png)

* isReservationStatisticsPresent()
* isCancellationStatisticsPresent()


## CustomerInfoSearch 

![CustomerInfoSearch](images/tfm3/CustomerInfoSearch.png)

* search ()
* displayCustomersWithReservation()
* doNotDisplayCustomersWithReservation()

## CustomerResultList

![CustomerResultList](images/tfm3/CustomerResultList.png)

* getNumberOfCustomers()
* getCustomer(int)

## DayAndPaxEditor

![DayAndPaxEditor](images/tfm3/DayAndPaxEditor.png)

* selectAllDaysAndEnterPax(pax)
* unselectAll()
* selectMondayAndEnterPax(pax)
* unselectMonday()
* selectTuesdayAndEnterPax(pax)
* unselectTuesday()
* selectWednesdayAndEnterPax(pax)
* unselectWednesday()
* selectThursdayAndEnterPax(pax)
* unselectThursday()
* selectFridayAndEnterPax(pax)
* unselectFriday()
* selectSaturdayAndEnterPax(pax)
* unselectSaturday()
* selectSundayAndEnterPax(pax)
* unselectSunday()

## DayPicker

![DayPicker](images/tfm3/DayPicker.png)

* selectAll()
* unselectAll()
* selectMonday()
* unselectMonday()
* selectTuesday()
* unselectTuesday()
* selectWednesday()
* unselectWednesday()
* selectThursday()
* unselectThursday()
* selectFriday()
* unselectFriday()
* selectSaturday()
* unselectSaturday()
* selectSunday()
* unselectSunday()
* getAvailableDates()

## CustomerResultItem

![CustomerResultItem](images/tfm3/CustomerResultItem.png)

* getCustomerName()
* getCustomerPhone()
* getCustomerEmail()
* getCustomerReservation()
* getBookingStatus()

## FieldDetailForm

![FieldDetailForm](images/tfm3/FieldDetailForm.png)

* enterQuestionInfo(questionInfo)
* selectContentType(contentType)

## FieldDisplayForm

![FieldDisplayForm](images/tfm3/FieldDisplayForm.png)

* enableTheFork()
* enableReservationModule()
* enableOfflineReservations()
* disableTheFork()
* disableReservationModule()
* disableOfflineReservations()
* enterLabel(label)
* openManageRestaurants()

## FieldManageRestaurants

![FieldManageRestaurants](images/tfm3/FieldManageRestaurants.png)

* selectAllRestaurants()
* cancel()
* save()

## FieldList

![FieldList](images/tfm3/FieldList.png)

* getNumberOfFields()
* getFieldItem(index)
* getFieldItem(fieldQuestionInfo)
* isFieldPresent()

## FieldItem

![FieldItem](images/tfm3/FieldItem.png)

* getQuestionInfo()
* getContentType()
* getReservationChannels()
* getLabel()
* editFieldsDetails()
* unpublishField()

## FilterByCreationDate

![FilterByCreationDate](images/tfm3/FilterByCreationDate.png)

## FilterByCustomers

![FilterByCustomers](images/tfm3/FilterByCustomers.png)

## ImportCustomer

![ImportCustomer](images/tfm3/ImportCustomer.png)

* selectCsvFileToBeImported(fileName)
* confirmImport()

## ImportCustomersReport

![ImportCustomersReport](images/tfm3/ImportCustomersReport.png)

## ModuleLogin

![ModuleLogin](images/tfm3/ModuleLogin.png)

* enterEmail(email)
* enterPassword(password)
* validateAccount()

## NotificationItem

![NotificationItem](images/tfm3/Notification.png)

* getType()
* getDate()
* getHour(())
* getName()
* isUnread()
* getSelectedBookingInList()
* accept()
* decline()

## NotificationList

<img src="images/tfm3/NotificationList.png" alt="NotificationList" style="height:300px;"/>

* getNumberOfNotifications()
* getNotification(index)
* getNotification(firstName, lastName)
* getLastUnreadNotification()


## NotificationMenu

<img src="images/tfm3/NotificationMenu.png" alt="NotificationMenu" style="height:300px;"/>

* viewAll
* viewRequests
* notificationList

## PhotoItem

![PhotoItem](images/tfm3/PhotoItem.png)

* closePhoto()
* editPhotoDescription(photoDescription)
* openPhoto()
* saveDescription()

## PhotoList

![PhotoList](images/tfm3/PhotoList.png)

* deleteAllPhotos()
* deletePhoto(index)
* getNumberOfPhoto()
* getPhotoItem(index)
* isPhotoPresent()

## PresetMenuItem

![PhotoList](images/tfm3/PresetMenuItem.png)

* getMenuType()
* getMenuName()
* getMenuPrice()
* getMenuDescription()
* isMenuPublished()
* isBookableForOnlineReservations()
* duplicatePresetMenu()
* deletePresetMenu()
* publishPresetMenu()
* unPublishPresetMenu()
* editPresetMenu()

## PresetMenuCourseItem

![PresetMenuCourseItem](images/tfm3/PresetMenuCourseItem.png)

* enterSectionName(name)
* enterDishName(name)
* addNewDish(name)

## PresetMenuCourseList

![PresetMenuCourseList](images/tfm3/PresetMenuCourseList.png)

* getCourse(index)

## PresetMenuList

![PresetMenuList](images/tfm3/PresetMenuList.png)

* getMenu(index)
* getNumberOfPresetMenu()
* getMenuByName(name)
* isMenuPresent(name)

## PromotionForm

![PromotionForm](images/tfm3/PromotionForm.png)

* tfmScheduleSetting()
* selectDiscountRate(discountRate)
* enablePromotionForBreakFast()
* disablePromotionForBreakFast()
* enablePromotionForLunch()
* disablePromotionForLunch()
* enablePromotionForDinner()
* disablePromotionForDinner()
* getDayPaxEditorForBreakFast()
* getDayPaxEditorForLunch()
* getDayPaxEditorForDinner()
* selectMinimumReservationLimit(minPax)
* selectMaximumReservationLimit(maxPax)

## PromotionItem

![PromotionItem](images/tfm3/PromotionsItem.png)

* getName()
* getDiscountRate()
* getReservablePeriod()
* getServicesApplicableForPromotion()
* promotionItemDropDown()
* editPromotion()
* duplicatePromotion()
* unPublishPromotion()
* deletePromotion()

## PromotionList

![PromotionList](images/tfm3/PromotionsList.png)

* getNumberOfPromotions()
* getPromotionItem(index)
* getPromotionItem(discountRate)
* isPromotionPresent(discountRate)

## ReservationDate

![ReservationDate](images/tfm3/ReservationDate.png)

* getSelectedDate
* selectDayFromToday(days)

## ReservationDetailsForm

![ReservationDetailsForm](images/tfm3/ReservationDetailsForm.png)

* enterNoteAboutThisReservation(note)
* enterTableInformation(information)
* reservationDate
* reservationHour
* reservationPax
* reservationService
* setMealDuration(duration)

## ReservationDetailsSidebar

![ReservationDetailsSidebar](images/tfm3/ReservationDetailsSidebar.png)

## ReservationHour

![ReservationHour](images/tfm3/ReservationHour.png)

* getSelectedHour
* selectHour(hour)

## ReservationPax

![ReservationPax](images/tfm3/ReservationPax.png)

* getSelectedPax
* selectPax(pax)

## ReservationListMainColumns

* ReservationListEditForm

![ReservationListEditForm](images/tfm3/ReservationListMainColumns.png)

## ReservationListExtraRows

* ReservationListEditForm

![ReservationListExtraRows](images/tfm3/ReservationListExtraRows.png)

## ReservationListEditForm

* reset()
* addField()
* getNumberOfFields()
* getField(filed)
* getFiled(index)

## ReservationListCustomField

![ReservationListCustomField](images/tfm3/ReservationListCustomField.png)

* selectField(field)
* deleteField()
* selectStyle(style)

## ReservationListPreview

![ReservationListCustomField](images/tfm3/ReservationListPreview.png)

* isCellPresent()

## ReservationService

![ReservationService](images/tfm3/ReservationService.png)

* getSelectedService
* selectService(service)

## RestaurantAccountMenu

![RestaurantAccountMenu](images/tfm3/RestaurantAccountMenu.png)

* openEditRestaurantSettingsPage()
* openManageAccountPage()

## ServiceItem

![ServiceItem](images/tfm3/ServiceItem.png)

* getName()
* getValidity()
* getDaysOfTheWeek()
* getOpeningHours()
* getLastReservationTime()
* getNextClosure()
* serviceItemDropdown()
* editServiceItem
* deleteServiceItem()

## ServiceList

![ServiceList](images/tfm3/ServiceList.png)

* getNumberOfServices()
* getServiceItem(serviceName)
* getServiceItem(index)

## ServiceWizard

![ServiceWizard](images/tfm3/ServiceWizardComponent.png)

* goToServiceDetailsPage()
* goToSeatsAvailablePage()
* goToOnlineAvailabilityPage()
* goToReviewAndPublishPage()

## ServiceDetailsForm

![ServiceDetailsForm](images/tfm3/ServiceDetailsForm.png)

* enterServiceName(serviceName)
* setServiceToAlways()
* setServiceStartTime(enum startTime)
* setServiceEndTime(enum endTime)
* setLastGuestArrivalTime()
* setServiceForSpecificPeriod()
* selectDay(day)
* setInitialDateFromToday(day)
* setFinalDateFromToday(day)
* checkAllDaysOfWeek()
* uncheckAllDaysOfWeek()

## ServiceSeatsAvailableForm

![ServiceSeatsAvailableForm](images/tfm3/ServiceSeatsAvailableForm.png)

* doNotAssignBookingsToTable()
* enterNumberOfSeats(noOfSeats)
* setAvgMealDuration(enum duration)
* openAdvancedSettings()
* getSeatsPerTimeSlot()

## ServiceSettings

![ServiceSettings](images/tfm3/ServiceSettings.png)

* stopOnlineReservationsForADay()
* stopOnlineReservationsForAService()
* closeService()
* closeAllServicesForADay()

## ServicesSectionItem

![ServicesSectionItem](images/tfm3/ServicesSectionItem.png)

* selectService()
* unSelectService()
* selectAll()
* selectSpecificDays(days)
* unSelectAll()

## ServicesSectionList

![ServicesSectionList](images/tfm3/ServicesSectionList.png)

* getService(index)
* getNumberOfServices()

## ServiceOnlineAvailabilityForm

![ServiceOnlineAvailabilityForm](images/tfm3/ServiceOnlineAvailabilityForm.png)

* enableOnlineReservations()
* disableOnlineReservations()
* customizeSeatsAvailablePerDay()
* setMinimumPax(minPax)
* setMaximumPax(maxPax)
* enableGroupReservations()
* disableGroupReservations()
* setGroupReservationsMinPax(minPax)
* setGroupReservationsMaxPax(maxPax)
* openAdvancedSettings()
* automaticallyAcceptOnlineReservations(enum duration)
* acceptOnlineReservationsTill(enum deadline)
* enterExpirationTime(expirationTime)
* setCustomExpirationUnit(enum unit)

## ServiceReviewAndPublishForm

![ServiceReviewAndPublishForm](images/tfm3/ServiceReviewAndPublishForm.png)

* getDate()
* getDays()
* getTime()
* getNoOfSeats()
* getOnlineReservationCover()
* getGroupReservationCover()

## SideMenu

![TfmBookingList](images/tfm3/SideMenu.png)

* LogOut()
* closeSideMenu()
* openRestaurantSetup()
* openUsersPage()
* openAdvancedSettingsPage()
* openCustomReservationFields()
* openPhotosPage()

## TfmBookingItem

![TfmBookingList](images/tfm3/BookingItem.png)

* acceptGroupBooking
* cancelBooking
* cancelBookingByOtherType(reason)
* cancelBookingWithReason(reason)
* declineGroupBooking
* editBooking
* getAllergies
* getBookingTime
* getCustomerName
* getCustomerPhoneNumber
* getEmail
* getNoteOnCustomer
* getPax
* getReservationNote
* getStatus
* getTableName
* isFirstBookingEver
* openCustomerInfoPage
* openPersonalInformation
* setBookingStatusAsArrived
* setBookingStatusAsLeft
* setBookingStatusAsNoShow
* setBookingStatusAsReserved

## TfmBookingList

![TfmBookingList](images/tfm3/BookingList.png)

* getBooking(index)
* getNumberOfBookings()
* searchBooking(first name, last name)
* sortBy(enum: time - people - status - name - table, order)
* viewAllBookings()
* viewCurrentBookings()
* viewNextBookings()
* getSelectedBooking()
* selectOrder(option, type)

## TfmPagination

![TfmPagination](images/tfm3/TfmPagination.png)

* nextPage()
* previousPage()
* currentPage()

## TopMainMenu

![TopMainMenu](images/tfm3/TopMainMenu.png)

* openSideMenu
* openMainPage
* openCalendarPage
* createReservation
* createWalkIn
* search(keyword)
* openAdvancedSearch
* editRestaurantSettings
* editMyListing
* openNotificationsPanel
* getNumberOfNotifications

## TfmTelephoneField

![TfmTelephoneField](images/tfm3/TfmTelephoneField.png)

* selectCountryCode(TfmCountryCode)
* setPhoneNumer(String)
* getPhoneNumber()

## UserInformation

![UserInformation](images/tfm3/UserInformation.png)

* enterFirstname()
* enterLastname()
* enterEmail()
* enterPhoneNumber()
* enterPassword()
* confirmPasswordCreation()
* confirmPasswordEdit()
* selectCountryCode()
* 

## UserManagementItem

![UserManagementItem](images/tfm3/UserManagementItem.png)

![UserManagementItem](images/tfm3/UserManagementItemActions.png)

* getUserName()
* getUserRole()
* getEmail()
* editUser()
* openActionMenu()
* changeUserPassword()
* disableUser()
* deleteUser()
* setRole(role)

## UserManagementList

![UserManagementList](images/tfm3/UserManagementList.png)

* getNumberOfUsers()
* getUser(name)
* getUser(index)
