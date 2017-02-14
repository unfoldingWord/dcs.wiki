Here is a in-progress list of items that we should ensure we are testing for:


## Regression Tests

* [ ] Avatars persist across updates
* [ ] "Code" is renamed as "Files" in top left tab of repo, with a font awesome file icon
* [ ] Options not available if not logged in: explore, private repos
* [ ] Options available if logged in: explore
* [ ] Access to private repos is restricted
* [ ] License file is created in new repos as `LICENSE.md` with correct CC BY-SA text
* [ ] Scrub tool functions for a repo
* [ ] Google Analytics code present
* [ ] Webhook(s) are trigged on push and/or web editor commit
* [ ] TOC yaml files link to the correct places within the repo
* [ ] Create private repo option disabled for regular users (unless user is an admin)
* [ ] Able to delete a user
* [ ] Hashtag feature
  * [ ] Hashtagged items appear as links on pages
  * [ ] /hashtag tab and location appear on 'ubn' and 'ubc' repos
  * [ ] Disambiguation pages work

## Acceptance Tests

* [ ] Any user can fork from any public repo
* [ ] Any user can create a PR for any public repo
* [ ] Emails are sent to appropriate parties on appropriate actions
  * [ ] When someone is assigned an issue, they are emailed
  * [ ] Comments on issues send emails to parties included on that issue (owner, assignee, commentors get emails)
  * [ ] New user registration sends email to user
* [ ] Web editor works
* [ ] Battery of tests against API
* [ ] Log in, log out.
* [ ] Register new user
* [ ] User can cancel registration - all info and repos deleted
* [ ] Create public repos
* [ ] Edit file formats: .txt, .md, .usfm, .json, .yml/yaml
* [ ] Watch/unwatch
* [ ] Star/unstar
* [ ] Download zip, gz, individual file, from branch/tag/commit
* [ ] Clone and push to repo
  * [ ] Over SSH
  * [ ] Over HTTPS
