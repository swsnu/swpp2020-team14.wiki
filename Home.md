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

### Feature 01: Upload a photo to identify its font 

**Actors:** User  

**Precondition:** User must signed up and signed in to use private page, user is on the [Main page]

**Trigger:** User clicks 'Upload New image' button on the [Main page]

**Scenario:** <br>

_As an initial condition, on the [Main page], there's a 'Upload New image' button. <br>_
_(1) When user clicks 'Upload New image' button on the [Main page], move to the [Private page 1]. <br>_
_(2) Then browse window pops up. If user clicks cancel button, return to the previous state. <br>_
_(3) Otherwise, user must select a photo to upload and click Ok button. <br>_
_(4) Then move to the [Private page 1]. On the [Private page 1], there is a [big, rectangular slot]. The slot is filled by the selected photo. The uploaded photo is also added to the (Private)list of photos._<br>
_(5) On the [Private page 1], there is a 'Main' button. When user clicks the button, then redirect to the [Main page]. <br>_

**Exceptions:** The list of uploaded photos is full

**Acceptance Test:**

(1) Given precondition, click 'Upload New image' button. <br>
(2) When browse window pops up to find a photo. Select a photo from local device and click Ok button. <br>
(3) Then check if we moved to the [Private page 1] and the [big, rectangular slot] is filled with the selected photo. <br>

### Feature 02: View the list of uploaded photos, and corresponding fonts

**Actors:** User

**Precondition:** 

(1) User must signed up and signed in to use private page 
(2) User is on the [Main page] or [Private page 1]

**Trigger:** User clicks 'My Images' button on the [Main page] or the [Private page 1]

**Scenario:**

_(Scenario 1) <br>_
_As an initial condition, on the [Main page], there's a 'My Images' button, initially deactivated. <br>_
_(1) When user's (Private)list of photos is not empty, then activate the 'My Images' button. <br>_
_(2) When the button is activated, and clicked, then move to the [My Images]. <br>_
_(3) The [My Images] shows uploaded photos sorted by date, and 'delete' button. <br>_
_(4) When user clicks 'a' photo, then 'edit' button appears. <br>_
_(5) When user clicks the 'edit' button, then return to the [Private page 1], while the [big, rectangular slot] is filled with the selected photo. <br>_
_(6) Otherwise, When user clicks other buttons, then the 'edit' button disappears. <br>_
_(7) When user clicks 'Main' button, then redirect to the [Main page]. <br>_

_(Scenario 2) <br>_
_As an initial condition, on the [Private page 1], next to the [big, rectangular slot], there's a 'My Images' button, initially deactivated. <br>_
_(1)~(7) Same with the (Scenario 1)

**Acceptance Test:**

(1) Given precondition, <br>
(2) Click 'My Images' button. <br>
(3) Then, move to the [My Images], which shows user the list of uploaded photos sorted by date. <br>
(4) Then, pick any photo and see if edit button appears. <br>
(5) Then, click the edit button and check if we returned to the [Private page 1], where the [big, rectangular slot] is filled with the selected photo. <br>

### Feature 03: Delete some photos from the list of uploaded photos

**Actors:** User

**Precondition:** 

(1) User must signed up and signed in to use private page <br>
(2) User's (Private)list of photos is not empty <br>
(3) User is on the [My Images], via 'My Images' button on the [Main page] or the [Private page 1] <br>

**Trigger:** User clicks 'delete' button on the [My Images]

**Scenario:** 

_As an initial condition, on the [My Images], next to the list of photos, there's a 'delete' button. <br>_
_(1) When user clicks the 'delete' button, then check box appears for each photo, which is shown on the list and Ok and Cancel buttons also appear below the list of photos, where Ok button is initially deactivated while Cancel button is not. <br>_
_(2) When user checks these checkbox, then Ok button is activated. <br>_
_(3) When we click Cancel button, return to the initial condition, regardless of checked items. <br>_
_(4) When user clicks the Ok button, then show a prompt saying "Delete these items. Do you want to continue?" which also has Yes & No buttons. <br>_
_(5) When we click Yes, then delete the checked photos. <br>_
_(6) When we click No button, return to the previous state(2). <br>_

