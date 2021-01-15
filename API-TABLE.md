# API TABLE 

***
| URI  | HTTP Method | Request body | Response body | Description
|---|---|---|---| ---|
| /addUser | POST | {username: _, password: _} | {"message":"Success", "data":{"username":_,"registration_date":_}} | Adds user to the system if its is a new user|
| /loginUser | POST | {username: _, password: _} | {"message":"Success", "data":{"username":_,"registration_date":_}} | Verifies that the login credentials are correct. Logs in all login attempts and blocks if more than 3 wrong attempts in 30 mins | 
|/retrieveContacts| GET | {username:_} | {"message":"Success", "data":[{"contact":_, "sent":_},...], "comment": "Contacts have been found"} | Sends back an array of contact names and timesent in ascending order |
/profileDetails | GET | {username:_} | {"message":"Success", "data": {"user":_, "profilePicture":_, "registrationTime":_}} | Sends back the user's profile picture link and registration time | 
/changeProfilePic | POST |{username: _, profileLink: _} | {"message":"Success"} | Updates profile picture link | 
/checkConversationsTable | POST |{conversationId:_} | {"message":"Success"} | Checks if conversationId exists in Conversation table |
/addToConversationsTable | POST |{conversationId:_} | {"message":"Success"} | Adds conversationId to Conversation table|
/createConversationTable | POST |{conversationId:_} | {"message":"Success"} | Creates a new table with name conversationId |
/addMessage              | POST |{sender:_, receiver:_, message:_} | {"message":"Success"} | Adds message between sender and receiver to table |
/saveImage | POST | {file:_} | {"message":"Success", data: {location:_, size:_}} | Saves image of the appropriate size and format to S3 | 
/saveAudio | POST | {file:_} | {"message":"Success", data: {location:_, size:_}} | Saves audio of the appropriate size and format to S3 | 
/saveVideo | POST | {file:_} | {"message":"Success", data: {location:_, size:_}} | Saves video of the appropriate size and format to S3 | 
/updatePassword | POST | {username:_,originalPassword:_, newPassword:_} | {"message":"Success", data} | Updates user's password given that the original password is correct | 
/postStatus | POST | {status:_,username:_} | {"message":"Success"} | Create a new status for the given user | 
/changeAccountStatus| POST | {username:_}  | {"message":"Success"} | Toggle the user Account Status between Active and Inactive| 
/FetchUserContacts | POST | {username:_}   | {"message":"Success", data:{cID}| Fetch all of the user's contacts (who are not removed) |
/FetchUserRemovedContacts | POST | {username:_}   | {"message":"Success", data:{username}| Fetch all of the user's removed contacts|
/changeUserContactRemoveStatus| POST | {tablename:_}  | {"message":"Success"} | Remove/Re-Add Contact|
/FetchAllOtherContacts | POST | {contacts:_} | {"message":"Success", data:{username} | Fetches all other contacts (Not user's friends)|
/addMessage | POST | {sender:_, receiver:_,message:_,tablename:_} | {"message":"Success", data:{sender:_, receiver:_,message:_}} | adds Chat Message |
/getChatMessages | GET | {chatroomName:_} | {"message":"Success",data:Array of Chat Messages} | Retrieves past chat messages to display |
/validateSecurityQuestion | POST | {username:_, SecurityQuestion:_} | {"message":"Success"} | Checks whether user has entered their correct SecurityQuestion |
/deleteMessage | POST | {tablename:_, MessageId:_} |{"message":"Success"} | Deletes a particular message |
/deleteMessage | POST | {tablename:_} |{"message":"Success"} | Deletes entire conversation table |
/getAccountStatus | POST | {username:_} |{"message":"Success", data: Account Status} | Fetches user's account status |