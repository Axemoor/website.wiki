This page contains detailed instructions for Axemoor Members who wish to modify Axemoor.net.

You're a member of Axemoor, and you want to contribute to Axemoor.net. Here's what you do:

1. You must have a Github account. If you don't have one yet, go create one, then return to this page.

2. From [https://github.com/Cordelya/axemoor](https://github.com/Cordelya/axemoor), in the upper right corner, click the button labeled "Fork". This will create an exact copy of everything in your own account. Any changes you make here will not affect the original until they are submitted via a "Pull Request" and a contributor accepts the changes. You are free to play around with the copy in your account. If you make a mistake, you can easily discard what you did and get a fresh copy. 

3. It is recommended that you have the following tools on your local computer: a webserver (WAMP or LAMP are common), a code editor (There are many out there. @cordelya favors Atom), git or the [GitHub Desktop](https://desktop.github.com/) application. If you are new to git, GitHub Desktop may be easier to learn than git. If you are not new to git, you know what to do. Instructions on how to use GitHub with git are available on the GitHub site.

4. Please do not use WYSIWYG webpage editors such as FrontPage or DreamWeaver. They tend to bloat pages with all sorts of unnecessary code - mostly non-dynamic styling that tends to only work in one browser, and break in others. Pull requests which contain these sorts of insertions will be refused. Using a word processor to create HTML pages is also not acceptable.

5. To create new pages, you can reuse any other page as a template, or use one of the two empty templates included in the site package. You may also obtain Bootstrap-friendly templates from other sources, but please ensure that they are licensed for non-commercial reuse and modification at minimum (don't steal). Each page must include ../templates/header.php at the top and ../templates/footer.php at the bottom. Check existing pages for examples of where to place the code that includes those templates. 

6. [w3schools.com](https://www.w3schools.com/) is an excellent resource for those new to HTML, CSS, and PHP. [Codecademy ](https://www.codecademy.com) has interactive tutorials to teach you the basics of [HTML & CSS](https://www.codecademy.com/learn/web) and [PHP](https://www.codecademy.com/learn/php).

7. Test any changes you make using your local webserver. Include comments so that others may understand what you are doing (and that includes your future self). Commit your changes frequently and write useful commit messages. 

8. Once you are happy with your changes, are satisfied with how everything works, and your changes have been pushed (synchronized) with your fork on GitHub, submit a pull request back to [https://github.com/Cordelya/axemoor](https://github.com/Cordelya/axemoor). 

9. A contributor will review the changes (and read the commit messages), and if they are acceptable, the contributor will accept the changes and merge them into the Axemoor repository. The contributor will upload the changed files, verify that everything still works as expected (sometimes development servers do not work exactly the same way as the production web server. Figuring out what is broken is the webminister's job), and will let you know that your work is live. If it is a change that the populace will be interested in, a post will be made in the discussion group(s). 