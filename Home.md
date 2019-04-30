Welcome to the meals wiki!

Command Line Tools

rm -r "FolderName" (removes everything in the folder)
rm -i "FolderName" (interactively y/n removes individual files from folder)
rm -f "FolderName" (forcible removes everything in the folder)

Copying directories is quite straight-forward. Let's create a new directory, change into it and create an empty file:

mkdir SomeDir cd SomeDir touch someFile

Now, if we wanted to create an exact copy of "someFile" we'd use this command:

cp someFile newFile