Bug: Comments displayed on the Post Show page would persist when browsing to a different Post Show page, adding the previous comments to the current Post's comments.

Resolution: Debugging uncovered that while the post attributes were swapped out on page change, the comments on those posts were not being swapped out.  However, attempting to clear comments would cause errors on page load as components would try to render the cleared comments.  Further digging showed that there were two thunk actions (fetch post and fetch comments) firing during page load that would hit the same reducer action.  Removing fetch comments consolidated state truth down to a single stream and resolved the issue.

***

Bug: The last tag on a post could not be deleted.  If multiple tags were deleted quickly and the last tag was deleted in that group of quick deletions, none would be deleted.

Resolution: I watched the PATCH body at each function invocation to see where it was being lost.  Since it did not appear in the strong params, I determined Rails was filtering out the tag_ids param entirely if the value was an empty array.  The solution was to have the React component send an empty string if it would try to send an empty array.  Then the rails controller needed to know to accept non-array values for that field.

***

Bug: The splash page was built to show a random funny quote.  This same page also had event listeners that were listening for window size changes and scrolling.  Triggering these events (particularly scrolling) would retrieve a new random quote at multiple tens of quotes per second.  The result was very difficult to read =)

Resolution: The quote retrieval function needed to be moved out of the React render function (that would trigger on each event fire) and into the componentDidMount method.

***

Bug: The delete comment button was built to either delete a comment entirely, or update the body to [deleted], depending on whether the comment has children. When a comment without children was deleted, React would correctly re-render the page without the comment;  however, when a comment with children was deleted, no re-render would trigger, even though Redux state was being updated.

Resolution: I refactored and cleaned up the code in preparation for tackling the bug, but the bug was resolved during that prep.

***

Bug: The Add Tag button would correctly trigger a dropdown and convert into an input field on click.  However, on clicking in the menu, the menu would close and the clicked item would not register.

Resolution: The order of events matters!  OnMouseDown (to select an item) fires before OnBlur (to close the menu) fires before OnClick (which was never managing to record the click in the original bug).

***

Bug: Image previews on the splash page were taking way too long to load.

Resolution: If the splash is loading full sized images, we need to have thumbnails!  Thumbnails in Rails can be made with ImageMagick and a pair of gems that interface with the ImageMagick CLI.  However, even if you're generating thumbnails it will take far too long if you are generating those thumbnails fresh every time.  To fix this final issue, the method that generates the thumbnails needed to have a final method '.processed' that would store thumbnails for later use and never generate new thumbnails if one already existed.

***

Bug: The CSS Reset file was taking priority over all other styles causing the project to ignore applied styles.

Resolution: The default application.css file searches the /stylesheets directory and loads all files it finds with no consideration for ordering.  The resolution was to convert the file into an scss file and disable the tree search.  Then the file could use explicit @imports to correctly and consistently load project styles.