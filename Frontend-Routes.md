# Components

* Root
  * App
    * Nav
    * `Main`
    * Footer

# Routes

## Posts
* `/` (Posts unfiltered)
  * `BannerContainer` (fun scroll thing)
    * `TagGallery` (array of tags)
  * `PostWaterfall` (infinite scroll posts)
    * `Droplet` (thumbnail, title, asset counts)
* `/users/:username` (Posts filtered by user)
  * `BannerContainer`
    * `UserBanner` (user info and user nav links)
  * `PostWaterfall`
    * `Droplet`
* `/tag/:tagname` (Posts filtered by tag)
  * `BannerContainer`
    * `TagBanner` (tag info)
  * `PostWaterfall`
    * `Droplet`
* `/gallery/:post_id` (Single post view)
  * `PostShow`
  * `CommentForm`
  * `CommentIndex`
    * `EmbeddedCommentForm`
## Auth
* `/login`
  * Login Form
* `/register`
  * Register Form
* `/logout`
  * API Logout
