To copy from a Github Repository use
* git clone git@github.com:USERNAME/REPOTOBECLONED.git 
* git clone git@github.com:USERNAME/REPOTOBECLONED.git NAMEYOUWANTTOGİVE

at the end of git clone command, if you don't specify any name it will clone the repo in its original name. If you would like to change it, then you should specify the name at the end of the command as shown in the second line above.

To check the status, whether there are changes or not, and to see which files are changed
* git status

To understand what was changed in a modified file
* git diff NAMEOFFILE_WithPATHifneeded

To list all versions and updates 
* git log

To delete any folder or file in repo
* git rm -r FOLDERNAME
* git rm FİLENAME

To undo all changes 
* git checkout -- FOLDERNAME  
* git reset HEAD FOLDERNAME -----> To retrieve any deleted file or folder from staged area

To change version
*git checkout COMMİTCODE -- .

if you want to change your version, you need to choose version from git log and copy commit code that is orange. You can see an example about orange commit code from image.

 ![image](https://static.javatpoint.com/tutorial/git/images/git-head-output4.png)

Useful Links:
* [how-to-undo-almost-anything-with-git](https://github.blog/2015-06-08-how-to-undo-almost-anything-with-git/)
