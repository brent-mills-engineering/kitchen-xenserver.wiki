Edit your cookbook's Gemfile to include kitchen-xenserver under `group :development do`.

```ruby
group :development do
  gem 'berkshelf', :git => "https://github.com/berkshelf/berkshelf.git"
  gem 'test-kitchen'
  gem 'guard'
  gem 'guard-kitchen'
  gem 'foodcritic'
  gem 'kitchen-xenserver'
end
```