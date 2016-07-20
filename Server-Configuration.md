There are a number of configuration options available for our server. Below is a list of all of them with their default values.

```ruby
# QPush server config defaults
{
  redis_url: ENV['REDIS_URL'],
  database_url: ENV['DATABASE_URL'],
  redis_pool: 10,
  database_pool: 10,
  workers: 2,
  namespace: 'default',
  queue_threads: 2,
  perform_threads: 2,
  delay_threads: 1,
  priorities: 5,
  jobs_path: '/jobs'
}
```
We can modify any of these by providing a config file during the launch of a QPush server.

`$ bundle exec qpush-server -c config.rb`

```ruby
# QPush server configuration
QPush.configure do |config|
  config.redis_url = ENV['REDIS_URL']
  config.redis_pool = 10
  config.jobs_path = '/path/to/jobs'
  config.workers = 5
  # etc...
  # ...
  # ...
end
```

Below is a list of the config options with brief explanations of their meanings:

