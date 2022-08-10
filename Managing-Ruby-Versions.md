As of 4/14/2022 Ruby version 2.6 is no longer supported. It will not receive any security updates, nor any updates going forward.

To fix this, you'll need to update your Ruby version. This needs to happen in two places: locally, and on Federalist.

## Updating the Federalist Ruby version

- Linter.yml update: You need to change the Ruby version in line 45 of the linter.yml file, which runs all of our linters via Github SuperLinter. It's in /.github/workflows/linter.yml

- a11y.yml update: You need to update line 15. It's in /.github/workflows/a11y.yml

- .ruby-version - update this file.

- Gemfile - update line 2

- After updating the Gemfile you'll need to reinstall all of the Ruby dependencies, so run `bundle install` in the command line

## Local install

The thing to do is install some extra software via homebrew to install and select the correct version of Ruby. The safest Ruby version to work with is 2.7.4.

All of the following steps occur in the command line of the terminal. Do not type the ‘%’ at the beginning, this is just a standard to indicate that you’re using the terminal. 

1. Install ruby-install: https://github.com/postmodern/ruby-install
 
```% brew install ruby-install```
 
2. Install Ruby version 2.7.4
 
```% ruby-install ruby 2.7.4```
 
3. Install chruby: https://github.com/postmodern/chruby#readme
 
```% brew install chruby```
 
4. Add chruby to your .zshrc or .bashrc file:
 
```% source /usr/local/share/chruby/chruby.sh```
 
5. Restart your terminal.
 
6. Change the ruby version to 2.7.4
 
```% chruby ruby-2.7.4```
 
7. Navigate to the beta-ada repository on your computer. 
	
```% cd then-whatever-the-path-to-your-beta-ada-repo-is```
 
8. Run the build script:
```% npm run build```


Occasionally you'll need to point to the correct version of the Ruby. You'll know when because ```bundler``` will break and throw an error. To do so type the following into the command line:
```chruby ruby-2.7.4```
You can replace the 2.7.4 with whatever version you want to use.
