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