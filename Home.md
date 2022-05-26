# Graduation Project - Smart Mirror for Virtual Fitting
> Clothing Recommendation Service using application and smart mirror  
> Video link: [youtube](https://youtu.be/X3jv4JsfjlM)  

## Description
Unlike the existing clothes recommendation service app, it is implemented as a smart mirror to provide a virtual fitting function. You can check the outfit without trying it on, so you can spend less time thinking about what to wear or thinking about and buying online shopping mall products. We compensated for the shortcomings of online shopping malls that you cannot see and wear products with your own eyes.  
We provides virtual fitting for Musinsa store styling and user's clothes styling. You can get recommendations for 384 clothes images collected from Musinsa store.

## Smart Mirror
The smart mirror is made of an acrylic plate with a 43-inch display and half-mirror film attached. We set it up as a cradle and fixed the webcam to the top to make a smart mirror.  
Front view of smart mirror | Side view of smart mirror 
---- | ---- 
![그림1](https://user-images.githubusercontent.com/74609302/146036619-2461f085-829c-411a-9b67-2301b63b3e12.jpg) | ![그림2](https://user-images.githubusercontent.com/74609302/146036180-075c7735-7bb2-4b11-94f4-e8d114f2cebe.jpg) 
  
## Demo Screenshot for Virtual Fitting
![시연영상](https://user-images.githubusercontent.com/74609302/146038531-a1be1eb1-d8e8-45f5-b53b-a1bb93d5c2a5.PNG) | ![시연영상2](https://user-images.githubusercontent.com/74609302/146038514-30a68e64-f896-440c-8176-a02ef77c67b5.PNG)
---- | ---- 
## API Documentation
virtualfitting.py

fitting(link)
- Parameter : link of cloth virtual fitting 
- Return : X

upload_s3.py

classify_color(image_path)
- Parameter : path of image to upload
- Return : color value

upload_user_image(file_name,category,ID)
- Parameter : name of image file to upload, category of image, ID of image
- Return : X

camera.py

capture(upload)
- Parameter : after taking a picture, to upload or not. If upload is True, then upload.
- Return : User`s coordinate of upper body and lower body

***

build_CNN_model.py

loadData(trainData_directory,classes)
- Parameter : write the directory of training data and the number of classes
- Return : X

cnnModel(imgSize,classes)
- Parameter : input the size of images and the number of classes
- Return : X

buildCompileModel(checkPoint_directory,imgSize)
- Parameter : write the directory that you want to save check points and the size of images
- Return : X