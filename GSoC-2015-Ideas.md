## About NetworkX
Tell the students a bit about your organization. Here's some questions you might want to answer:

* What software are you creating?
* Why is it interesting?
* Who uses it?
* What languages is it written in?
* How is it going to change the world?

### Communicating with NetworkX
NetworkX’s development community is largely open and informal. Briefly introduce yourself in your first Issue or Pull Request if you prefer and dive in!

You are expected to use GitHub issues and pull requests for all code-related discussions so that not only your mentor but also other developers and users can get involved. For other issues such as mentor–student relationship, performance review, etc., where a necessary degree of privacy is expected, use emails.

While your mentor will try to respond to your messages as soon as possible, please understand that he/she may not be available every day.

### Writing your application
Links to advice about applications and the application template goes here.

## Getting started with NetworkX development
### Before you start
Before you start developing code for NetworkX, make sure that you are familiar with Git and GitHub. Consult the [*Pro Git*](http://git-scm.com/book/en/v2) book and [GitHub Help](https://help.github.com) for any needed information. You are expected to send in your code contributions as pull requests. Your mentor and other developers will review them, request changes and merge them into the main repository.

To develop code for NetworkX, you need both Python 2 and Python 3 as NetworkX aims to be compatible with all currently supported versions of Python. The mandatory dependencies are [nose](https://pypi.python.org/pypi/nose/1.3.4) and [decorator](https://pypi.python.org/pypi/decorator/3.4.0), although it is recommended that you also install [NumPy](http://www.numpy.org) and [SciPy](http://www.scipy.org) as a considerable portion of NetworkX's functionalities depends on them.

### Developing code
To start development, fork NetworkX on GitHub and clone your fork to your local machine using
```
git clone https://github.com/<your-github-id>/networkx.git
```
You can then proceed to create and commit your changes locally and push them to your fork.

You should write unit tests for any changes you make (consult existing tests and the [nose documentation](https://nose.readthedocs.org/en/latest/) for the how-to). In most cases, you can simply invoke `nosetests` from your working directory to run your tests without having to install your version of NetworkX.

Once you believe that your changes are ready, send a pull request to kick start the code review process.

## Project ideas
### Project name
* **Project description:** Make sure you have a high-level description that any student can understand, as well as deeper details
* **Related readings/links:** was there a mailing list discussion about this topic? standards you want the students to read first? bugs/feature requests?
* **Skills:** programming languages? specific domain knowledge?
* **Difficulty level:** Easy/Intermediate/Hard classification (students ask for this info frequently to help them narrow down their choices)

### Project name
* As above, etc.