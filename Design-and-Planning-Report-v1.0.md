# Abstract

This document is a description of our Model-View-Controller, as well as backend API, and implementation plan. It also includes design details such as props, state and related algorithms for each view component.

# 1. System Architecture

The frontend of *Fontopia!* is implemented by React.js library to maximize user experience. For deploying our service we made use of Nginx web server, which is a free and open-source engine which has high reliability. For backend part of *Fontopia!*, we implemented a Django REST API, which used  PostgreSQL DB management system. For ML inference part, we trained our PyTorch model and deployed it with Amazon SageMaker.

<Figure 1. System Architecture Overview>

![Overview](https://user-images.githubusercontent.com/12743061/97775199-3c954700-1ba2-11eb-841a-92241737160c.png)

We followed MVC design pattern for constructing high-level architecture of *Fontopia!* service. We implemented React components for each user view from website. To interact with backend and database we defined several REST API endpoints, which connected frontend and backend components of *Fontopia!* service.

<Figure 2. MVC structure of the project>

![MVC](https://user-images.githubusercontent.com/12743061/97775227-6babb880-1ba2-11eb-9817-25dbc195b29b.png)

## Model

The diagram of Fig. 3 shows Django models defined in our backend service. One-to-many relationship is denoted with a line with a circle at one end. Many-to-many relationship is denoted with a line with circles at both end.

<Figure 3. Django Models' UML diagram>

![Model](https://user-images.githubusercontent.com/12743061/97775273-be857000-1ba2-11eb-8a74-b10a9001d46d.png)

The following is the description of each model.

### `FontopiaUser`

#### Description

`FontopiaUser` model extends Django default User model so that we are able to add a custom field for storing nickname for each user. More fields can be added further in the final products.

#### Fields

- `username`: CharField (inherited)
- `password`: CharField (inherited)
- `email`: CharField (inherited)
- `nickname`: TextField

### `Photo`

#### Description

This model represents photos that users uploaded for analysis.

#### Fields

- `author`: ForeignKey → FontopiaUser (related_name: my_photos)
- `width`, `height`: IntegerField
- `image_file`: FileField
- `is_analyzed`: BooleanField
- `analyzed_at`: DateTimeField
- `selected_font`: nullable ForeignKey → Font
- `memo`: TextField
- `metadata`: JSONField (containing date, location, etc.)

### `Finding`

#### Description

This model represents a result of analysis of each photo.

#### Fields

- `photo`: ForeignKey → Photo (related_name: findings)
- `font`: ForeignKey → Font
- `probability`: FloatField

### `Font`

#### Description

This model represents a set of fonts.

#### Fields

- `name`: CharField
- `is_free`: BooleanField
- `license_summary`: TextField
- `license_detail`: JSONField (listing available pricing options)
- `manufacturer`: CharField
- `view_count`: IntegerField

### `Article`

#### Description

This model represents a set of articles.

#### Fields

- `author`: ForeignKey → FontopiaUser (related_name: my_articles)
- `created_at`: DateTimeField
- `last_edited_at`: DateTimeField
- `title`: CharField
- `content`: TextField
- `image_file`: FileField
- `liked_users`: ManyToManyField → FontopiaUser (related_name: liked_articles)
- `view_count`: IntegerField

### `Comment`

#### Description

This model represents a set of comments.

#### Fields

- `author`: ForeignKey → FontopiaUser (related_name: my_comments)
- `article`: ForeignKey → Article (related_name: comments)
- `created_at`: DateTimeField
- `last_edited_at`: DateTimeField
- `content`: TextField

## View

The following is the overview of all available browser views. More detailed explanation is covered in the next section.

### 1. `/article`

- Contains `ArticleList` component
- User can view the list of recent articles

The props are:

- `fetchEndpoint`: `/api/article`

### 2. `/signin`

- Contains `Signin` component
- User can login with entering username and password

The props are: None

### 3. `/signup`

- Contains `Signup` component
- User can create a new account for *Fontopia!* website

The props are: None

### 4. `/my-page`

- Contains `PhotoList` component
- `ArticleList` component containing those updated of written by the current user
- Only recent 5 photos and articles are displayed

The props are:

- `fetchEndpoint`: `/api/my-page`

### 5. `/my-page/photo`

- Contains `PhotoList` component containing those written by the current user
- Requires authentication
- User can view the full list of all the photos uploaded by him/her
- `fetchEndpoint`: `/api/photo/my`

### 6. `/my-page/photo/:photo_id`

- Contains `PhotoDetail` component of selected photo
- User can view the photo specified and the details of the photo

The props are:

- `photo_id`: `photo_id` matched from URL

### 7. `/my-page/photo/:photo_id/report`

- Contains `Report` component of selected photo
- User can view the ML inference report of the photo specified

The props are:

- `photo_id`: `photo_id` matched from URL

### 8. `/my-page/article`

- Contains `ArticleList` component that is also used in `/article`, but containing only those written by the current user
- Requires authentication

The props are:

- `fetchEndpoint`: `/api/article/my`

### 9. `/font`

- Contains `FontList` component

The props are: None.

### 10. `/font/:font_id`

- Contains `FontDetail` component

The props are:

- `font_id`: `font_id` matched from URL

### 11. `/article/create`

- Contains `ArticleEdit` component
- Requires authentication

The props are:

- `originalArticle`: `-1`

### 12. `/article/:article_id`

- Contains `ArticleDetail` component

The props are:

- `article_id`: `article_id` matched from URL

### 13. `/article/:article_id/edit`

- Contains `ArticleEdit` component
- Requires authentication

The props are:

- `originalArticle`: `article_id` matched from URL

## Controller

Frontend views and backend models are connected with REST API calls.  The diagram below exhibits the overview of these connections.

![Controller](https://user-images.githubusercontent.com/12743061/97775270-ae6d9080-1ba2-11eb-8cdb-67c20db4f249.png)

# 2. Design Details
## Frontend Components

### Signin

#### Props

None.

#### States

- `email`: Initially null.
- `password`: Initially null.

#### Details

After mounting, `onInit()` is called.

This component displays a login form. It contains:

- Email input, tied to callbacks `onEmailInputChanged()`.
- Password input, tied to callbacks `onPasswordInputChanged()`.
- Signin button
- Signup page button

On clicking signin button, `onSigninClicked()` is called. 

On clicking signup button, the user is redirected by **pushing history** to `/signup`.

#### Algorithms

- `onInit()`: If the user is already logged-in, the user is redirected by **pushing history** to `/my-page`.
- `onEmailInputChanged()`: Set `email` state as input.
- `onPasswordInputChanged()`: Set `password` state as input.
- `onSigninClicked()`: Send request `PUT /api/signin` with JSON body; its `email` field is the argument `email`, and its `password` field is the argument `password`.
- 

### Signup

#### Props

None.

#### States

- `email`: Initially an empty string (`''`).
- `password`: Initially an empty string (`''`).
- `nickname`: Initially an empty string (`''`).

#### Details

After mounting, `onInit()` is called.

This component displays a login form. It contains:

- Email input, tied to callbacks `onEmailInputChanged()`.
- Password input, tied to callbacks `onPasswordInputChanged()`.
- Password input, tied to callbacks `onNicknameChanged()`.
- Signup button

On clicking signup button, `onSignupClicked()` is called, and the user is redirected by **pushing history** to `/signin`.

#### Algorithms

- `onInit()`: Do nothing.
- `onEmailInputChanged()`: Set `email` state as input.
- `onPasswordInputChanged()`: Set `password` state as input.
- `onNicknameInputChanged()`: Set `nickname` state as input.
- `onSignupClicked()`: Send request `POST /api/signup` with JSON body; its `email` field is the argument `email`, its `password` field is the argument `password`, and its `nickname` field is the argument `nickname`.

### PhotoList

#### Props

None.

#### States

- `image_file`: Image file field that user uploaded. Initially `null`.
- `is_delete_clicked`: Boolean value of whether the user clicked delete button. Initially `false`.
- `list`: List of photos that are objects, containing keys of: `id`, `uploaded_datetime`, `image_file`, and `is_checked`. Initially empty.

#### Details

After mounting, `onInit()` is called.

This component shows a list of photos. The list contains photos with a gallery view, ordered **from most recently uploaded to least**. The list is displayed as an HTML tag of `<gallery>`, and photos are displayed with gallery view.

If `is_delete_clicked` is true, show check boxes for each photos and set `is_checked` value of photos as user clicks.

On clicking name of each font, the user is redirected by **pushing history** to `/my-page/photo/:photo_id` with its corresponding photo ID.

On clicking upload new image button, `onUploadClicked()` is called. 

On clicking delete image button, `onDeleteClicked()` is called. 

#### Algorithms

- `onInit()`: Send request of `GET /api/photo` to retrieve a list of photos. The result is stored in `list`.
- `onBrowsePage(n)`: Send request of `GET /api/font?page=${n}` to retrieve a list of fonts in that page. The result is stored in `list`.
- `onUploadClicked()`: Open system dialog and request to user for image file. Requested image file is saved in `image_file`. Send `POST /api/photo/` with JSON body; its `image_file` field is the argument `image_file`. If the user cancels, send nothing.
- `onDeleteClicked()`: If `is_delete_clicked` is false, set it true and return. Else if `is_delete_clicked` is true, send request of `DELETE /api/photo/:photo_id` for photos whose `is_checked` value is true. Set `is_delete_clicked` false and return.

### PhotoDetail

#### Props

- `photo_id`: The ID of the photo to view.

#### State

- `image_file`: Image file of the photo.
- `memo`: Memo of photo.
- `selected_font`: Name of font that the user have chosen after font analysis.
- `is_analyzed`: Boolean value of whether the photo has been analyzed.

#### Details

After mounting, `onInit()` is called.

This component displays an detailed information of selected photo. It contains:

- Image of photo.
- Memo of photo, tied to callbacks `onMemoChanged()`. The memo is displayed as a modifiable text area so that the user can easily edit memo.
- Selected_font
- Update memo button
- Font analysis button

On changing memo in text area, `onMemoChanged()` is called.

name of each font, the user is redirected by **pushing history** to `/my-page/photo/:photo_id` with its corresponding photo ID.

On clicking update memo button, `onUpdateMemoClicked()` is called. 

On clicking Font analysis button, the user is redirected by **pushing history** to `/my-page/:photo_id/report` with its corresponding photo ID.

#### Algorithms

- `onInit()`: Send request of `GET /api/article/${article_id}` to fetch the article content into state `article` object. Then, call `loadComment()`.
- `onMemoChanged()`: Set `memo` state as text area.
- `onUpdateMemoClicked()`: Send `PUT /api/photo/:photo_id` with JSON body whose `memo` field is the argument `memo`.

### FindingList

#### Props

- `photo_id`: Primary key for `Photo` model (an integer).

#### States

`selected_font`: Id of selected font by user.

`findings`: List of findings. Each findings is of form: 

- `font_id`: Id of font of the finding
- `font_name`: Name of the font of the finding
- `probability`: In finding model field
- `is_free`: In finding model field
- `license_summary`: In finding model field

Initially empty.

#### Details

After mounting, `onInit()` is called.

This component shows a list of findings of photo. The list contains **5** findings of recognized fonts in photo, ordered **from most probable to least**. The list is displayed as an HTML tag of `<table>`, each row corresponding to a finding. The columns of the table should be:

- Font name (from `name` field of font model). Should be clickable, as described below.
- Probability. ML model predict
- License information. If the font is free (`is_free === True`), this column should contain "Free" without quotes in **green**. If not, this column should contain corresponding license information in **red**. Examples are: "Proprietary (purchase)" or "Proprietary (subscription)" without quotes; in general, `Proprietary (${license_summary})`.
- Checkbox. On clicking radio_button of each finding, `onRadioClicked(font_id)` is called.

On clicking name of each finding, the user is redirected by **pushing history** to `/font/:font_id` with `font_id`.

#### Algorithms

- `onInit()`: Send request of `GET /api/photo/:photo_id/report` to retrieve a list of findings. Filter out findings whose photo_id is not `photo_id`. Then set the states `selected_font` and `findings`.
- `onRadioClicked(font_id)`: send request of `PUT /api/photo/:photo_id` with JSON body whose `selected_font` field is the argument `selected_font`.

### Report

#### Props

photo

- `photo_id`: Primary key for `Photo` model (an integer).

#### States

- `image_file`: Image file of photo
- `memo`: Memo of photo

#### Details

After mounting, `onInit()` is called.

This component shows a report of founded fonts of photo recognized by ML model. It contains image of photo, memo, and  `FindingList` component. `FindingList` component get `photo_id` as props.

#### Algorithms

- `onInit()`: Send request of `GET /api/photo/:photo_id` to retrieve a photo whose id is `photo_id`. Then set the states `findings`.

### ArticleList

#### Props

- `fetchEndpoint`: From where the list should fetch the data be populated.

#### States

- `list`: List of articles that are objects, containing keys of: `id`, `title`, `comment_count`, and `author_name`. Initially empty.

#### Details

After mounting, `onInit()` is called.

This component shows a list of articles. The list is paginated and contains articles with **page size 20**, ordered **from most recent to least**. The list is displayed as an HTML tag of `<table>`, each row corresponding to an article from `list` state. The columns of the table should be:

- ID (from `id` field)
- Title with the number of comments (from `title` and `comment_count` field). The title part should be displayed **bold**. The number of comments should be in square brackets and be omitted if zero, as in "**My Title** [5]" or "**My Title without comments**" without quotes. Title is truncated with ellipsis if too long, but the number of comments should be always visible if nonzero. The whole text should be clickable, as described below.
- Author name (from `author_name` field)

Also, there are **page browsing buttons** at the bottom. The list initially displays **page no. 1**. There are buttons for browsing:

- First page
- Previous page
- Pages from (current_page - 5) to (current_page - 1) (if exists)
- Pages from (current_page + 1) to (current_page + 5) (if exists)
- Next page
- Last page

On clicking any of these buttons, `onBrowsePage(n)` is called accordingly.

On clicking title of each article, the user is redirected by **pushing history** to `/article/:article_id` with its corresponding article ID.

#### Algorithms

- `onInit()`: Send request of `GET ${fetchEndpoint}` to retrieve a list of articles. The result is stored in `list`.
- `onBrowsePage(n)`: Send request of `GET ${fetchEndpoint}?page=${n}` to retrieve a list of articles in that page. The result is stored in state `list`.

### FontList

#### Props

None.

#### States

`list`: List of fonts that are objects, containing keys of: `id`, `name`, `manufacturer_name`, `license` and `view_count`. Initially empty.

#### Details

After mounting, `onInit()` is called.

This component shows a list of fonts. The list is paginated and contains fonts with **page size 20**, ordered **from most popular to least**. The list is displayed as an HTML tag of `<table>`, each row corresponding to a font. The columns of the table should be:

- Font name (from `name` field). Should be clickable, as described below.
- Manufacturer (from `manufacturer_name` field).
- License information. If the font is free (`license.is_free === True`), this column should contain "Free" without quotes in **green**. If not, this column should contain corresponding license information in **red**. Examples are: "Proprietary (purchase)" or "Proprietary (subscription)" without quotes; in general, `Proprietary (${license.type})`.
- View count (from `view_count` field).

Also, there are **page browsing buttons** at the bottom. The list initially displays **page no. 1**. There are buttons for browsing:

- First page
- Previous page
- Pages from (current_page - 5) to (current_page - 1) (if exists)
- Pages from (current_page + 1) to (current_page + 5) (if exists)
- Next page
- Last page

On clicking any of these buttons, `onBrowsePage(n)` is called accordingly.

On clicking name of each font, the user is redirected by **pushing history** to `/font/:font_id` with its corresponding font ID.

#### Algorithms

- `onInit()`: Send request of `GET /api/font` to retrieve a list of fonts. The result is stored in `list`.
- `onBrowsePage(n)`: Send request of `GET /api/font?page=${n}` to retrieve a list of fonts in that page. The result is stored in `list`.

### FontDetail

#### Props

- `id`: Primary key for `Font` model (an integer).

#### States

`data`: An object containing keys of: `id`, `name`, `manufacturer_name`, `license` and `view_count`. Initially empty.

#### Details

After mounting, `onInit()` is called.

This component shows details about a specific font. It contains each detail, prepended by heading. Formally it contains:

- Font name (from `name` field).
- Manufacturer (from `manufacturer_name` field).
- License information. If the font is free (`license.is_free === True`), this section should contain "Free" without quotes in **green**. If not, this column should contain "Non-free" without quotes in **red**. Either case, detailed license information (from `license.detail`) follows.
- View count (from `view_count` field).

#### Algorithms

- `onInit()`: Send request of `GET /api/font/${id}` to retrieve a list of fonts. The result is stored in `data`.

### ArticleEdit

#### Props

- `originalId`: The ID of the article to edit, or `-1` if creating.

#### State

- `originalArticle`: The data of the original article, as an object having at least `title` and `content` as key. If not loaded yet, the value is `null`.
- `title`, `content`: Title and content of the current article for 2-way binding. Initially, an empty string.
- `is_submitting`: Boolean value of whether the article is being submitted. Initially `false`.

#### Other Properties

- `img`: Ref for `<input>` for image file upload

#### Details

After mounting, `onInit()` is called.

This component displays a form that can be used for creating or editing an article.

If `originalId` is not `-1` but `originalArticle` is `null`, the component is still loading and should show as a text-based loading message.

Otherwise, it should display a form with two modifiable text boxes, each for title and content. Title should be `<input>` and content should be `<textarea>`, whose values are controlled via 2-way binding (with `onChange` and `value` attributes) with states `title` and `content`.

Between the title and the content, there is a form for image upload, implemented in HTML as `<input type="file">`. Also, `ref` attribute of this form should be tied to `this.img` of the component (see: [https://reactjs.org/docs/uncontrolled-components.html#the-file-input-tag](https://reactjs.org/docs/uncontrolled-components.html#the-file-input-tag)).

At the bottom there is a submit button that says "Submit" without quotes. This button should be a `<input type="submit">` tag.

The three inputs, namely title, image and content, together with the submit button, are grouped in a single `<form>` with `onSubmit()` callback method.

#### Algorithms

- `onInit()`: if `originalId` is not `-1`, send request of `GET /api/article/${originalId}` to fetch the article content into state `originalArticle` and also fill in the states `title` and `content` with the retrieved article.
- `onSubmit()`: if any of the title, image or content is empty, alert the user and quit. Otherwise, first set the state `is_submitting` to `true`. Asynchronously submit the article to corresponding endpoint: if `originalId` is -1, `POST /api/article/`; otherwise, `PUT /api/article/${originalId}`. On any result, set the state `is_submitting` to `false`. The result should be in JSON dict, where the Boolean field `success` represents whether the operation succeeded, an optional `error` field contains a string containing error message and `article` field is a dict containing the created (or updated) article object.
    - If the operation succeeded (`result.success == true`), use the `id` field in the article object to redirect to `/article/${id}` by pushing into history.
    - If the operation failed (`result.success == false`), alert the user with the `error` field.

### ArticleDetail

#### Props

- `article_id`: The ID of the article to view.

#### State

- `loaded`: Whether the article has been loaded. Defaults to `false`.
- `is_deleting`: Whether the article is being deleted. Defaults to `false`.
- `is_deleted`: Whether the article has been deleted. Defaults to `false`.
- `is_sending_like`: Whether the user is Like-ing or un-Like-ing this article. Defaults to `false`.
- `article`: An object containing an article. It contains the following fields:
    - `title`: Title of the article.
    - `author`: Username of the author of the article.
    - `created_at`, `last_edited_at`: Time of creation and last modification.
    - `image_url`: URL of the image.
    - `content`: Content of the article.
    - `is_owner`: Boolean value of whether the article being viewed is owned by the session user.
    - `like_count`: Number of likes.
    - `is_liked`: Boolean value of whether the article being viewed is liked by the session user.
- `comments`: List of comments. Each comment is of form:
    - `author`: Username of the author of the comment.
    - `created_at`, `last_edited_at`: Time of creation and last modification.
    - `content`: Content of the comment.

#### Details

After mounting, `onInit()` is called.

If `loaded` is false, show a text-based loading message. If `is_deleted` is `true`, redirect to `/article`. Otherwise, the component should behave as follows.

This component displays an article and its comments. The component consists of a few rows in `<div>`s, that are in order as:

- Title, in `<h3>`, from state `article.title`
- Username of the author from state `article.author`
- Last creation and modification date & time, in gray text, from state `article.created_at` and `article.last_edited_at`
- Image, in `<img>`, from state `article.image_url`
- Content, where each line corresponds to `<p>`, from state `article.content`
- Like button, tied to callback `onLike()`. The button should be highlighted (i.e. have a distinct `background-color`) if `article.is_liked` is `true`. This button should be disabled if state `is_liking` is `true`. Next to the button should be a text containing number of likes, as in "5 Likes" or "1 Like", from state `article.like_count`.
- Edit and Delete button, tied to callbacks `onEdit()` and `onDelete()` each. This row should only be visible if `article.is_owner` is `true`. Delete button should be disabled if `is_deleting`.
- List of comments. This is delegated to `CommentList` component, with props:
    - `comments`: state `comments`
    - `onDelete`: `onDeleteComment` bound to this component
    - `onSubmit`: `onSubmitComment` bound to this component

#### Algorithms

- `onInit()`: send request of `GET /api/article/${article_id}` to fetch the article content into state `article` object. Then, call `loadComment()`.
- `loadComment()`: first, set the state `loaded` to `false`. send request of GET `/api/article/${article_id}/comment` to fetch the comment list to state `comments` object. Set the state `loaded` to `true`.
- `onEdit()`: redirect to `/article/${article_id}`.
- `onDelete()`: first, set state `is_deleting` to true. Then, send request of `DELETE /api/article/${article_id}`. As soon as the response JSON object (call `response`) is retrieved, set state `is_deleting` to false, and do the following:
    - If the boolean field `response.success` is `true`, set state `is_deleted` to true.
    - Otherwise, alert the user with the string `response.error`.
- `onDeleteComment(c)`: send request of `DELETE /api/comment/${id}`. The response will be in JSON; call it `response`. If the boolean field `response.success` is `true`, call `loadComment()`. Otherwise, alert the user with the string `response.error`.
- `onSubmitComment(target, content)`:
    - If `target != -1`, send request of `PUT /api/comment/${id}` with JSON body whose `content` field is the argument `content`.
    - Otherwise, send request of `POST /api/comment` with JSON body; its `content` field is the argument `content`, and its `article` field is `article_id` props.
    - The response will be in JSON; call it `response`. If the boolean field `response.success` is `true`, call `loadComment()`. Otherwise, alert the user with the string `response.error`.
- `onLike()`: first, set state `is_sending_like` to true. Send request to `/api/article/${article_id}/like`, with method `DELETE` if `article.is_liked` or `POST` if not. The response will be in JSON; call it `response`. First, set state `is_sending_like` to false regardless of the response.
    - If the boolean field `response.success` is `true`, set state `article.like_count` to `response.like_count`, and toggle the state `article.is_liked`.
    - Otherwise, alert the user with the string `response.error`.

### CommentList

#### Props

- `comments`: The list of comments to display. Each comment is an object containing `author`, `created_date`, `last_edited_at`, and `content`.
- `onDelete`: Function to be called when user tries to delete a comment.
- `onSubmit`: Function to be called when user tries to submit a comment.

#### State

- `comment_body`: The body of new comment. Defaults to `''` (an empty string).
- `edit_target`: ID of the comment being edited, or `-1` (the default) if the user is writing a new comment.

#### Details

This component displays a list of comments. Each comment is displayed in its own `<div>`, that contains the following: (here, denote the comment object as `c`)

- Username of the author from `c.author`
- Last creation and modification date & time, in gray text, from `c.created_at` and `c.last_edited_at`
- Content, where each line corresponds to `<p>`, from state `c.content`
- Edit and Delete button, tied to callbacks `onClickEdit(c)` and `onClickDelete(c)` each. This row should only be visible if `c.is_owner` is `true`. Edit button should say "Cancel" if `c.id` equals to state `edit_target`.

The whole row should be highlighted (that is, should have a distinct `background-color`) if `c.id` equals to `edit_target`.

At the bottom is a `<textarea>` where user can enter a new comment. This is controlled via 2-way binding with state `comment_body` and `onChange()` callback.

There is a `<input>` button next to the text area, whose attribute `type` equals to `submit`. The `onSubmit()` callback of this button is tied to `onClickSubmit()`.

#### Algorithms

- `onInit()`: send request of `GET /api/article/${article_id}` to fetch the article content into state `article` object. Then, set the state `loaded` to true.
- `onClickEdit(c)`: Set state `edit_target` to `c.id` and state `comment_body` to `c.content`.
- `onClickDelete(c)`: Call the props function `onDelete(c)`.
- `onClickSubmit()`: Call the props function `onSubmit(edit_target, comment_body)` where both arguments are from state.

## Backend API
<table><thead><tr><th>Model</th><th>API</th><th>GET</th><th>POST</th><th>PUT</th><th>DELETE</th></tr></thead><tbody><tr><td>FontopiaUser</td><td>/api/signup</td><td></td><td>Create new user</td><td></td><td></td></tr><tr><td></td><td>/api/signin</td><td></td><td>sign in </td><td></td><td></td></tr><tr><td></td><td>/api/signout</td><td></td><td>sign out</td><td></td><td></td></tr><tr><td>Photo</td><td>/api/photo</td><td>View all photos</td><td>Upload new photo</td><td></td><td></td></tr><tr><td></td><td>/api/photo/:photo_id</td><td>View a photo specified</td><td></td><td>check corresponding font among results</td><td>Delete a photo specified</td></tr><tr><td>Finding</td><td>/api/photo/:photo_id/report</td><td>Query a ML inference report</td><td></td><td></td><td></td></tr><tr><td>Article</td><td>/api/article</td><td>View all articles</td><td>Create an article</td><td></td><td></td></tr><tr><td></td><td>/api/article/:article_id</td><td>view an article specified</td><td></td><td>edit an article specified</td><td>delete an article specfied</td></tr><tr><td></td><td>/api/article/:article_id/like</td><td>view number of 'like's</td><td>like a article</td><td></td><td>undo like the article</td></tr><tr><td>Comment</td><td>/api/article/:article_id/comment</td><td>view all comments of the article specified</td><td>Create a new comment</td><td></td><td></td></tr><tr><td></td><td>/api/comment/:comment_id</td><td>view a comment specified</td><td></td><td>edit a comment specified</td><td>delete a comment specified</td></tr><tr><td>Font</td><td>/api/font</td><td>view all fonts</td><td></td><td></td><td></td></tr><tr><td></td><td>/api/font/:font_id</td><td>view detailed font info</td><td></td><td></td><td></td></tr></tbody></table>

# 3. Implementation Plan

<table class="collection-content"><thead><tr><th>Feature</th><th>Sprint #</th><th>Assignee</th></tr></thead><tbody><tr><td>Model Implementation</td><td>2</td><td>JaeWook Lee</td></tr><tr><td>View /signin</td><td>3</td><td>JeSeong Jeong</td></tr><tr><td>View /signup</td><td>3</td><td>JeSeong Jeong</td></tr><tr><td>View /my-page</td><td>3</td><td>JeSeong Jeong</td></tr><tr><td>View /my-page/photo</td><td>3</td><td>JeSeong Jeong</td></tr><tr><td>View /my-page/photo/:photo_id</td><td>3</td><td>JeSeong Jeong</td></tr><tr><td>View /my-page/photo/:photo_id/report</td><td>3</td><td>JeSeong Jeong</td></tr><tr><td>View /article, /my-page/article</td><td>3</td><td>SeungWon Shin</td></tr><tr><td>Component ArticleList</td><td>3</td><td>SeungWon Shin</td></tr><tr><td>View /article/create, /article/:article_id/edit</td><td>3</td><td>SeungWon Shin</td></tr><tr><td>Component ArticleEdit</td><td>3</td><td>SeungWon Shin</td></tr><tr><td>View /article/:article_id</td><td>3</td><td>SeungWon Shin</td></tr><tr><td>Component ArticleDetail</td><td>3</td><td>SeungWon Shin</td></tr><tr><td>Component FontDetail</td><td>3</td><td>SeungWon Shin</td></tr><tr><td>Component FontList</td><td>3</td><td>SeungWon Shin</td></tr><tr><td>View /font, /font/:font_id</td><td>3</td><td>SeungWon Shin</td></tr><tr><td>API /api/signup, /api/signin, /api/signout</td><td>3</td><td>HeeJin Moon</td></tr><tr><td>API /api/article, /api/article/*</td><td>3</td><td>HeeJin Moon</td></tr><tr><td>API /api/photo, /api/photo/*</td><td>3</td><td>HeeJin Moon</td></tr><tr><td>API /api/font, /api/font/*</td><td>3</td><td>HeeJin Moon</td></tr><tr><td>ML model integration</td><td>4</td><td>SeungWon Shin</td></tr></tbody></table>

# 4. Testing Plan

The testing will mostly be done in an automatic manner to minimize human errors and efforts taken to corret those.

The frontend components and algorithms are to be tested with Jest as covered in the practice sessions of the class. Since the design details lay out the requirements clearly, each component can be examined in unit-test manner.

The backend APIs are to be tested mainly with testing mechanisms provided by Django. Django automates the procedures of building and clearing mock databases and ensuring consistent test behaviors.

The backend machine learning models are to be manually trained, examined and uploaded to the computing server.
