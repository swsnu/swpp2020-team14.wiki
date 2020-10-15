# Team 14 : Fontopia!

## Abstract

  &nbsp;&nbsp;&nbsp;&nbsp;These days, design has been evolved along with the rapid growth of industries.
  However, as the industries gets bigger and more complexed, the demand for 'neat design' has grown
  so that the spotlight moved to the '**fonts**'.

  &nbsp;&nbsp;&nbsp;&nbsp;As such, tons of fonts are being released every year, but there are still many issues including copyright.
  We aim '**Font detection & Recommendation Service**' to resolve these issues. We also provide several personal services as well.  

## Customer

  &nbsp;&nbsp;&nbsp;&nbsp;Our target involves both **professional typographic designers**, 
  and **everyone who wants to create a PowerPoint slide or a poster**
  **with beautiful typesettings**

## Competitive landscape

  &nbsp;&nbsp;&nbsp;&nbsp;Our service supports both English and Korean, with better performance, 
  comparison with other services such as '**WhatTheFont**', '**What Font Is**', '**국립한글박물관**'.<br><br>
  ![table](https://user-images.githubusercontent.com/37866832/96076845-4bfd6a80-0ee9-11eb-8c3a-882eaa379efb.png)



## User stories

### Feature 01: Upload new photo

**Actors:** User who wants to check the font of a photo  

**Precondition:** User must signed up& signed in to use private page

**Trigger:** User clicks 'upload a new photo' button on the [Private page 1]

**Scenario:** <br>

_(1) On the [Private page 1], there's a [big, rectangular empty slot]. Once user clicks 'upload a new photo' button next to the [big, rectangular empty slot], then <br>_
_(2) The browse window pops up. User must select the photo to upload by clicking Ok button. If user clicks cancel button, return to the previous state. <br>_
_(3) Then the empty slot is filled by the photo._<br>
_(4) The photo has 'memo' property, 'font name' property below the [big, rectangular empty slot]. These are initially empty, and updated by clicking 'memo' or 'find' respectively._<br>
_(5)  The uploaded photo is also added to the (Private)list of photos_<br>

**Exceptions:** The list of uploaded photos is full

**Acceptance Test:**

(1) User, who signed up our website, moves to [Private page 1], and then clicks 'upload a new photo' button.<br>
(2) Then browse window pops up to find a photo. User select a photo in his/her local device, clicking Ok button.<br>
(3) The empty slot in the [Private page 1] is filled with the selected photo.<br>

### Feature 02: View my photos

**Actors:** User who wants to view the list of uploaded photos, and corresponding fonts

**Precondition:** User must signed up& signed in to use private page

**Trigger:** User clicks 'my photos' button on the [Private page 1]

**Scenario:**

_(1) On the [Private page 1], next to the [big, rectangular empty slot], there's a_
_'my photos' button. Once the button is clicked, then move to the [Private page 2]. _<br>
_(2) The [Private page 2] shows uploaded photos, sorted by date. The page also provides 'delete' buttons._<br>
_(3) If user clicks 'a' photo, then 'edit' button appears. Once click the 'edit' button,_
_then return to the [Private page 1], while the empty slot is filled with the selected photo. _<br>

_**Exceptions:** The list of photos is already empty_

**Acceptance Test:**

(1) User, who signed up our website, moves to [Private page 1], and then clicks 'my photos' button.<br>
(2) Then, move to the [Private page 2], which shows user list of uploaded photos sorted by date.<br>
(3) Pick any photo, and see if edit button appears. Click the edit button and check if we returned to the [Private page 1], where the empty slot is filled with the selected photo. <br>

### Feature 03: Delete photo

**Actors:** User who wants to delete a photo from the list of uploaded photos

**Precondition:** User must signed up& signed in to use his/her [Private page 2]

**Trigger:** User clicks 'delete' button on the [Private page 2]

**Scenario:** 

_(1) Check box appears for each photo, which is shown on the list._
_Ok button, Cancel button also appear on the page<br>_
_(2) If we check these checkbox, and click Ok button, <br>_
_show a prompt saying "Delete these items. Do you want to continue?"_<br>
_This prompt also has Yes or No button. If we click Yes, then delete the checked photos._<br>
_(3) If we click Cancel button, return to the previous state(2. View my photos), regardless of checked items._<br>

**Exceptions:** User didn't check anything, but clicks Ok button

**Acceptance Test:**

(1) User, who signed up our website, moves to [Private page 1], and then clicks 'my photos' button.<br>
(2) Then, move to the [Private page 2], which shows user list of uploaded photos sorted by date.<br>
(3) Click 'delete' button on the [Private page 2], then see if check box appears to each listed photo.<br>
(4) Check some photos, and check if Ok/Cancel buttons appear. And then, click 'Ok' button.<br>

### Feature 04: Add memo (and edit it after) to photo

**Actors:** User who wants to add a memo on a photo in the list of uploaded photos

**Precondition:** User must signed up& signed in to use private page

**Trigger:** User clicks 'memo' button on the [Private page 1]

**Scenario:** 

_(1) The 'memo' button is next to the [big, rectangular empty slot]. Once user clicked the_
_memo button, then the memo slot(initially empty), which is below to the [big, rectangular empty slot], is activated to be modified._<br>
_(2) Ok& Cancel button also appear below to the memo slot. By clicking Ok, save the modification. and deactivate the memo slot. If we click Cancel, do not save the modification, and just deactivate the memo slot._<br>

**Exceptions:** The [big, rectangular empty slot] is empty

**Acceptance Test:**

(1) User, who signed up our website, fills the empty slot by above features(1 or 2).<br>
(2) Click 'memo' button on the [Private page 1]. If a memo slot appears, write anything and then click 'Ok' button which also appears below the memo slot.<br>

### Feature 05: View font analysis of photo

**Actors:** User who wants to analyze an photo from the list of uploaded photos 

**Precondition:** User must signed up& signed in to use private page

**Trigger:** User clicks 'Find' button on the [Private page 1]

**Scenario:** 

_(1) Next to the [big, rectangular empty slot], there is a 'Find' button. Once the button is clicked, then_ 
_Find similar fonts, where similarity must ensured(over a certain number), by DL.<br>_
_(2) Note that each font is not just a font. It also includes similarity, price(including ) and popularity(User cannot modify the popularity. It's modified by administrator on DB)_<br>
_(3) Provides the corresponding result with filter, 'select the font' button. Each item on the result also has a checkbox to select. The filter performs sort by 'similarity' or 'price' or 'popularity'. This result is below to the memo slot._<br>
_(4) If check a checkbox among result items and then click 'select the font' button, the font name of the photo is replaced with the checked item's font name_<br>

**Exceptions:**

(1) The [big, rectangular empty slot] is empty<br>
(2) There's no font over certain similarity<br>
(3) checking 'multiple' items<br>

**Acceptance Test:**

(1) User, who signed up our website, fills the empty slot by above features(1 or 2).<br>
(2) Click 'Find' button. Check if the described table of results appears. Check any font, and click 'select the font' button. <br>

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

(Scenario 1)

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
