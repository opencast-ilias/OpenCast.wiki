# Description
With this feature, users are able to either upload thumbnail or to set a timepoint of the uploaded video to extract the thumbnail from during the video upload.

# Requirements
- Opencast 15 or higher
- Opencast **ingest** service
- Opencast Workflows with thumbnail support [(use this documentation)](https://github.com/user-attachments/files/15915449/Documentation_.Upload.of.thumbnail.pdf)
- ILIAS 8
- Plugin branch `release_8`, version 8.1.1 or higher

# Configurations
## Navigation
Admins can find the related page for thumbnails configuration under:

OpenCast plugin configuration > Settings > Thumbnails

## Setting options
- **Enable thumbnail Upload**: Enabling this will provide the feature to the end users.
  - **Accepted File Types**: File types accepted to be uploaded as thumbnail.
  - **Upload Mode**: several modes of providing this feature to the end user.
    - Both: Users must select one mode (either by file upload ot timepoint)
    - Timepoint: a timepicker input is provided to the users to select the timepoint of the video from whihc the thumbnail should be extracted.
    - File Upload: a file input to upload thumbnail file is provided to the users.

**Extra**: By default, `straightToPublishing` workflow parameter must be set to active, in order for this feature to work. This is because having `straightToPublishing` deactivated, puts the event in cutting mode, by which no thumbnail process is performed.

## Overview

![Screenshot 2024-07-12 at 14 16 17](https://github.com/user-attachments/assets/9ae34b83-d0ea-43bc-841c-74f7f33ddee8)


## Extra Configuration Change:
After installing the new workflows to support the thumbnail upload, admins must change the "Processing Workflow ID" config setting to reflect the new workflow id under:

OpenCast plugin configuration > Settings > Events

After that the Wokflow Parameters must be freshly loaded from the API using "Load Parameters via API" and the `straightToPublishing` has to be either always active or shown to users to check.

OpenCast plugin configuration > Wokflow Parameters

# Usage
In upload form, under "Thumbnail" section, depending on the mode selection in the configuration, users will see the option to.

- Upload the thumbnail

![Screenshot 2024-07-12 at 14 17 28](https://github.com/user-attachments/assets/923df819-54c5-4f67-a122-a76dc690593c)


- Set Timepoint

![Screenshot 2024-07-12 at 14 17 03](https://github.com/user-attachments/assets/44d6efad-845b-4444-ae2b-3b7a45dab6ef)


- Select the mode

![Screenshot 2024-07-12 at 14 16 00](https://github.com/user-attachments/assets/9ad02fee-e33c-4b26-bceb-dc9c310c4fb8)




