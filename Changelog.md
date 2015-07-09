# Changelog

Any new user-facing features will be listed here.

### 2.1 (WIP)
Please see [the blog post](http://dandirks.com/post/123329934131/the-next-version-of-straw-poll) for a more in-depth explanation of some of the new features.
* Added the ability to have user accounts. ([#16](https://github.com/strawpoll/strawpoll/issues/16))
* Added aliasing to polls URLs created while logged in as a user. ([#17](https://github.com/strawpoll/strawpoll/issues/17))
* Added the first implementation of a user profile. ([#18](https://github.com/strawpoll/strawpoll/issues/18))
* Added CAPTCHA setting to poll creation. This is optional, and choosing this option while creating a poll will require that all voters successfully pass a [CAPTCHA](https://en.wikipedia.org/wiki/CAPTCHA) challenge. ([#8](https://github.com/strawpoll/strawpoll/issues/8))
* Added ability to encode current poll options into URL, so that the poll can be revisited later. This could, for example, allow users to save a "canned poll" with title and options already set up for easy of creation of duplicate polls. ([#13](https://github.com/strawpoll/strawpoll/issues/13))
* Added link to report polls as breaking the ToS. ([#10](https://github.com/strawpoll/strawpoll/issues/10))
* Added error messages to poll creation rather than just having the "Create Poll" button do nothing. ([#3](https://github.com/strawpoll/strawpoll/issues/3))
* Removed chrome frame from warning message when users view Straw Poll with an out-of-date browser. ([#9](https://github.com/strawpoll/strawpoll/issues/9))
* Fixed an issue with huge influx of poll results causing the vote numbers to become out-of-sync. ([#15](https://github.com/strawpoll/strawpoll/issues/15))

### 2.0 
* 5/17/15: Added a new embed style `embed_chartonly`. This embed style will display only the chart of a given poll on a transparent background suitable for an overlay in broadcasting software. Example: `http://strawpoll.me/embed_chartonly/1/r`