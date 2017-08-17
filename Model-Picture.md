# Picture
Image which platform allows users to view.

## Data
- id (Integer): Unique integer id
- user_id (Integer): Id of user who owns picture
- b2_bucket_id (String): Id of Backblaze B2 (bz2) bucket which picture data is stored in
- b2_file_id (String): Id of bz2 image
- b2_file_name (String): Name of bz2 file
- b2_file_url (String): Url of bz2 file
- text (String): Text which picture contains

## Actions
### GET
Get picture data.

#### Request
- id (Integer): Id of picture to retrieve

#### Response
- picture (Picture): Picture data

### [HTTP] POST
*Note: This action can not be carried out via the Event Bus because it involves uploading a file. Instead it must be called via the HTTP API.*  

Create new picture.

#### Request
- data (String): Image data to upload
- text (String): Text image contains

#### Response 