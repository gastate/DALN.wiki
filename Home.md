### The DALN and Application Introduction

The [DALN](http://daln.osu.edu/), a joint project with The Ohio State University and Georgia State University, is a public archive of literary narratives. It invites people of all kinds to submit a narrative about their personal experiences about learning how to read, write, or teach. Users are able submit their narratives in many different formats, such as videos, audio recordings, images, text files, and more. 

Currently, the website hosts all of these narratives. Each narrative, along with the file or files that each narrative contains, is considered a single post with a unique identifier. This application downloads a post to your local computer and examines the files contained within the post. It will then upload the files located on your computer and store the information in a database.

### Resources Utilized

This application utilizes three services to handle the different types of files. SproutVideo is used to upload video files, SoundCloud is used to upload audio files, and Amazon S3 is used to store all other files as well as metadata about the post. The application stores the information in Amazon DynamoDB, a NoSQL database. API keys must be provided in a config.properties file (template included in the program) for access to SproutVideo and SoundCloud. Access keys to S3 and DynamoDB must be defined in a credentials file located in a ".aws" folder; more information can be found [here](https://blogs.aws.amazon.com/security/post/Tx3D6U6WSFGOK2H/A-New-and-Standardized-Way-to-Manage-Credentials-in-the-AWS-SDKs).

### How the Program Runs
When the program is started, it first asks for a post ID as input. Afterwards, it presents three options. First, you can choose to only download the post and its contents to your computer. Second, you can choose to only upload a post (which should be downloaded to your computer already). Last, you can choose to download the post specified and upload its contents immediately after. Once the option is chosen, nothing else needs to be done (assuming all service credentials are provided) and you are updated with its progress or any errors.

### Program Maintenance
Maintenance for this program will mainly include the services that are used. The downloaded locations of the files (URLs) are inserted into the database for every file. However, a service may change the way a file (that they host) is pointed to. The file locations already listed in the database must then be changed, and the method for storing new file locations must be updated. Also, there is a possibility that space limitations may be met for the different services used, although unlikely. If this problem occurs, then that specific service plan must be upgraded or an alternative solution must be found.
