# Deploy to GitHub Pages

https://ablog.readthedocs.io/en/stable/manual/deploy-to-github-pages.html

If you are looking for a place to publish your blog, [GitHub Pages](https://pages.github.com/) might be the place for you.

Assuming that you have a GitHub account, here are what you need to do to get published:

1. Head over to [GitHub](https://github.com/sunpy/ablog) and create a new repository named ``username.github.io``, where username is your username (or organization name) on GitHub.
2. (optional) If you followed the link, you might as well give a star to ABlog ;)
3. Set [github_pages](https://ablog.readthedocs.io/en/stable/manual/ablog-configuration-options.html#confval-github_pages) configuration variable in ``conf.py`` file.
4. Run ``ablog build`` in your project folder.
5. Run ``ablog deploy``. This command will
    
    1. clone your GitHub pages repository to project folder,
    2. copy all files from build folder (``_website``) to ``username.github.io``,
    3. add and commit copied files,
    4. add [.nojekyll](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#troubleshooting-publishing-from-a-branch) file, since this ain’t no [Jekyll](https://jekyllrb.com/)
    5. and finally push the changes to publish.