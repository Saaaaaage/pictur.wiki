

Bug: The last tag on a post could not be deleted.  If multiple tags were deleted quickly and the last tag was deleted in that group of quick deletions, none would be deleted.

Resolution: I watched the PATCH body at each function invocation to see where it was being lost.  Since it did not appear in the strong params, I determined Rails was filtering out the tag_ids param entirely if the value was an empty array.  The solution was to have the React component send an empty string if it would try to send an empty array.  Then the rails controller needed to know to accept non-array values for that field.

***

Bug: The splash page was built to show a random funny quote.  This same page also had event listeners that were listening for window size changes and scrolling.  Triggering these events (particularly scrolling) would retrieve a new random quote at multiple tens of quotes per second.  The result was very difficult to read =)

Resolution: The quote retrieval function needed to be moved out of the React render function (that would trigger on each event fire) and into the componentDidMount method.

***

Bug: The delete comment button was built to either delete a comment entirely, or update the body to [deleted], depending on whether the comment has children. When a comment without children was deleted, React would correctly re-render the page without the comment;  however, when a comment with children was deleted, no re-render would trigger, even though Redux state was being updated.

Resolution: I refactored and cleaned up the code in preparation for tackling the bug, but the bug was resolved during that prep.