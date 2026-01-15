# Generate Rails Application

## Task Overview
In the code/ directory generate a Rails 8 application with PostgreSQL, Tailwind CSS, Rspec, Flowbite, and Capybara to serve as the foundation for the project.

## Prerequisites
- Review PRD and technical requirements in ../1_big-picture/
- Ensure development environment has Ruby, Rails 8, and PostgreSQL installed
- Review design system guidelines in ../3_design-system/

## Tasks

- [ ] 1.0 Create Rails Application
  - [ ] 1.1 Generate Rails app: `rails _8.0.2_ new app_name --database=postgresql --css=tailwind`
  - [ ] 1.2 Navigate to app directory: `cd app_name`
  - [ ] 1.3 Install Tailwind: `bundle exec rails tailwindcss:install`
  - [ ] 1.4 Setup database: `bundle exec rails db:create db:migrate`
  - [ ] 1.5 Install RSpec: `bundle exec rails generate rspec:install`
  - [ ] 1.6 Verify RSpec works: `bundle exec rspec`

- [ ] 2.0 Set up Core Gems
  - [ ] 2.1 Add production gems to Gemfile (figaro, decanter)
  - [ ] 2.2 Add testing gems to Gemfile (factory_bot_rails, faker, database_cleaner-active_record, shoulda-matchers, capybara, simplecov)
  - [ ] 2.3 Add production gems (redis, sidekiq, sentry-ruby, sentry-rails, aws-sdk-s3)
  - [ ] 2.4 Run bundle install: `bundle install`
  - [ ] 2.5 Add platform compatibility: `bundle lock --add-platform x86_64-linux`

- [ ] 3.0 Set up Flowbite for UI Components
  - [ ] 3.1 Add Flowbite to importmap: `config/importmap.rb`
  - [ ] 3.2 Import Flowbite in application.js
  - [ ] 3.3 Verify Flowbite loads correctly

- [ ] 4.0 Create Hello World Page
  - [ ] 4.1 Generate controller: `rails generate controller Pages hello`
  - [ ] 4.2 Create route for hello page
  - [ ] 4.3 Style page with Tailwind CSS
  - [ ] 4.4 Add Flowbite tooltip component to test integration
  - [ ] 4.5 Verify page loads at `http://localhost:3000/hello`

- [ ] 5.0 Set up Capybara for E2E Testing
  - [ ] 5.1 Configure Capybara in `spec/rails_helper.rb`
  - [ ] 5.2 Create simple system test for Hello World page in `spec/system/hello_world_spec.rb`
  - [ ] 5.3 Add selenium-webdriver to Gemfile if not present: `bundle add selenium-webdriver --group test`
  - [ ] 5.4 Verify tests run: `bundle exec rspec spec/system`

- [ ] 6.0 Commit Changes
  - [ ] 6.1 Stage all changes: `git add .`
  - [ ] 6.2 Commit: `git commit -m "Generate Rails application with core dependencies"`

- [ ] 7.0 Final Setup & Verification
  - [ ] 7.1 Run full test suite: `bundle exec rspec`
  - [ ] 7.2 Start Rails server: `rails server`
  - [ ] 7.3 Visit `http://localhost:3000/hello` and verify everything works
  - [ ] 7.4 Check that all JavaScript components load correctly
  - [ ] 7.5 Review logs for any errors or warnings

## File Tracking

| File Path | Purpose | Task Ref | Status |
|-----------|---------|----------|---------|
| code/app_name/Gemfile | Core gem dependencies | 2.0 | ⏳ |
| code/app_name/config/database.yml | Database configuration | 1.1 | ⏳ |
| code/app_name/config/importmap.rb | JavaScript imports | 3.1 | ⏳ |
| code/app_name/app/controllers/pages_controller.rb | Static pages controller | 4.1 | ⏳ |
| code/app_name/config/routes.rb | Application routes | 4.2 | ⏳ |
| code/app_name/spec/rails_helper.rb | RSpec configuration | 1.5, 5.1 | ⏳ |
| code/app_name/spec/system/hello_world_spec.rb | E2E test | 5.2 | ⏳ |

## Notes

- Ensure PostgreSQL is running before creating the database
- The app uses importmap-rails for JavaScript management (no webpack/yarn)
- Flowbite provides pre-built Tailwind components
- Run tests frequently to catch issues early

## Troubleshooting

- If database creation fails, check PostgreSQL is running: `brew services list`
- For JavaScript issues, check browser console and `rails assets:precompile`
- If tests fail, check Capybara configuration and Chrome/ChromeDriver versions 