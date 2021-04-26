Getting started with the source code requires a few steps.  First and foremost, you should become familiar with [DNN](http://dnnsoftware.com).

1. Fork the repository into your own GitHub repository.
2. Create a directory on your development computer where the project will live.  Ideally, the path should be something like `C:\Work\Hotcakes\`.
3. Create a `Website` folder in this new directory and install DNN Platform version `09.02.00` there.
4. Install the latest Hotcakes Commerce release into the website. This gets your database to where it needs to be.
5. Delete all of the files in the `Website` directory, including the `Website` folder.
6. Clone your repository into the empty `Hotcakes` folder.
7. Be sure to have this repository added as the `upstream` remote and your repository as the `origin` remote.
8. Update the `web.config` to reflect your database connection string.

You can now begin looking at the code and building it.