# GithubTest
How to make a pull request to your local computer:
1. Install gitbash
2. Go to directory where you want local clone to be made and open git bash here
3. git init # this will create a local repository in the selected directory
4. git branch -m main # this will ensure you're on the main branch. sometimes it defaults to master
5. git remote add origin [link from github]
6. git pull origin [name of branch]

How to push changes onto a branch:
1. git add .
2. git commit -m "comment"
3. git remote -v #this will list all the available remotes
4. git push -u origin [name of branch] 

To check status type "git status"

to write messages in gitbash:
1. press i (i for insert)
2. write your merge message
3. press esc (escape)
4. write :wq (write & quit)
5. then press enter

If further guidence on pulling files from git and pushing changes is needed here is a video tutorial:
https://www.youtube.com/watch?v=z8CYDyFqzp0
