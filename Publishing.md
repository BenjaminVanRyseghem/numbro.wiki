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

# Publishing

Our publish task is really just some thin wrapping around https://github.com/geddski/grunt-release 
to allow for confirmation before publishing.

**Patch Release:**
```sh
grunt publish
```
or
```sh
grunt publish:patch
```

**Minor Release:**
```sh
grunt publish:minor
```

**Major Release:**
```sh
grunt publish:major
```

**Pre-release**
```sh
grunt publish:prerelease
```
`prerelease` will just update the number after `MAJOR.MINOR.PATCH` (eg: `1.0.0-1`)

### Releasing Unstable/Beta Versions
Sometimes it is useful to publish an 'unstable' or 'beta' version to `npm`, while leaving your last
stable release as the default that gets installed on an `npm install`.  You can enable this flag by 
passing the CLI arg:


```sh
grunt publish --npmtag canary
```