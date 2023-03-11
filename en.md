GitHub Pages URL Shortener
This is a minimal URL shortener that can be entirely hosted on GitHub pages. It does not need the maintenance of any servers or databases and can be hosted entirely on GitHub for free!


To add a new short link, add an issue with the title being the link you want to shorten (including the http(s)://) to https://github.com/nelsontky/gh-pages-url-shortener-db/issues.

The newly created short url can be accessed via nlsn.cf/{issue_number}

coffee Features
Unlike many URL shorteners, this one does not need a database uses a "database" in the form of GitHub issues and can be entirely hosted on GitHub pages.

There is no need for the pound symbol - short URLs look clean like this: nlsn.cf/1 instead of looking like this: nlsn.cf/#1.

bulb How does this work?
Thanks to @kidGodzilla for the pretty neat explanation https://github.com/nelsontky/gh-pages-url-shortener/issues/5#issuecomment-728040879.

404.html handles all requests
Small javascript snippet fetches a JSON representation of the GitHub issue via the JSON API, and redirects to the issue title, as a URL.
Profit?
sunglasses This is so cool! How can I use this with my own domain?!
Disclaimer: This method of creating a URL shortener is hacky and not meant to be reliable. Do proceed at your own risk!

Fork the repo before cloning your fork.
Set up GitHub pages for your forked repo.
In your forked repo, click the Settings tab and scroll down to the GitHub Pages section.
Then select the main branch source and click on the Save button.
How to create GitHub page
If you are using your own domain:
[Set your domain up for GitHub pages.](https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain)
Change the URL in CNAME file to your domain.
If you are using GitHub page's default domain i.e. Something like https://<username>.github.io/<repo-name>/
Delete the CNAME file.
Change var PATH_SEGMENTS_TO_SKIP = 0; at the top of 404.html to var PATH_SEGMENTS_TO_SKIP = 1;.
This is as GitHub domains have an additional path segment (the repo name) after the host name.
Create a new repo as a database. (Or you could use your forked repo)
Update var GITHUB_ISSUES_LINK = "<your-github-issues-link>"; at the top of 404.html accordingly afterwards.
Format for GITHUB_ISSUES_LINK: https://api.github.com/repos/{owner}/{repo}/issues/
Remember the trailing /!
Push your changes to your forked repo, and your low cost and cool as heck URL shortener will be ready for use!
fork_and_knife Featured forks
To feature your fork here, edit this section and open a PR!

[eexit.github.io/s](https://github.com/eexit/s) - Created a bash script that allows for shortening of URLs straight on the command line! Check out his script https://github.com/nelsontky/gh-pages-url-shortener/issues/49#issue-745134937.
[gh-short-url](https://github.com/mayandev/gh-short-url) - A npm command line tool that uses GitHub pages to convert short URLs.