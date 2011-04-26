The ThinkUp community's main goal is to grow ThinkUp from beta to a Version 1.0 release in the coming weeks. This roadmap outlines what our "run to one" looks like.

As of writing, ThinkUp has about 30 open issues associated with its [[1.0 Release Candidate | https://github.com/ginatrapani/ThinkUp/issues?milestone=2]]. [[Browse the list| https://github.com/ginatrapani/ThinkUp/issues?milestone=2]].

## From April 25 Onward, Only Pull Requests for 1.0 Issues Will Be Accepted

Developers: All pull requests that come in from April 25th forward will only get reviewed/considered if they are related to 1.0 issues. 

All other new code will be put off until after our 1.0 release.

## What Makes Version 1.0?

We define Version 1.0 as software which is:

* **Feature complete.** All major, initial features of the software are built.
* **Documentation-complete.** All major user and developer documentation is written and published.
* **Reasonably bug-free.** All major known bugs are fixed. 
* **Security-hardened.** The software implements best practices around security and privacy. All major, known security and privacy bugs are fixed, and best practices for software administrators are well-documented.

## What's Left TODO for Version 1.0?

The best place to see exactly what needs to be done for our 1.0RC is in the issue tracker. But, here's a readable overview.

### New Features to Build

* User invitation system
* New version alert notifications
* Contextual help framework
* Twitter Realtime/Streaming support
* Facebook plugin parity with Twitter
* Extensible data structure for new plugins

### Documentation to Write

* Complete all current TODO's in [[ThinkUp's application docs|http://thinkupapp.com/docs/]]
* Port docs from wiki to reStructuredText
* Further define any missing documentation

### Major Known Bugs to Fix

* Timezone bug
* SlickGrid bugs
* Embed Thread fixes

### Security Hardening

* Clean JavaScript form input (avoid XSS)
* Decouple API auth key from user password
* Fully support https installations

