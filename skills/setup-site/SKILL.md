---
name: setup-site
description: Set up a new site on a Ploi server, including its git repository, database, .env file, first deployment and SSL certificate. Use when the user wants to host a project or add a new site on Ploi.
argument-hint: "[domain]"
---

# Set up a site on Ploi

Requested domain: $ARGUMENTS

Use the tools of the Ploi MCP server. If they are unavailable or ask for authentication, tell the user to run `/mcp`, pick ploi and choose Authenticate, then stop.

Ploi's MCP server cannot delete sites or databases. Mistakes have to be cleaned up in the panel, so agree on a plan before creating anything.

## 1. Collect what you need

- **Server.** Call `list-servers`. Ask which one when there is more than one candidate.
- **Existing site.** Call `list-sites` for that server. If the domain exists, continue with that site and only add what is missing.
- **Repository.** Read the git remote and branch of the current directory. Providers are `github`, `gitlab`, `bitbucket`, `forgejo` and `custom`.
- **Project type and web directory.** Read them from the project. Laravel uses `/public`. Use `/` when the app serves from its root. Follow the enum of `create-site` for `project_type`.
- **Database.** Check whether the project needs one. Call `list-databases` to avoid a name that is taken.

## 2. Show the plan

List the server, domain, web directory, repository, branch, database name and whether you will request SSL. Wait for the user to approve it.

## 3. Create

Work in this order and wait for each step. Creation runs in the background. Check about every 10 seconds, and stop with a report if a step takes longer than 10 minutes.

1. `create-site`, then poll `get-site` until the status is `active`. Leave `deployment_type` at its default, because a site with custom deployments cannot take a repository afterwards.
2. `install-site-repository`, then poll `get-site` until it is `active` again. For a PHP project with a `composer.json`, pass `install_composer`. If the git provider is not linked, the user has to link it in their Ploi profile first.
3. `create-database` with `site_id`, `user` and `password`, if the project needs a database. Names and users take letters, numbers and underscores, no dashes. Generate a random password of at least 24 letters and numbers. Poll `get-database` until it is active.

If a create call returns an error or times out, list the existing resources before you retry. Otherwise you may create the same thing twice.

## 4. Environment file

1. Read the current file with `get-site-env`.
2. Change only the keys that need it, such as `APP_ENV`, `APP_DEBUG`, `APP_URL` and the `DB_*` values. Keep every other line.
3. `update-site-env` replaces the whole file, so send the complete contents. If there was no file, start from `.env.example` in the project.
4. Laravel needs an `APP_KEY`. Keep an existing one, because replacing it makes encrypted data unreadable. Generate one only when it is empty.

Never copy the local `.env` to the server without asking. Do not print secrets in your replies. List the names of the keys you changed, and of the keys the user still has to fill in.

## 5. First deployment

Show the script from `get-deploy-script` if it misses a step the project needs, such as a frontend build, and ask before you call `update-deploy-script`. Then call `deploy-site` and poll `get-deployment` until it is `success` or `failed`. On failure, read `get-deployment-log` and explain the cause.

## 6. SSL

Let's Encrypt needs the domain to point to the server. Compare the DNS records of the domain with the IP address of the server.

- If they match, call `request-certificate` and poll `list-certificates` until it is `active`. Add `www` only when that record points to the server too.
- If the domain uses a proxy such as Cloudflare, the addresses differ. Ask the user whether the proxy forwards to this server.
- If DNS is not ready, give the user the record to create and leave SSL for later. Failed requests count towards the Let's Encrypt rate limits.

## 7. Report

Say what exists now, what failed and what the user still has to do. Open the site with a request and report the status code you got.
