## Description

NeoMutt's uses Doxygen to generate documentation for its code.
Specially-formatted comment blocks are turns into HTML and linked together.

- https://neomutt.org/code/pages.html

Currently, updating the docs is done by hand, but all the steps could easily be automated and given to Travis.

### Part 1: Clone necessary repos

There are three repos:

- https://github.com/neomutt/neomutt
  Source code.  Check out branch 'doxygen'

- https://github.com/neomutt/neomutt.github.io
  Website.  The  code  dir is a git submodule

- https://github.com/neomutt/doxygen
  HTML docs.

### Part 2: Generate the docs

There are a few steps to generate the HTML docs (see  .travis.yml )
Scripts can be saved in the  .travis  directory.

### Part 3: Update the repos

- Delete all the files in the doxygen repo.
- Copy the docs from the neomutt repo's  html  directory to the doxygen directory.
- Commit those changes
- Commit the submodule change to the website repo

### Part 4: Push the results

To allow automatic pushing to GitHub, it's necessary to create an SSH key and give it permissions.
This is documented, here:

- https://neomutt.org/dev/deploy

- Push the doxygen changes
- Push the website changes
- Wait patiently
- Check the results on the website

### Part 5: Test on Travis

Once everything's working, change  .travis.yml  to run the script and push everything to GitHub.

- https://travis-ci.org/neomutt/neomutt

