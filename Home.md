# dotfiles

  * [[bash]]
  * [[vim]]

# Installing

    git clone git://github.com/jweslley/dotfiles.git ~/.dotfiles

Then `cd` into the repo and run the following command to fetch the submodules:

    git submodule update --init
    git submodule foreach "git checkout master | git checkout gh-pages"
    git submodule foreach git pull

# Configuring

## Configuring vim

At first usage of vim, type `:` while in command mode and execute:

    call pathogen#helptags()

This will make the plugins documentations available upon `:help`

### Dependencies

  * Ruby (for the Command-T plugin)
  * [Exuberant Ctags](http://ctags.sourceforge.net/)
  * Ncurses-term

In Debian systems, you will have to do:

    apt-get install exuberant-ctags ncurses-term

### Extra configuration

#### Command-T

To build the native extension from Command-T plugin, so you will have to do this:

    cd ~/.vim/bundle/Command-T/ruby/command-t
    ruby extconf.rb
    make

#### Markdown-preview

### Credits

  * Vimrc file inspiration from [Vincent Driessen](http://nvie.com/posts/how-i-boosted-my-vim/).
  * Some hacks from [Steve Losh](http://stevelosh.com/blog/2010/09/coming-home-to-vim/) and [Vimcasts](http://vimcasts.org).
