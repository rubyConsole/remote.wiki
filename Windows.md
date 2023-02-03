Open `Start Command Prompt with Ruby` and enter the following commands

***

```ruby
rails new remote
```
```ruby
cd remote
```
```ruby
ruby bin/rails generate controller Remote index --skip-routes
```
**`config/routes.rb`**
```ruby
Rails.application.routes.draw do
  root "remote#index"
  get "/remote", to: "remote#index"
end
```