In this page, I'm going to discuss how to make a simple .htaacces


* Launch the ChronomeHyperAccess Executeable and you are going to see this UI layout
![p1](https://scontent.fcgk18-1.fna.fbcdn.net/v/t1.0-9/85225898_10213425839560280_7185419714284224512_n.jpg?_nc_cat=109&_nc_oc=AQnpwITqgGg8mktCr2vcONUUpDsztF9COW5b-IIJW8m8meYEy5woXmQDlNEUlY_urAQ&_nc_ht=scontent.fcgk18-1.fna&oh=e5443e57dffe17d34f61cb8876f3cf1b&oe=5ED8A215)


* First thing to do is determining your webserver directory that's you want to route the files or directories. Click browse button in the right of path Text Box

![p2](https://scontent.fcgk18-2.fna.fbcdn.net/v/t1.0-9/86187892_10213425839600281_8039887497724952576_n.jpg?_nc_cat=107&_nc_oc=AQm22J7dfutqAiqNzD7X3Zm8fjvNrq4CcyqA7ZEY8BFvgDIiSC9qP2rGQZ-9Eb9rLg8&_nc_ht=scontent.fcgk18-2.fna&oh=efc3afe2d29e01195b49c0b5e9f5c077&oe=5ED332D8)


* Wait for the program loads the directories and files based on selected path (a loading box will appear if the selected webserver directory is big)

![p3](https://scontent.fcgk18-1.fna.fbcdn.net/v/t1.0-9/84854179_10213425839760285_3685356727680630784_n.jpg?_nc_cat=108&_nc_oc=AQkzYowFPdl3Wmkc1pIiGN8KsFEpT2ELhocRDPTZ97W8ko8X8KfmR_xjtRIKMkEf2xc&_nc_ht=scontent.fcgk18-1.fna&oh=85928f5ebb0a5f0726c660404cdb4445&oe=5EB9103D)

* Select a directory or file that you want to make route in the left column of panel and, check the "Make Routing" option checkbox. It's optional if you want to route the directory or file that using parameter, but if you want to use that, check the "Is Parameterized" option checkbox. 

![p4](https://scontent.fcgk18-2.fna.fbcdn.net/v/t1.0-9/84713427_10213425840240297_4155803560971337728_n.jpg?_nc_cat=102&_nc_oc=AQm-iooFnYAQF4tglRKB2xKPJKxgnAc7EHAI69yTzLPAh8FK9dFkYNnD_c9DujgYn4g&_nc_ht=scontent.fcgk18-2.fna&oh=53155091f944d8794b9a8547e41dd579&oe=5EB949C7)


* If you want to route a directory or a file using Is Parameterized option, you have to use ampersand "&", because the program need this character to seperate your parameters for generating .htaccess script

![p5](https://scontent.fcgk18-1.fna.fbcdn.net/v/t1.0-9/86185176_10213425840200296_6497125177598410752_n.jpg?_nc_cat=111&_nc_oc=AQksbi8-Whj8fCgJOeFfD-EE21YNeptOPThgtXaO9Vix7iU5GxOuDD5H-onZ7f07A4U&_nc_ht=scontent.fcgk18-1.fna&oh=64914ddf06ae63f699ca06db4d00733b&oe=5EC4B61D)


* After selecting all the entities that you want to make route, just click the "Create .htaccess" button in the right upper the panels below, and will appear the message box notification if the .htaccess has been created

![p6](https://scontent.fcgk18-2.fna.fbcdn.net/v/t1.0-9/84667721_10213425975963690_4342958470291521536_n.jpg?_nc_cat=110&_nc_oc=AQkc9UKb7tmJCitiaoTSb_6lSyjjPBhqUdU61WF3rJJtvecJnrJF4gMT4W2HKKGWt_s&_nc_ht=scontent.fcgk18-2.fna&oh=430d7a23b03dd162790b9ae8e3e587e7&oe=5EC3645B)

* Now, you can check a .htaccess file has been created inside the selected webserver directory, and open it by your favorite text editor

![p7](https://scontent.fcgk18-1.fna.fbcdn.net/v/t1.0-9/84694117_10213425975883688_5410809368687935488_n.jpg?_nc_cat=101&_nc_oc=AQntMKK86ITuhuG67V8yF0uQOTJ8nqyLMyy_LYeMb8Dh7WoU3xYk0Q8X2q8tKCY83I8&_nc_ht=scontent.fcgk18-1.fna&oh=9f8633e26b9047a4e87c1d4c4dc8c2ab&oe=5ECC20BD)


NOTE:
1. The program will overwrite current or existing .htaccess in the selected server directory without prior notice. So be caution and do backup of existing .htaccess if you want to replace with the automated one
2. If there is some defects founded, just contact ChronomeDev to make a fix in the next release


Regards - ChronomeDev
2020