# Code walkthrough

**index.html(This has a form and takes an image as input)**

Use form tag to take input from the user. Specify which method to call on submitting this form using action attribute. pre tag is used to populate the labels and score associated with each label after getting results from vision API.
<img width="1900" height="964" alt="image" src="https://github.com/user-attachments/assets/3c2399ca-9848-4eb6-9f6e-15e8df3490f0" />

Added an event listener to the form on submit that calls /upload in nodeJS's server.js file and prevent the form from sending request to vision API if an invalid file type like .pdf, .doc is provided. Then use a map function to print the results in pre tag.
<img width="1919" height="1002" alt="image" src="https://github.com/user-attachments/assets/e147e789-94e2-4c64-a667-afd42371ef70" />
<img width="1919" height="1007" alt="image" src="https://github.com/user-attachments/assets/69cbab03-cebb-4571-8f2e-2bcaacf98bdf" />

**server.js**

Install the dependencies: express (for handling APIs), multer (for file uploads) and @google-cloud/vision (to make vision API call for label detection)
Here multer is configured such that when an image is uploaded we'll store in RAM and send this file data to vision API.
<img width="1919" height="1009" alt="image" src="https://github.com/user-attachments/assets/59fe35de-c1fe-4490-a4e9-18eab49ff50e" />

Create a handler for /upload that calls vision API's labelDetection(image) for detecting labels in given image. For each label detected send the description and score as a list to UI to display. catch block is invoked in case of exception.
<img width="1919" height="1006" alt="image" src="https://github.com/user-attachments/assets/7de3a2fe-bfd0-4e69-a2db-7d4fe8fd5361" />

**keys/vision-runner.json**
This informs which service account and cloud project to use to call vision API. Set this as mentioned below when launching application locally.

<img width="975" height="504" alt="image" src="https://github.com/user-attachments/assets/1cc47424-8fba-437f-9c90-d0fb0261316e" />

When deploying the application on cloud, it uses Application Default Credentials (from project in which you are deploying the application).

**app.yaml (configuration file used when deploying the app to GAE)**

<img width="1919" height="1009" alt="image" src="https://github.com/user-attachments/assets/d2808e25-33ac-4b1c-8d41-3f02a27a5fb1" />

# Deploy the code to GAE

Check if App Engine is initialized for this project.

<img width="975" height="484" alt="image" src="https://github.com/user-attachments/assets/160f56ac-82fd-4b8c-b7f3-2d29a4f4ee0a" />

Login to your Google Cloud Account

<img width="975" height="513" alt="image" src="https://github.com/user-attachments/assets/1cd4ed34-48fa-4fea-8340-db4f77f5859f" />
<img width="975" height="511" alt="image" src="https://github.com/user-attachments/assets/c3c41290-6143-4112-81cc-484b8efe8744" />

Set the project

<img width="975" height="511" alt="image" src="https://github.com/user-attachments/assets/448759c4-97f6-4738-b95d-72ddc034e5b2" />

Below indicates that App Engine is not initialized for this project:

<img width="975" height="512" alt="image" src="https://github.com/user-attachments/assets/516e76cb-572a-4e2c-a948-cc938e87c13c" />

Create App Engine:

<img width="975" height="510" alt="image" src="https://github.com/user-attachments/assets/085c5029-f281-4606-9593-6957ed79888c" />

Select region:

<img width="975" height="512" alt="image" src="https://github.com/user-attachments/assets/07e1904e-bf3a-4430-8097-ca6e983c8ed4" />

Deploy the application:

<img width="975" height="510" alt="image" src="https://github.com/user-attachments/assets/a59120ba-1cbe-43b7-8420-0a5512ebafee" />
<img width="975" height="511" alt="image" src="https://github.com/user-attachments/assets/9f5835d3-f7c0-44cf-accb-541cace9f438" />

# App Engine Screenshots

version page:

<img width="975" height="484" alt="image" src="https://github.com/user-attachments/assets/89bbb8d6-34bd-46d5-9b83-acaaee3587ee" />

services page:

<img width="975" height="479" alt="image" src="https://github.com/user-attachments/assets/4ba5cca0-6787-4153-8030-2d1f2dd1db8f" />

dashboard:

<img width="975" height="481" alt="image" src="https://github.com/user-attachments/assets/2f0cbf96-ec8e-451a-9a2e-02e81b8752e8" />