**Acceptance Test:**

(1) Given precondition, <br>
(2) Click 'delete' button, <br>
(3) Then see if check box appears to each listed photo. <br>
(4) Check some photos, and then check if Ok/Cancel buttons appear <br>
(5) Then, click the 'Ok' button. <br>

### Feature 04: Add memo on a photo in the list of uploaded photos, and edit it

**Actors:** User

**Precondition:** User must signed up and signed in to use private page, user is on the [Private page 1]

**Trigger:** User clicks 'memo' button on the [Private page 1]

**Scenario:** 

_As an initial condition, on the [Private page 1], next to the [big, rectangular empty slot], there's a 'memo' button, initially deactivated. <br>_
_(1) When the [big, rectangular empty slot] is filled with a photo, then the 'memo' button is activated. <br>_
_(2) Then, when user clicks the 'memo' button, the memo slot(initially empty), which is below to the [big, rectangular empty slot], is activated to be modified and Ok & Cancel buttons also appear below to the memo slot. <br>_
_(3) Then, user can type anything to the memo slot. <br>_
_(4) When user clicks Ok, save the modification and deactivate the memo slot. <br>_
_(5) When user clicks Cancel, do not save the modification, and just deactivate the memo slot. <br>_

**Acceptance Test:**

(1) Given precondition, fill the [big, rectangular slot] by uploading a photo, or editing a photo from the [My Images]. <br>
(2) Then click 'memo' button on the [Private page 1]. <br>
(3) When a memo slot appears, write anything <br>
(4) Then click 'Ok' button which also appears below the memo slot. <br>

### Feature 05: Analyze a photo

**Actors:** User 

**Precondition:** User must signed up and signed in to use private page, user is on the [Private page 1]

**Trigger:** User clicks 'Font Analysis!' button on the [Private page 1]

**Scenario:** 

_As an initial condition, on the [Private page 1], next to the [big, rectangular slot], there's a 'Font Analysis!' button, initially deactivated. <br>_
_(1) When the [big, rectangular slot] is filled with a photo, then the 'Font Analysis!' button is activated. <br>_
_(2) When user clicks the 'Font Analysis!' button, then redirect to the [Font Analysis Result]. In the [Font Analysis Result], user can find similar fonts with their corresponding prices(free or need license), popularities, where similarity must ensured(over a certain number). <br>_
_(3) Then, the result is provided with filter, and 'select the font' button. Each item on the result also has a checkbox to select. The filter performs sort by 'similarity'. <br>_
_(4) When user checks a checkbox among result items and then clicks 'select the font' button, the font name of the photo is replaced with the checked item's font name and redirect to the [Private page 1]. <br>_
_(5) On the [Font Analysis Result], when user clicks 'back' button, then do nothing and redirect to the [Private page 1]. <br>_

**Exceptions:**

(1) There's no font over certain similarity <br>
(2) Checking 'multiple' items <br>

**Acceptance Test:**

(1) Given precondition, fills the slot by uploading a new photo, or editing a photo from [My Images]. <br>
(2) Then, click 'Font Analysis!' button and check if we moved to the [Font Analysis Result], and the described table of results appears. <br>
(3) When the result appears, then check any font and click 'select the font' button. <br>

### Feature 06: Upload a design
**Actors:** User who wants to upload his/her design

**Precondition**: The user is signed in, and the comment he/she wants to written by him/her.

**Trigger**: The user clicks `delete` button next to the `commment`. It is only visible when the comment is written by that user.

**Exceptions:** Only the author can delete the comment.

**Accpetance test:**

1. The user in /design. 

1. The user is sent to the page with new uploaded design

### Feature 07: 'Like' another user's design
**Actors:** User who wants to show his/her like to everyone

**Precondition**: The user is signed in, and the photo he/she wants to give a like souuld be visible.
**Trigger**: The user clicks `delete` button next to the `commment`. It is only visible when the comment is written by that user.

