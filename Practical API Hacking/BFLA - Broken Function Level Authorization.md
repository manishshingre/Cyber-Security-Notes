Done on vAPI: git clone [https://github.com/roottusk/vapi](https://github.com/roottusk/vapi)  see postman collection

In the get user api you can see the userid 
on changing that we get invalid autharization which is good but on changing endpoint to /users without userid we get to list all the users present which should not have been the case
This is bfla


**Cleaning up your old containers**

#!/bin/bash
sudo docker stop $(sudo docker ps -aq)
sudo docker rm $(sudo docker ps -aq)
sudo docker rmi $(sudo docker images -q)
sudo docker volume rm $(sudo docker volume ls -q)
sudo docker network rm $(sudo docker network ls -q)

Challenge:
Done on crapi
Try the upload video functionality to exploit and delete anyone's video

To do setup:
- upload the 2 files environment and postman collection of crapi into postman
- hit signup api first
- then login 
- see dashboard to verify, you can also use verify jwt token api to test the login successful
- go to add video
- change requestbody to form and key is file upload file and hit api the video should upload
- 


Answer:
- Explore the profile section and upload video functionality
- see the delete video api
- it says see admin api
- hit admin delete video api it is not authorise
- analyse endpoint of both apis
- change delete video "user" to "admin" and hit
- it gets deleted successfully
- hit get video it should get video not found
- you can also change the delete video id to change other person's video
- this is bfla