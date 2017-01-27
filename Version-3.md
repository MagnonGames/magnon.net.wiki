Version 3 is meant to be a semi major revision to the website. Some goals include:
* Better design
* Rely less on server (essentially serverless)
* Better accessibility (screenreader support, keyboard navigation, better contrast, etc)
* Automatic building and publishing
* Multiple distribution channels for beta, production, etc.
* Some basic unit testing
* Use web-components
* Better games page

# Design
The design is not yet finalized but it will not be a *major* overhaul of the current website. It will be tweaked quite a lot but the basics are already in the current version. We will however be moving to more of a single page design where you can find most of what you need on the home page.

# Serverless
The goal is to rely as little on the server as possible. We will have node running in the background, but the intention is to not use it if not necessary. What it might be used for is stuff like caching, but what it should not be used for is any kind of rendering or API. That should be handled by NGINX and external services respectively.

# Accessibility
Currently, the website is very difficult to use if you aren't using an analog input method and have perfect sight. While it is likely that people who need screenreaders don't play games, I don't think it's fair to just assume that anyway. We should allow anyone who can use a computer to some degree to use our website.

# CI and Publishing
We should have Travis build the website on every push. There should also be branches for beta, production and the like which, when built by Travis, will be published live to the website without any manual work.

# Testing
While I don't know exactly how to execute this in the best way, we definitely want some kind of testing to make sure stuff we have already fixed don't break again. We may not be able to get perfect BDD, but we should aim to be close or at least have somewhat good TDD.

# Web-components
Some people don't believe in web-components, but to those people I like to just say "well, then you don't care about freedom". Web-components are great if you are planning on using a specific component on multiple projects but you aren't sure which framework these pages will use. For magnon.net, the plan is to not use any framework and only web-components. It should be noted however that because of web-components not being too standardized at the moment, we should try to keep usage of them to only necessary or non-breaking situations. Examples of these include the header (which we may want to use in other places) and containers (which will evaluate in any environment even if web-components aren't supported).

# Game Pages
The current game pages aren't that great at showing off the games. It really doesn't help that they are hard to find and not too well advertised. The new game pages will be linked to from the home page and they will contain more engaging information than before, such as Twitter feeds, social media links, videos, etc.