**Exceptions:** Only the author can delete the comment.

**Accpetance test:**

1. The user in /design/:design_id/. 

1. The user is sent to the same page, without the designated comment.

### Feature 08: Create comment on another user's design
**Actors:** User who wants to create his/her comment

**Precondition**: The user is signed in, and the comment he/she wants to written by him/her.

**Trigger**: The user clicks `delete` button next to the `commment`. It is only visible when the comment is written by that user.

**Exceptions:** Only the author can delete the comment.

**Accpetance test:**

1. The user in /design/:design_id/. 

1. The user is sent to the same page, without the designated comment.

### Feature 09: Edit comments

**Actors:** User who wants to edit his/her comment

**Precondition**: The user is signed in, and the comment he/she wants to written by him/her.

**Trigger**: The user clicks `edit` button next to the `commment`. It is only visible when the comment is written by that user.

**Exceptions:** Only the author can edit the comment.

**Accpetance test:**

1. The user in /design/:design_id/. 

1. The user is sent to the same page, without the designated comment properly edited.
### Feature 10: Delete comments

**Actors:** User who wants to delete his/her comment

**Precondition**: The user is signed in, and the comment he/she wants to written by him/her.

**Trigger**: The user clicks `delete` button next to the `commment`. It is only visible when the comment is written by that user.

**Exceptions:** Only the author can delete the comment.

**Accpetance test:**

1. The user in /design/:design_id/. 

1. The user is sent to the same page, without the designated comment.

### Feature 11: Update font database

**Actors:** Admin who want to update new fonts

### Feature 12: Update Deep Learning model

**Actors:** Admin who want to update new or improved font detection model

### Feature 13: View list of trending fonts

**Actors:** User who wants to follow trend of fonts

**Precondition:** The user should be logged in

**Trigger:** User clicks "trending fonts" button from menu.

**Scenario:** 

_(1) When the user access Fontopia! [homepage], the user can see a "trending fonts" button from [menu bar]._

_(2) If the user clicks on the button, he/she can move to [trending fonts page], and see list of trending fonts._

**Exceptions:** 

**Acceptance test:** 

(1) When the user moves to Fontopia! homepage, the user can see "trending fonts" button at the [menu bar]
(2) When the "trending fonts" button is clicked, the user is redirected to the [trending fonts page]
(3) [trending fonts page] shows the list of trending fonts.

### Feature 14: View detailed information about specific font

**Actors:** User who wants to know detailed information about specific font

**Precondition:** The user should be logged in

**Trigger:** 
The user access specific font by #1. [font analysis page] of user's uploaded photo, #2. [trending fonts page]. Then user clicks a button "more detail".

**Scenario:**

_(Scenario 1)_

_(1) The user browses [trending fonts page], and find an interesting font._
_(2) The user clicks "more detail" button next to the font, and can move to [detailed font page] of selected font._

_(Scenario 2)_

_(1) The user is watching [font analysis page] of one's uploaded photo, and then select a font._
_(2) The user clicks "more detail" button next to the font, and can move to [detailed font page] of selected font._

**Exceptions:** The selected font is not found or removed from the database.

**Acceptance test:** 

(1) When the user clicks the "more detail" button next to the desired font, the user is redirected to [detailed font page] or [/font/:font_id ].
(2) [detailed font page] shows the detailed font information and download of purchase pages

### Feature 15: Redirect to download link or purchase link

**Actors:** User who wants to get desired font

**Precondition:** The user should be logged in

**Trigger:** The user access detailed information of specific font by [detailed font page]. Then user clicks a hyperlink to download or purchase link.

**Scenario:**

(1) The user is browsing [detailed font page], and desires to get that font.
(2) The user clicks hyperlink in the page, and can move to download or purchase links.

**Exceptions:** Download or purchase links are not found or removed.

**Acceptance test:** 

When the user clicks the hyperlink to download or purchase link, the user can move to download website of desired font

## User Interface Requirements
