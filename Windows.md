> 1
```ruby
rails new remote
```
> 2
```ruby
cd remote
```
> 3

**`config/routes.rb`**
```ruby
Rails.application.routes.draw do
  root "remote#index"
  get "/remote", to: "remote#index"
end
```
> 4
```ruby
ruby bin/rails generate controller Remote index --skip-routes
```
> 5

**`app/views/remote/index.html.erb`**
```html
<h1>Remote</h1>
```
> 6
```ruby
ruby bin/rails generate model DeviceCommands title:string body:text
```