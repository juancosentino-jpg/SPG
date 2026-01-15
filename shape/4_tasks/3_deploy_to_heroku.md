# Deploy to Heroku

## Task Overview
Deploy the Rails application to Heroku using a mono repo structure with proper buildpack configuration and environment setup.

## Prerequisites
- [ ] Rails application created and tested locally (Task 1 completed)
- [ ] Heroku CLI installed and authenticated
- [ ] Git repository initialized at project root

## Tasks

- [ ] 1.0 Create app.json Configuration
  - [ ] 1.1 Create `app.json` file in the Rails app directory (code/[app_name]/app.json)
  - [ ] 1.2 Configure with the following structure:
    ```json
    {
      "name": "[app-name]",
      "scripts": {
        "postdeploy": "rake db:migrate && rake db:seed"
      },
      "addons": [
        {
          "plan": "heroku-redis:mini"
        },
        {
          "plan": "heroku-postgresql:essential-0"
        }
      ],
      "formation": {
        "web": {
          "quantity": 1,
          "size": "basic"
        },
        "worker": {
          "quantity": 1,
          "size": "basic"
        }
      },
      "buildpacks": [
        {
          "url": "https://github.com/lstoll/heroku-buildpack-monorepo"
        },
        {
          "url": "heroku/ruby"
        }
      ],
      "env": {
        "APP_BASE": {
          "required": true,
          "value": "code/[app-name]"
        },
        "RAILS_MASTER_KEY": {
          "required": true
        }
      }
    }
    ```
  - [ ] 1.3 Replace [app-name] with actual application name
  - [ ] 1.4 Adjust addons and formation based on project requirements

- [ ] 2.0 Prepare Rails Application for Heroku
  - [ ] 2.1 Ensure `config/master.key` exists (or create if missing)
  - [ ] 2.2 Update `config/database.yml` production settings if needed
  - [ ] 2.3 Add `ruby` version to Gemfile if not specified
  - [ ] 2.4 Ensure all gems are compatible with Heroku

- [ ] 3.0 Create Heroku Application
  - [ ] 3.1 Navigate to project root directory
  - [ ] 3.2 Create Heroku app: `heroku create [app-name]`
  - [ ] 3.3 Set buildpacks in order:
    - `heroku buildpacks:add https://github.com/lstoll/heroku-buildpack-monorepo`
    - `heroku buildpacks:add heroku/ruby`
  - [ ] 3.4 Set APP_BASE config var: `heroku config:set APP_BASE=code/[app-name]`
  - [ ] 3.5 Set Rails master key: `heroku config:set RAILS_MASTER_KEY=$(cat code/[app-name]/config/master.key)`

- [ ] 4.0 Configure Addons
  - [ ] 4.1 Add PostgreSQL: `heroku addons:create heroku-postgresql:essential-0`
  - [ ] 4.2 Add Redis if needed: `heroku addons:create heroku-redis:mini`
  - [ ] 4.3 Verify addons: `heroku addons`

- [ ] 5.0 Deploy Application
  - [ ] 5.1 Commit all changes: `git add . && git commit -m "Configure for Heroku deployment"`
  - [ ] 5.2 Push to Heroku: `git push heroku main`
  - [ ] 5.3 Run database migrations: `heroku run rake db:migrate`
  - [ ] 5.4 Seed database if needed: `heroku run rake db:seed`

- [ ] 6.0 Verify Deployment
  - [ ] 6.1 Open application: `heroku open`
  - [ ] 6.2 Check logs: `heroku logs --tail`
  - [ ] 6.3 Verify all pages load correctly
  - [ ] 6.4 Test critical user flows

- [ ] 7.0 Set Up Continuous Deployment (Optional)
  - [ ] 7.1 Connect GitHub repository to Heroku
  - [ ] 7.2 Enable automatic deploys from main branch
  - [ ] 7.3 Configure review apps if needed

## Notes

- The mono repo buildpack must be set before the Ruby buildpack
- APP_BASE environment variable tells Heroku where to find the Rails app within the mono repo
- Ensure sensitive credentials are never committed to the repository
- Use `heroku logs --tail` to debug deployment issues
- Consider setting up Heroku pipelines for staging/production environments

## File Tracking

| File Path | Purpose | Task Ref | Status |
|-----------|---------|----------|---------|
| code/[app-name]/app.json | Heroku app configuration | 1.1 | ⏳ |
| .gitignore | Ensure secrets are ignored | - | ✅ |
| code/[app-name]/Gemfile | Ruby version specification | 2.3 | ⏳ |
| code/[app-name]/config/database.yml | Production database config | 2.2 | ⏳ |

## Resources

- [Heroku Mono Repo Buildpack](https://github.com/lstoll/heroku-buildpack-monorepo)
- [Heroku Rails Deployment Guide](https://devcenter.heroku.com/articles/getting-started-with-rails7)
- [app.json Schema](https://devcenter.heroku.com/articles/app-json-schema) 