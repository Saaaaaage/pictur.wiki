# Nagging Questions

* How do I store images?  Is that best handled through [Active Storage](https://guides.rubyonrails.org/active_storage_overview.html)?
* How do I handle infinite scroll?  Imgur seems to have already set the div height _before_ the image is fetched from the DB, and it always fits!
* 8 Comments deep triggers "load more"?
* How to handle nested comments in a normalized redux state?
  * A: Give each comment both parent_id and child_ids
* How do I prevent uploading the entire database every time?  Particularly, how to handle likes?  In Imgur, _who_ liked something is not important, so I can just tally up likes for each post and call it a day.  The only time it matters is if the current user liked the thing we're looking at, so that we can provide visual feedback and allow them to remove their like.  How to handle this?

# Notes

* [This](https://imgur.com/gallery) looks dangerous to tackle
