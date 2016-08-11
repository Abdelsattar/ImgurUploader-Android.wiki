Welcome to the ImgurUploader-Android wiki!

this is fully based on Imgur API Version 3 
you can see it from here [https://api.imgur.com/](Imgur) 

this lib will make you use this api in no time and get your hand off getting on the api 
and start from begin to know how it works and save you time 

when you start with this lib you need only 2 thing  Client_id and secret_id and you will get them once you 

[https://api.imgur.com/oauth2/addclient](register your app here )

now the lib can be used with only these three lines 

`
    
        ImgurAPI imgurAPI = new ImgurAPI(this);

        imgurAPI.init("your IMGR_CLIENT_ID"," your IMGR_CLIENT_SECRT");
        // get your image as byteArray

        imgurAPI.uploadImage(byteArray);`

just you will do that and implement our listener  `UploadImageListener`
this will make you override 

`  @Override`
    `public void ImgurResponse(boolean status, Image result) {`

        `if (status) {`

          `// success do what you want`

        `} else {`

          `// failure you can't do anyything :\`
 
        `}`
    `}`


that is it in really simple way to be done only in less than 3 min and 14 sec
hope you enjoy coding as am i =D =D 

mAbdelsattar