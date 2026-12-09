# Contributing to bcnencomu

## Code and specs

- Follow the repository's Rails and Decidim conventions. Use the Ruby version in `.ruby-version`, the Node version in the GitHub Actions workflows, and the dependencies pinned in `Gemfile.lock` and `package-lock.json`. Check the locked Decidim fork and revision before working on upstream integrations.
- Keep customizations in the Rails application and their specs in `spec/`. Preserve unrelated working-tree changes and avoid editing installed gems.
- Add RSpec coverage for every feature and a regression spec for every bug fix. Use a request or system spec when behavior crosses routes, views, or permissions. Cover organization isolation when a feature reads or changes organization data.
- Add user-facing strings in Catalan (`ca`), Spanish (`es`), and English (`en`) under `config/locales/`.
- Put application migrations in `db/migrate/`. Regenerate `db/schema.rb` by running the migration.

## Upstream overrides

- Record each overridden upstream file in the root `spec/lib/overrides_spec.rb`, including replacement templates and Ruby patches. Use one entry per upstream file with its gem name, gem-relative file path, and MD5 from the version or revision pinned in `Gemfile.lock`.
- If a dependency update changes a checksum, review the upstream change and verify the override before refreshing the checksum. Run the checksum spec and a behavior spec that exercises the actual render or execution path.

## Checks before handoff

- Run every RSpec command with `env -u DEBUG` and ensure local environment setup leaves `DEBUG` unset. Start with focused specs, then run the affected suites. For the full application suite, use `env -u DEBUG bundle exec rspec spec/`.
- Follow `.github/workflows/test.yml` for test setup. It uses PostgreSQL 16 with the test schema loaded, compiled assets, and Chrome with ChromeDriver for browser specs.
- Run `bundle exec rubocop -P` as configured in `.github/workflows/lint.yml`. Run `bundle exec erb_lint` with changed ERB paths, `npm run eslint` for JavaScript changes, and `npm run stylelint` for SCSS changes.
- Fix offenses introduced by the change. Run `git diff --check` before handoff and report which checks ran, which failed, and which were blocked by the local environment.
