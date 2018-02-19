Here is a in-progress list of items that we should ensure we are testing for:


## Regression Tests

* [ ] Avatars persist across updates
* [ ] "Code" is renamed as "Files" in top left tab of repo, with a font awesome file icon
* [ ] Options not available if not logged in: explore, private repos (not just removed from header, but get a 404 page)
* [ ] Options available if logged in: explore
* [x] Access to private repos is restricted
* [ ] License file is created in new repos as `LICENSE.md` with correct CC BY-SA text
* [ ] Scrub tool functions for a repo
* [x] Google Analytics code present
* [ ] Webhook(s) are trigged on push and/or web editor commit
* [ ] TOC yaml files link to the correct places within the repo
* [ ] Create private repo option disabled for regular users (unless user is an admin)
* [x] Admin is able to delete a user
* [ ] Hashtag feature
  * [ ] Hashtagged items appear as links on pages
  * [ ] /hashtag tab and location appear on 'ubn' and 'ubc' repos
  * [ ] Disambiguation pages work

## Acceptance Tests

* [x] Any user can fork from any public repo
* [x] Any user can create a PR for any public repo
* [ ] Emails are sent to appropriate parties on appropriate actions
  * [ ] When someone is assigned an issue, they are emailed
  * [ ] Comments on issues send emails to parties included on that issue (owner, assignee, commentors get emails)
  * [ ] New user registration sends email to user
* [x] Web editor works
* [x] Battery of tests against API
  * [x] Create repo
  * [x] Get repo
  * [x] Delete repo
  * [x] Get list of all repos
  * [x] Get list of repos for user
  * [x] Check that "username" is in output of repo list
* [x] Log in, log out.
* [x] Register new user
* [ ] User can cancel registration - all info and repos deleted
* [x] Create public repos
* [ ] Edit file formats: .txt, .md, .usfm, .json, .yml/yaml
* [ ] Watch/unwatch
* [ ] Star/unstar
* [x] Download zip, gz, individual file, from branch/tag/commit
* [x] Clone and push to repo
  * [x] Over SSH
  * [x] Over HTTPS

Items checked above are being tested against production via https://github.com/unfoldingWord-dev/nagios_plugins/blob/master/gogs_acceptance_test.sh, or by the integration test suite.