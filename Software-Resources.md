# General tips
* Run your code from start to finish in one go before pushing it to students. This ensures that it runs in a timely fashion, and that you aren't baking memory issues into the code itself.
* Always run the code on the cluster before distributing it, just in case you haven't accounted for some hardware or library restriction on the cluster.

# Libraries and packages
To install a new package that all students will have access to, create a new issue in the `connector-instructors` repo and flag the jupyterhub administrator (currently Ryan Lovett). Attach (or point to) a small notebook that uses this package. We'll try to integrate any additional libraries that your notebook specifies. The more lead time we have the better.

Alternatively, it is possible to install packages directly to the data8 cluster. The only trick is that it must be done to your *user* directory, which is generally not the default when using something like `pip`. If you get permissions errors when using `pip`, it's usually because you're trying to write to the base cluster directory, not your user directory.

> When we do update the single user server with new software, it requires that students stop and start their server.

# Interactive notebooks
If you're interested in running the tutorials or examples for the `connectortools` module, click the image below to enter an interactive browsing session.

[![Binder](http://mybinder.org/badge.svg)](http://mybinder.org:/repo/data-8/connector-instructors)

# Setting up a course
If you run into issues or questions with any of these steps, contact Sam or
Chris with your issue(s). It's our responsibility to make sure you have access
to the needed websites.

You'll need an account on https://data8.berkeley.edu/ . You should be able to
log in to that site with your @berkeley.edu email address. If you run into a:

![screenshot 2016-01-17 10 41 37](https://cloud.githubusercontent.com/assets/2468904/12379069/6dd0cf96-bd07-11e5-9261-18f99528f050.png)

This means that you don't have access yet. Ping either Sam or Chris.

You'll also need an account on [Github][github] and the ability to push to the
Github repo associated with your connector course.

[Github][github] is a website that hosts code and files. A repository on Github
holds the files for a specific project. Each connector class has a repository.
If you don't know what your repository is, contact Sam.

[github]: https://github.com/