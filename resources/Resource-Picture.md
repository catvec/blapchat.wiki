# Picture
Image which platform allows users to view.

## Data
- id (Integer): Unique integer id
- user_id (Integer): Id of user who owns picture
- b2_bucket_id (String): Id of Backblaze B2 (bz2) bucket which picture data is stored in
- b2_file_id (String): Id of bz2 image
- b2_file_name (String): Name of bz2 file
- b2_file_url (String): Url of bz2 file
- text (String): Text that picture contains, `NULL` if none