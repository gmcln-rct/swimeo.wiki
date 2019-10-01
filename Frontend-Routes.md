# Frontend Routes

Swimeo components are organized as follows:

* # Root
  * ## App
    * ### NavBar
    * ### (Main Content Here)
    * ### Footer


***

**Note:** Login and Join are handled by a modal


# Individual Routes

The following routes will render components between NavBar and Footer within App:

* /
   * Home
      * videoIndexItem

* /
   * Splash
      * pricingPlansItem


* /watch
   * videoIndex
      * sideBarItem

* /users/:userId
   * ProfileComponent
   * videoIndex
      * videoIndexItem

* /videos/new
   * videoForm

* /videos/:videoId
   * videoShow

* /videos/:videoId/update
   * videoUpdateForm