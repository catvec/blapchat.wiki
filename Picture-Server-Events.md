# Picture Server Events
This page describes the server events avliable for the picture model.

# Table Of Contents
- [picture.get](#pictureget)
- [picture.create](#picturecreate)

# picture.get
Get picture data.

#### Request
- id (Integer): Id of picture to retrieve

#### Response
- picture (Picture): Picture data

# picture.create
**[HTTP Only]**  
*Note: This action can not be carried out via FCM because it involves uploading a file. Instead it must be called via the HTTP API.*  

Create new picture.

#### Request
- data (String): Image data to upload
- text (String): Text image contains
- share_user_ids ([]Integer): Ids of user which picture owner would like to share picture with

#### Response
- picture (Picture): Picture data uploaded and save in db