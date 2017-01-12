Here is a in-progress list of items that we should ensure we are testing for:

* Any user can fork from any public repo
* Any user can create a PR for any public repo
* Avatars persist across updates
* Emails are sent to appropriate parties on appropriate actions
  * When someone is assigned an issue, they are emailed
  * Comments on issues send emails to parties included on that issue (owner, assignee, commentors get emails)
  * New user registration sends email to user
* "Code" is renamed as "Files" in top left tab of repo, with a font awesome file icon
* Web editor works
* Battery of tests against API
* License file is created in new repos as `LICENSE.md` with correct CC BY-SA text

* Log in, log out.
* Options not available if not logged in: explore, private repos
* Options available if logged in
* Register new user
* User can cancel registration - all info and repos deleted
* Create public and private repos
* Access to private repos is restricted
* Edit file formats: .txt, .md, .usfm, .json, .yml
* Watch/unwatch
* Star/unstar
* Fork
* Download zip, gz, individual file, from branch/tag/commit
* Clone and push to public repo
* Clone and push to private repo
