# Frontend Routes

Swimeo components are organized as follows:

* # Root
  * ## App
    * ### NavBar
    * ### (Main Content Here)
    * ### Footer


***


# Individual Routes

The following routes will render components between NavBar and Footer within App:

* /
   * Home
* /login
   * SessionForm

* /signup
   * SessionForm

* /watch
   * videoIndex
      * videoIndexItem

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