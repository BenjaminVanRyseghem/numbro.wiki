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
bower register numbro git://github.com/BenjaminVanRyseghem/numbro.git
# now all semver tags pushed to github will be found by bower
```

# Publishing A New Version

1. First, `git checkout develop && git pull origin develop`
1. Then, increment either the major, minor, or patch version as [semantically correct](http://semver.org/) by the changes made since the last release. There is a grunt task to increase the version of all the relevant files.

  ```sh
  # to increase the patch version number
  npm run bump:patch
  
  # to increase the minor version number
  npm run bump:minor
  
  # to increase the minor version number
  npm run bump:major
  
  #... for more options see https://github.com/stevelacy/gulp-bump
  ```
1. Update the changelog. Add an entry for the new version. Add a line for each change and thank the contributor(s).
1. Run `npm install` to generate the dist files.
1. Make a commit with version number and changelog changes with the message "Release X.X.X"
1. Push the new version as a tag to github/npm. There's a npm script for this.

  ```sh
  npm publish
  ```

1. Merge `develop` into `master`: `git push --force-with-lease origin develop:master`
1. Push tag: `git push --tags`
1. Update the webpage. Only a `npm add numbro` should be necessary. But if file structure changed, ensure that the installation steps are still correct
1. Write a news post for the website
1. Update the cdnjs url according to the [documentation](https://github.com/cdnjs/cdnjs#adding-a-new-or-updating-an-existing-library)
1. Mark tag as release on Github