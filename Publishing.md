# Initial Setup

This is one time setup that the maintainer will need to do.

## NPM setup

```sh
npm set init.author.name "Your Name"
npm set init.author.email "you@example.com"

# this will login, or create account if you don't have one
npm adduser
# once you have an account you can use 'npm login'
```

## Bower setup

```sh
npm install -g bower
cd path/to/project
bower register numbro git://github.com/foretagsplatsen/numbro.git
# now all semver tags pushed to github will be found by bower
```

# Publishing A New Version

1. First, increment either the major, minor, or patch version as [semantically correct](http://semver.org/) by the changes made since the last release. There is a grunt task to increase the version of all the relevant files.

  ```sh
  # to increase the patch version number
  grunt bump:patch
  
  # to increase the minor version number
  grunt bump:minor
  
  # to increase the minor version number
  grunt bump:major
  
  #... for more options see https://github.com/vojtajina/grunt-bump
  ```
1. Update the changelog. Add an entry for the new version.
1. Make a commit with version number and changelog changes with the message "Release X"
1. Push the new version as a tag to github/npm. There's a grunt task for this.

  ```sh
  grunt publish
  ```