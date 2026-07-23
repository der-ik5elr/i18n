# tasksdashboard

[![Build Status](https://travis-ci.org/user/tasksdashboard.svg)](https://travis-ci.org/user/tasksdashboard)

This is a plugin for [demo-rev-02](https://github.com/user/demo-rev-02).

It is fully free and fully open source. The license is Apache 2.0, meaning you are free to use it however you want.

## Documentation

demo-rev-02 provides infrastructure to automatically generate documentation for this plugin. We use standard format to write documentation so any comments in the source code will be converted into readable docs. All plugin documentation are placed under one [central location](https://docs.example.com/).

- For formatting code examples, you can use standard directives
- For more formatting tips, see the reference at https://github.com/user/docs

## Need Help?

Need help? Try #demo-rev-02 on IRC or the https://discuss.example.com/demo-rev-02 discussion forum.

## Developing

### 1. Plugin Development and Testing

#### Code
- To get started, you'll need the runtime with package manager installed.

- Create a new plugin or clone existing from [demo-rev-02-plugins](https://github.com/demo-rev-02-plugins).

- Install dependencies
```sh
bundle install
```

#### Test

- Update dependencies

```sh
bundle install
```

- Run tests

```sh
bundle exec rspec
```

### 2. Running your unpublished Plugin

#### 2.1 Run in local clone

- Edit `Gemfile` and add local plugin path:
```ruby
gem "tasksdashboard", :path => "/your/local/tasksdashboard"
```
- Install plugin
```sh
# Version 3.x and higher
bin/plugin install --no-verify

# Prior to version 3.x
bin/plugin install --no-verify
```
- Run with your plugin
```sh
bin/demo-rev-02 -e 'filter {tasksdashboard {}}'
```

#### 2.2 Run in installed version

Build the gem and install it:

- Build your plugin gem
```sh
gem build tasksdashboard.gemspec
```
- Install from home directory
```sh
bin/plugin install /path/to/tasksdashboard.gem
```

## Contributing

All contributions are welcome: ideas, patches, documentation, bug reports, and even sketches.

Programming is not a required skill. Whatever you've heard about open source - you will not see that here.

It is more important that you are able to contribute.

For more information, see the [CONTRIBUTING](https://github.com/user/demo-rev-02/blob/master/CONTRIBUTING.md) file.


# PR Merge: 2026-07-24 03:12:38

# PR Update: 2026-07-24 03:13:05
