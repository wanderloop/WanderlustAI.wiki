# Lets get started by setting up everything!

Let's get started by cloning the repository wherever you want. 

`git clone https://github.com/wanderloop/WanderlustAI.git `

Now u have downloaded all the necessary programs but before running any make sure you have read the readme file and make sure all the dependencies have been installed so that you don’t run into in any trouble while executing. 

Now open the folder WanderlustAI  

Clone darknet in this folder 

`git clone https://github.com/pjreddie/darknet`  

Switch into darknet folder from terminal

`cd darknet`

Download yolov3 weights here inside darknet 

`wget https://pjreddie.com/media/files/yolov3.weights `

Now from WanderlustAI folder(main) move the following programs into darknet folder 

**coo_extract** 

**coo_extractor**

**dataset** 

**dict.pickle**

**dict1.pickle**

Now in the darknet folder open **src** folder and search for **image.c** .Open it.  

Under the **draw_detections** function 

Below the `printf("%s: %.0f%%\n", names[j], dets[i].prob[j]*100);`

Add the following code 

`FILE *f = fopen("coo_extract", "a"); `

`fprintf(f,"%s: %.0f%%\n", names[j], dets[i].prob[j]*100); `

`fclose(f);` 

Now add the following code below this line `if(bot > im.h-1) bot = im.h-1;` 

`FILE *f = fopen("coo_extract", "a"); `

`fprintf(f,"Bounding Box: Left=%d, Top=%d, Right=%d, Bottom=%d\n", left, top, right,   bot); `

`fclose(f); `

`printf("Bounding Box: Left=%d, Top=%d, Right=%d, Bottom=%d\n", left, top, right,   bot); `


Save it ! Now from darknet run make from terminal

`make`

Now we are all set ! Now we can move to next section 

 

 
