source "https://rubygems.org"

gemspec

# Match the CI dependency sets without raising the gem's Ruby requirement.
rails_version = RUBY_VERSION.start_with?('3.0.') ? '~> 6.1.0' : '~> 7.2.0'
gem 'activesupport', rails_version
gem 'activerecord', rails_version
gem 'logger'
gem 'rspec', '~> 3.0'
gem 'activerecord-jdbcsqlite3-adapter', platform: :jruby
gem 'sqlite3', '~> 1.4', platform: :ruby
gem 'simplecov', require: false
