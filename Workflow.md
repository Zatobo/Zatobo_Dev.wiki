Since this is a "Codeless" version of Zatobo it will essentially be a how-to book for using github to collaborate on .epub3 files.  The first project to actually use Ver. 0.0.1 will be to make an .epub version of itself because dogfooding is life.

The current workflow is pretty basic.  Anyone can create a user story as an issue for this repo.  The issue will then be edited to add a work list if it doesn't already have one breaking down the story into discrete steps.

A developer assigns themselves to the issue and begins a new .md file in [/Zatobo/Zatobo_Dev/0.0.1/user_stories/](http://github.com/Zatobo/Zatobo_Dev/0.0.1/user_stories/) folder.  The .md file should be formatted similar to a book chapter with a description of the user story in plain english as the first paragraph, followed by detailed instructions for completing the user story.

Just check out a couple of already built files to get the idea.

If you have created the file you can commit it directly to master with no need for a pull request.  [Mention the issue](https://github.com/blog/957-introducing-issue-mentions) in your commit comment so that anyone associated with the issue is notified.  Be careful of accidentally [closing](https://help.github.com/articles/closing-issues-via-commit-messages/) the issue from the commit message.

If you want to add to an in-progress user story you can either commit directly and again mention the open issue associated or use a pull request mentioning the issue.

For wiki and other non-user story content the system is basically the same just, ya know, different.

Document! 