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

####redis_url
The address of your redis server, with username and password included. This is also required for QPush clients.

####redis_pool
The number of connections to our redis server to make available. This is also required for QPush clients.

####database_url
The address of your relational database, with username and password included. This is only required if your jobs need to access a database. Make sure you add the gem required for whatever database you use. This is only required for QPush servers.

####database_pool
The number of connections to our relational database server to make available. This is only required for QPush servers.

####workers
The number of workers to fork for our server. Each fork runs as a different process. This is only required for QPush servers.

####queue_threads
Within each worker, a number of threads are created. When a job is first queued, it is placed in a general queue. The general queue will determine the job priority, start time, etc, and reposition it in the appropriate place. This is only required for QPush servers.

####perform_threads
The perform threads will take jobs by their priority and run them. This is only required for QPush servers.

####delay_threads
The delay threads will take jobs that have been delayed, and re-queue them once their delayed time has been met. 
This is only required for QPush servers.

####namespace
The namespace to watch for jobs within. Using namespaces means we could run multiple QPush servers with the same redis server - but each running separate jobs. 

For instance, we could run a QPush server dedicated solely to sending emails. We could provide this server with the 'mail' namespace.

When we queue a new job, we would have to provide the namespace we want to use. For example:

```ruby
QPush.job(klass: 'MailJob', namespace: 'mail')
```

####priorities
The number of priority levels to provide. This is only required for QPush servers.

####jobs_path
The path, relative to the process working directory that we place our jobs under. Upon launch, the QPush server will 'require' all the files within this folder - as well as all its subfolders. This is only required for QPush servers.