# Description
With this feature, users are able to either upload thumbnail or to set a timepoint of the uploaded video to extract the thumbnail from during the video upload.

# Requirements
- Opencast 15 or higher
- Opencast **ingest** service
- Opencast Workflows with thumbnail support [important info](https://github.com/user-attachments/files/15915449/Documentation_.Upload.of.thumbnail.pdf)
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

[IMAGE]

## Extra Configuration Change:
After installing the new workflows to support the thumbnail upload, admins must change the "Processing Workflow ID" config setting to reflect the new workflow id under:

OpenCast plugin configuration > Settings > Events

After that the Wokflow Parameters must be freshly loaded from the API using "Load Parameters via API" and the `straightToPublishing` has to be either always active or shown to users to check.

OpenCast plugin configuration > Wokflow Parameters

# Usage
In upload form, under "Thumbnail" section, depending on the mode selection in the configuration, users will see the option to.

- Upload the thumbnail

[IMAGE]

- Set Timepoint

[IMAGE]

- Select the mode

[IMAGE]



