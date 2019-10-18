Welcome to the github-slideshow wiki!
Creating the link
1.
git add
2.
git commit –m <keyword> <wi number> Commit saves the local changes, for every commit we give a commit message. Once we are done with commits, we can push our changes globally to “remote” (i.e. GitHub). We can do numerous commits before we push. For integration purposes, this also identifies the RTC WI that this commit should link to.
·
The -m flag simply indicates that the following text should be read as a message.
·
The supported keywords for RTC-GitHub integration are listed above.
·
The <keyword> value itself is not validated. You can use any one of them to indicate that the following <wi number> is an RTC WI (generically) and the commit should be associated/linked to it.
·
You can add any text you like before the <keyword> and/or after the <wi number>
3.
git push Where the GitHub to/from Rational Team Concert link is created.