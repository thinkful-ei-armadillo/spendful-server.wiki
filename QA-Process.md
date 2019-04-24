This is still being developed but here's what we have so far.

1. The master branch is protected. Pull requests made to the master branch have 
   to be reviewed and approved by 3 team members in order to be applied.

2. In the future I will also set up a CI service that will run our tests every 
   time we make a pull request. Once setup it will be required that all tests 
   pass before a pull request to master will be accepted.

3. The general workflow I have been using (and it seems to work well)
   
   1. Create a local feature branch for your current task
      ```
      git checkout -b add-a-cool-feature
      ```
   
   2. Implement and commit your work (to your feature branch)
      ```
      git add .
      git commit -m "finished cool-feature, issue #42"
      ```
   
   3. Push your feature branch to github
      ```
      git push origin add-a-cool-feature
      ```
   
   4. Go to github and make a pull request from your feature branch to the 
      development branch

   5. If the CI tests are not passing please don't merge the pull request. Go 
      back to your local feature branch, make the appropriate fixes and push 
      them. Now on github the pull request you made should automagically update 
      and now hopefully the CI tests pass. Now it is okay to merge the pull 
      request.

      Note: There's nothing stopping you from merging a pull request with broken 
      tests into the development branch, but you better have a good reason.

      Note: There's also nothing stopping you from pushing directly to the 
      development branch, but again you should have a good reason. 
