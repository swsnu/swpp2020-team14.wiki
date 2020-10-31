# Team 14 : Fontopia!

## Abstract

  &nbsp;&nbsp;&nbsp;&nbsp;These days, design has been evolved along with the rapid growth of industries.
  However, as the industries get bigger and more complexed, the demand for 'neat design' has grown
  so that the spotlight moved to the '**fonts**'.

  &nbsp;&nbsp;&nbsp;&nbsp;As such, tons of fonts are being released every year, but there are still many issues including copyright.
  We aim '**Font detection and Recommendation Service**' to resolve these issues. We also provide several personal services as well.  

## Customer

  &nbsp;&nbsp;&nbsp;&nbsp;Our target involves both **professional typographic designers**, 
  and **everyone who wants to create a PowerPoint slide or a poster**
  **with beautiful typesettings**

## Competitive landscape

  &nbsp;&nbsp;&nbsp;&nbsp;Our service supports both English and Korean, with better performance, 
  comparison with other services such as '**WhatTheFont**', '**What Font Is**', '**국립한글박물관**'.<br><br>
  ![table](https://user-images.githubusercontent.com/37866832/96076845-4bfd6a80-0ee9-11eb-8c3a-882eaa379efb.png)



## User stories

## **Feature 01: Upload a photo to identify its font**

**Actors:** User

**Precondition:** User must signed up and signed in to use private page, user is on the [Main page]

**Trigger:** User clicks 'Upload New image' button on the [Main page]

**Scenario:**

1. User wants to upload new image. User clicks the 'Upload New image' button on the [Main page].
2. System window for browsing files pops up.
3. User chooses the image to upload and clicks OK.
4. User is redirected to [Private page 1], filled with the new photo. The new photo is also added to the (Private) list of photos. 
5. *On the [Private page 1], there's a 'Main' button. When user clicks the button, redirect to the [Main page].*

**Exceptions:** The user cancels the system window, or the list of uploaded photos is full

**Acceptance Test:**

1. Given precondition, click 'Upload New image' button.
2. System window pops up. Select a photo from local device and click Ok button.
3. Then check if we moved to the [Private page 1] and the [big, rectangular slot] is filled with the selected photo.

## **Feature 02: View the list of uploaded photos, and corresponding fonts**

**Actors:** User

**Precondition:**

1. User must signed up and signed in to use private page
2. User is on the [Main page] or [Private page 1]

**Trigger:** User clicks 'My Images' button on the [Main page] or the [Private page 1]

**Scenario:**

1. User wants to view the list of private photos. User clicks 'My Images' button either in the [Main page] or [Private page 1].
2. The user is redirected to [My Images]. User is promped with a list of uploaded photos sorted by date, and the 'delete' button.
3. When user hovers over a single photo, then 'edit' button appears. If user clicks the 'edit' button, then user is redirected to the [Private page 1], while the [big, rectangular slot] is filled with the selected photo.
4. On the [My Images], there's a 'Main' button. When user clicks the button, redirect to the [Main page].

**Acceptance Test:**

1. Given precondition, click 'My Images' button.
2. Then, move to the [My Images], which shows user the list of uploaded photos sorted by date.
3. Then, pick any photo and see if edit button appears.
4. Then, click the edit button and check if we returned to the [Private page 1], where the [big, rectangular slot] is filled with the selected photo.

## **Feature 03: Delete some photos from the list of uploaded photos**

**Actors:** User

**Precondition:**

1. User must signed up and signed in to use private page
2. User's (Private) list of photos is not empty
3. User is on the [My Images], via 'My Images' button on [Main page] or [Private page 1]

**Trigger:** User clicks 'delete' button on the [My Images]

**Scenario:**

1. User wants to delete an image from the list. User clicks the 'delete' button, then check boxes appear aside each photo. Also, OK and Cancel buttons appear below the list. OK button is initially deactivated, while Cancel is not.
2. User can click on checkboxes. When at least one checkbox is ticked, OK button is activated.
3. User chooses some photos and clicks the Ok button. A prompt saying "Delete these items. Do you want to continue?" appears. User clicks Yes, and the prompt dismisses. The previously selected photos are removed from the list. The buttons below are also removed, and all checkboxes disappear.
4. User may click Cancel. The buttons and checkboxes disappear, and nothing happens.

**Exception**: User clicks No when asked 'Are you sure?'.

**Acceptance Test:**

1. Given precondition, click 'delete' button.
2. Then see if check box appears to each listed photo.
3. Check some photos, and then check if Ok/Cancel buttons appear
4. Then, click the 'Ok' button.

## **Feature 04: Add memo on a photo in the list of uploaded photos, and edit it**

**Actors:** User

**Precondition:** User must signed up and signed in to use private page, user is on the [Private page 1] with some photo filled

**Scenario:**

1. User want to edit memo or post a new one. User fills in the memo box, which is an editable text area.
2. Initially 'Update memo' button is deactivated. If the content of the memo has changed, 'Update memo' button is activated.
3. User clicks 'Update memo' button. The new memo is sent to the server and saved. Also, the 'Update memo' button is deactivated.

**Acceptance Test:**

1. Given precondition, fill the [big, rectangular slot] by uploading a photo, or editing a photo from the [My Images].
2. Then click 'memo' button on the [Private page 1].
3. When a memo slot appears, write anything(4) Then click 'Ok' button which also appears below the memo slot.

## **Feature 05: Analyze a photo**

**Actors:** User

**Precondition:** User must signed up and signed in to use private page, user is on the [Private page 1]

**Trigger:** User clicks 'Font Analysis!' button on the [Private page 1]

**Scenario:**

As an initial condition, on the [Private page 1], below the [big, rectangular slot], there's a 'Font Analysis!' button, activated only when the [big, rectangular slot] is nonempty.

1. User is looking at a photo in [Private page 1] and wants to get it analyzed. User clicks 'Font Analysis!' button.
2. User is sent to [Font Analysis Result]. The page shows a top-5 list of fonts, sorted in decreasing probability of match. Each font has name, probability, license information, Detail button and a radio button.
3. When user clicks Detail button, the user is redirected to [Detailed Font Page] showing details about the font.
4. When user clicks the radio button, the photo is labelled with the chosen font, which is then displayed in [Private page 1].
5. When user clicks 'Back' button at the top, user is sent back to [Private page 1].

**Exceptions:**

1. The inference job is pending or failed

**Acceptance Test:**

1. Browse [Private page 1] to see a photo.
2. Click 'Font Analysis!' button and check if we moved to [Font Analysis Result], and the table of results appears as described.
3. Click any radio button and go back to [Private page 1]. See if the chosen font is updated.

## Feature 06: Upload a design

**Actors:** User

**Precondition**: The user must signed in to use public page, user is on the [Board page]

**Trigger**: The user clicks 'New article' button on the [Board page]. The button is only visible when the user logged in.

**Exceptions:** The storage of article server is full. If this is the case it refused to create a new article.

**Scenario:** 

As an initial condition, on the [Board page], there's a 'New article' button activated.

1. When user clicks 'New article' button on the [Board page], move to the [New Article] page.  If user clicks 'Back' button, return to the [Board page].
2. User fills in the title and contents of article. 
3. When user clicks 'Upload' button next to the 'Image', browse window pops up. If users clicks cancel button, it returns to the previous state.
4. Otherwise, user must select a photo to upload and click OK button. Then move to the [View Article 1] page. 
5. On the [View Article 1] page, there is a [big, rectangular slot]. The slot is filled by the photo of newly uploaded design. Now other users can access to the [View Article 1] page to see the user's new design.

**Accpetance test:** 

1. Given precondition, click 'New article' button.
2. Fill the title and content and click 'Upload' button.
3. When browse window pops up to find a photo. Select a photo from the local device and click OK button.
4. Then check if we moved to [View Aritcle 1] and the [big, rectangular slot] is filled with the selected photo
5. Also check if the title and content is same as filled, and author is same as the user logged in.

## Feature 07: Like another user's design

**Actors:** User

**Precondition**: The user must signed in to use public page, user is on the [View Article 1] and the design he/she wants to give a like should be accessible to the user.

**Trigger**: The user clicks 'Like!'  button below the photo. The button is only visible when the user logged in.

**Exceptions:** The article which user wants to give a like is already deleted. If this is the case it refused to give a Like.

**Scenario:** 

As an initial condition, on the [Board page], there's a 'Like!' button activated.

1. When user clicks 'Like!' button on the [View Article 1] page, the count of likes increase by 1, and the button image is changed to be pressed.
2. When other users who simultaenously access to the [View Article 1] page, they must see the count increased by 1.
3. When user clicks 'Like!' button again, the count of likes decreased by 1, and the button image is changed to the unpressed.
4. When other usesr who simulatneously access to the [View Article 1] page, they must see the like is undone.

**Acceptance test**

1. Given precondition, click 'Like!' button.
2. Check if the count of likes increased by 1
3. Click 'Like!' butto again.
4. Check if the count of likes restored to the original value

## Feature 08: Create a comment on another user's design

**Actors:** User

**Precondition**: The user must signed in to use public page, user is on the [View Article 1] page, and the design he/she wants to create a comment should be accessible to the user.

**Trigger**: The user fill the comment box and clicks 'Post' button. The button is only visible when the user logged in.

**Scenario:** 

As an initial condition, on the [View Article 1] page, there's a 'Post' button activated.

1. When user fills the content of comments and click 'Post' button, then the confirm message box pops up.
2. If user clicks cancel button, it returns to the previous state so that it is possible to check or change the content of comment again.
3. Otherwise, user must click OK button, then the new comment is added to the end of the comment list.
4. Then other users visit [View Article 1] page can see the new comment.

**Exceptions:** The article which user wants to make a comment is already deleted. If this is the case it refused to create a new comment.

**Acceptance test:**

1. Give precondition, fill the content box for comment.
2. Click 'Post' button next to the content box.
3. Check if the comment is properly created at the of list of comments.

## Feature 09: Edit a comment

**Actors:** User

**Precondition**: The user must signed in to use public page, user is on the [View Article 1] page, and the comment he/she wants to edit is written by him/her.

**Trigger**: The user clicks 'edit' button next to the designated comment. The button is only visible when the comment is written by that use to the user.

**Scenario:** 

1. When user click 'edit' button next to the comment, the text box filled with original comment is created.
2. When user fills the content and 'Confirm' button, the confirm message box pops up.
3. If the user clicks cancer button, it returns to the previous state so that it is possible to check the edited comment again.
4. Otherwise, user must click OK button, then the content of designated comment is changed and the comment is marked as edited.
5. Then other users visit [View Article 1] page can see the edited comment.

**Exceptions:** The article of which user wants to edit a comment is already deleted. If this is the case it refused to edit the comment.

**Acceptance test:**

1. Given precondition, click 'edit' button next to the comment.
2. Fill the text box with new comment.
3. Click 'Confirm' button, and OK button for confirm message.
4. Check if the comment is properly edited.

## Feature 10: Delete a comment

**Actors:** User

**Precondition**: The user must signed in to use public page, user is on the [View Article 1] page, and the comment he/she wants to delete is written by him/her.

**Trigger**: TThe user clicks 'delete' button next to the designated comment. The button is only visible when the comment is written by that use to the userr.

**Scenario:** 

1. When user click 'delete' button next to the comment, the confirm message box pops up.
2. If the user clicks cancel button, it returns to the previous state
3. Otherwise, user must click OK button, the comment is remove from the comment list.
4. Then other users viist [View Article 1] page cannot see the deleted comment.

**Exceptions:** The article of which user wants to delete a comment is already deleted. If this is the case it refused to delete the comment.

**Acceptance test:**

1. Given precondition, click 'delete' button next to the button
2. Click OK button for confirm message.
3. Check if the comment is properly removed from the comment list.

## Feature 11: View list of fonts

**Actors:** User

**Precondition:** The user should be logged in

**Trigger:** User clicks "fonts" button from main page.

**Scenario:**

1. When the user access Fontopia! [Main Page], the user can see a "fonts" button
2. If the user clicks on the button, he/she can move to [Font List Page], and see the list of fonts

**Exceptions:** There can be no exception in user's part.

**Acceptance test:** 

1. Given precondition, click 'fonts' button. 
2. Then, move to the [Font List Page], which shows user the list of fonts in Fontopia!

## Feature 12: View detailed information about specific font

**Actors:** User 

**Precondition:** The user should be logged in

**Trigger:** The user access specific font by #1. [Font Analysis Page] of user's uploaded photo, #2. [Font List Page]. Then user clicks a button "detail" or the box where the font is located.

**Scenario:**

(Scenario 1)

1. The user browses [Font List Page], and find an interesting font.
2. The user clicks "detail" button of the font, and can move to [Detailed Font Page] of selected font.

(Scenario 2)

1. The user is watching [Font Analysis Page] of one's uploaded photo, and then select a font.
2. The user clicks "more detail" button next to the font, and can move to [Detailed Font Page] of selected font.

**Exceptions:** There can be no exception in user's part. But in is possible that the selected font is removed from the database.

**Acceptance test:** 

1. Given precondition, click the "detail" button of the font or box where the font is located, 
2. Then, move to the [Detailed Font Page] of the clicked font.
3. [Detailed Font Page] shows the detailed information of selected font.

## Feature 13: Redirect to download link or purchase link

**Actors:** User

**Precondition:** The user should be logged in

**Trigger:** The user access detailed information of specific font by [Detailed Font Page]. Then user clicks a hyperlink to download or purchase link.

**Scenario:**

1. The user is browsing [Detailed Font Page], and desires to get that font.
2. The user clicks hyperlink in the page, and can move to download or purchase links.

**Exceptions:** There can be no exception in user's part.

**Acceptance test:** 

1. Given precondition, click the hyperlink to download or purchase link, 
2. Then, move to download website of desired font.

## User Interface Requirements

![](https://user-images.githubusercontent.com/11328376/96333172-49df0b80-10a3-11eb-9f0c-b309c3a63ba2.png)