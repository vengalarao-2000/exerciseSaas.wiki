Application is working fine for all image inputs. When user uploads an image and click on submit button, the submit event handler is invoked for the form and send the form information to /upload endpoint. Here multer is used to process the image input from the user and send to vision API for label detection. Once after obtaining the vision results we'll attach the labels list to response JSON objects and send it to UI, with DOM rendering pre tag is filled with vision labels.

When user uploads invalid input types like .pdf, .doc the JavaScript validation in frontend prevents the form sending request to /upload and if we receive any status other than 200 from /upload, we'll display error received or default error like "Upload failed. Only images are accepted."
<img width="1919" height="949" alt="image" src="https://github.com/user-attachments/assets/45775d5c-a4ec-45bb-af32-a5460a44e1cb" />

When user tries to submit a request without uploading any file:
<img width="1912" height="947" alt="image" src="https://github.com/user-attachments/assets/4d8c40e3-d781-42a8-919b-c9faf2c215a3" />
