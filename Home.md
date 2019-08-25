![GSoC 2019](https://github.com/abhijitramesh/Pictures/blob/master/GSOC.jpeg)

## GSoC 2019 [mifos-mobile-cn](https://github.com/openMF/mifos-mobile-cn) | [Mifos](https://github.com/openMF) | [Abhijit Ramesh](https://github.com/abhijitramesh)

## About Mifos
Mifos Initiative aims at bringing all kinds of financial services to the parts of the world which are unbacked by following the moto *"Ending Poverty One Line Of Code At A Time"*.

**The Mission**

To speed the elimination of poverty by coordinating a global community that builds, supports, and uses Mifos X, a free and open source platform that enables financial service providers to more effectively and efficiently deliver responsible financial services to the  world’s 2 billion poor and unbanked.

## GSoC Project

I would like to thank [Edward Cable](https://github.com/edcable) [Rajan Maurya](https://github.com/therajanmaurya) and [Abhilash G](https://github.com/AbhilashG97) for their support and guidance throughout the last 3 months

The project that I worked on during GSoC 2019 is [mifos-mobile-cn](https://github.com/abhijitramesh/mifos-mobile-cn) which is a client facing app that uses the fineract-cn services as backend for providing mobile banking services for the customers. The client would be able to view all details of his banks account like deposit and loan accounts and also do transactions with this app. Thus the app brings the customers one step closer to open banking.

## Goals Achieved during GSoC 19

 - ### Added Customer Details:
      - As the app is meant to serve the clients there should be a page where the client is able to review all his/hers details and all the accounts they have like Deposit and Loan.
      - Identification Cards
      - Identification Card Details
      - Photo of Identification Cards
      - Current Status
      - Recent Activities
   #### Screenshots
<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/Screenshot_20190818-213855.jpg" alt="CustomerDetails" solid width = "200">

---

<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/Screenshot_20190818-213926.jpg" alt="CustomerDetails_1" solid width = "200">

---
<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/Screenshot_20190818-213932.jpg" alt="CustomerDetails_2" solid width = "200">

---

<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/Screenshot_20190818-213938.jpg" alt="CustomerDetails_3" solid width = "200">

---

<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/Screenshot_20190818-213948.jpg" alt="CustomerDetails_4" solid width = "200">

#### [Pull Request for Customer Details](https://github.com/openMF/mifos-mobile-cn/pull/40)
---

 - ### Migration to Android X:
   - As the Google libraries have been rebranded by Google to Android Jetpack it is necessary to migrate the project to Android X. I have updated all the dependencies in the project, migrated the project to Android X and have also fixed all errors that were invoked during the migration.

#### [Pull Request for Android X migration](https://github.com/openMF/mifos-mobile-cn/pull/42)

---
 - ### Loan Review Page:
   - Added a review page to the “Apply for Loan” page so that the user is able to review the forms that he/she filled before submitting thereby reducing the chances of entering incorrect data.

<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/59614137-c1aec600-913d-11e9-8de4-7bd245a86bb1.png" alt="Review" solid width = "200">

---

<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/59614139-c1aec600-913d-11e9-9a4c-c781d4806836.png" alt="Review_1" solid width = "200">

#### [Pull Request for Loan Review](https://github.com/openMF/mifos-mobile-cn/pull/43)

---
  - ### Customer Profile Page:
     - The customer is able to add a profile picture while creating his/her account, which they are able to view from the “Customer Details” page by clicking on the profile picture that appears at the top of the screen.

<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/photo_2019-08-21_01-02-32.jpg" alt="Profile Page" solid width = "200">

#### [Pull Request for Customer Profile](https://github.com/openMF/mifos-mobile-cn/pull/45)
---
 - ### Added Recent transactions:
    - The customer can view all their recent transactions from the app by clicking on the “Recent Transactions” button from the home screen.

<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/photo_2019-08-20_03-23-02.jpg" alt="Recent transactions" solid width = "200">

#### [Pull Request for Recent transaction](https://github.com/openMF/mifos-mobile-cn/pull/47)
---

  - ### Products:
     - When new financial products are released the customers can view them by clicking on the product button in the navigation bar.


<p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/photo_2019-08-20_03-39-18.jpg" alt="Products" solid width = "200">

#### [Pull Request for Products](https://github.com/openMF/mifos-mobile-cn/pull/49)
---

  - ### Code clean up and warning
       - After migrating to Android X there were several warning and boilerplate code, which have all been resolved.

#### [Pull Request for code cleanup and warnings](https://github.com/openMF/mifos-mobile-cn/pull/50)

---

  - ### DataManager for Customer and Identifier
       - Initially, the app was made using a fake data-layer since the server was not up to use the data for development. The implementation to fetch the data from the API and manage it for use in the app has been implemented on Customer and Identifier features.

#### [Pull Request for datamanager Customer and Identifier](https://github.com/openMF/mifos-mobile-cn/pull/53)

---

   - ### Loan Details
        - The Customer is able to view the details of his/her loan account by clicking on the Account from the “Loan Account” screen.They can also view their corresponding planned payments and Debt income report.

  <p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/Loandetails.jpg" alt="Loan_Details" solid width = "200">

---
  <p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/LoanDetails_1.jpg" alt="Loan_Details_1" solid width = "200">

---

  <p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/LoanDetails_2.jpg" alt="Loan_Details_2" solid width = "200">

---

  <p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/LoanDetails_3.jpg" alt="Loan_Details_3" solid width = "200">

#### [Pull Request for Loan Details](https://github.com/openMF/mifos-mobile-cn/pull/55)
---

   - ### Deposit Details
      - The Customer can view the details of their Deposit Accounts by selecting their corresponding deposit account from the accounts tab.

  <p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/DepositDetails.jpg" alt="Loan_Details_3" solid width = "200">
 
#### [Pull Request for Deposit Details](https://github.com/openMF/mifos-mobile-cn/pull/57)

---

- ### Gitter channel and Travis
   - Since the app requires a separate channel for developer communication, I have created a Gitter channel and have added the same in the README.md file. I have also added a GitHub badge which shows the status of Travis Build of the latest commit.

#### [Pull Request for Gitter channel and Travis shields](https://github.com/openMF/mifos-mobile-cn/pull/61)
---

- ### About Us
    - Added the “About Us” page which contains the details of Open-Source Licences and Mifos Privacy Policies.


  <p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/AboutUs.jpg" alt="AboutUs" solid width = "200">

---

  <p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/AboutUs_1.jpg" alt="AboutUs" solid width = "200">

---

  <p align="center">
  <img title="" src="https://github.com/abhijitramesh/Pictures/blob/master/AboutUs_3.jpg" alt="AboutUs" solid width = "200">

#### [Pull Request for About Us feature](https://github.com/openMF/mifos-mobile-cn/pull/63)

---