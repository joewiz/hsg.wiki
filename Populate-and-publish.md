## current focus

- we want to be sure that when we go live, the server can sustain the new load
- so let's begin to make use of test server
- the test server should receive POST commit hook notice of push to development branch, fetch changes, and autodeploy commits to the test server
- new commit should build a new xar and redploy the app
- ideally would also fire jenkins test suite, give us a report about speeds, etc.

## packages

- hsg-shell: https://github.com/eXistSolutions/hsg-shell
- tei-simple-pm: http://exist-db.org/exist/apps/public-repo/packages/tei-simple.html
- frus: https://github.com/HistoryAtState/frus/releases
- pocom: https://github.com/HistoryAtState/pocom/releases
- gsh: https://github.com/joewiz/gsh/releases
- (all other data and code packages - see [[Repo structure]])

## scenarios

- production (the public facing server)
- development (10+ individual editors and developers running copies of public facing code with their own local changes)
- web-based editing (non-technical users making edits to content via web interface, aka CMS)

## use cases

- standing up a new system (be it production or development)
- updating an already set-up system
- pushing changes from an editing/development system to production/repo/others
- editing and publishing edited content via CMS (web-based content management system hosted on password-protected portion of public facing server)

### approaches to use case 1 (installation)

- download .xars to disk, place in autodeploy directory, installed upon startup
- download .xars to db, install via script
    https://github.com/HistoryAtState/frus/releases/tag/v0.1.0
    https://github.com/HistoryAtState/frus/releases/download/v0.1.0/frus-0.1.xar
    repo:install-and-deploy-from-db('/db/apps/public-repo/public/frus-0.1.xar')
- host a public-repo, install all apps via dashboard

### approaches to use case 2 (updates)

- assuming updates are posted to github
    - post-commit hook (post to remote server instruction that update is available to be fetched)
    - this assumes the remote server is on to receive the POST
    - which is a good assumption for production, but not for development systems
    - dev systems can fetch repos, build from git
- assuming a public-repo, the public-repo can fetch updates via Git post commit hooks
    - prod and dev systems can subscribe to public repo via RSS

### approaches to use case 3 (pushing local work)

- editor wants to work on a draft branch
    - check out draft branch
    - make edits
    - commit, even push to draft branch locally or remote
- editor has an updated file/branch ready to publish
    - merge branch to production branch on git repo
    - this triggers post-commit hook to push newly updated file(s) or complete xars to public-repo

### approaches to use case 4 (editing data in CMS)

- user sees a typo, wants to correct it
    - user logs into CMS
    - user selects content to edit, makes edits (asks colleague/supervisor to review, so wants to stage edit)
    - user approves edit for release on public site (immediate vs. scheduled)
- (how does this release happen?)

## open questions

- which of these approaches to each use case make the most sense?
- what other factors need to be considered?