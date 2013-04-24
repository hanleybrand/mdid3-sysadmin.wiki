# Setting up a Mac for MDID3 Development 

## Getting python right

Unless you know better, just follow the [Hitchhiker's Guide To Installing Python on Mac OS X](http://docs.python-guide.org/en/latest/starting/install/osx.html)

Summary of the guide, all commands in [Terminal.app](http://guides.macrumors.com/Terminal):

    # install homebrew package manager
    ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"
    
    # add to your .bash_profile or .bash_rc file
    export PATH=/usr/local/bin:$PATH

    # install a more developer friendly python
    brew install python --framework
    
    # again with the .bash_profile
    export PATH=/usr/local/share/python:$PATH
    
    easy_install pip
    pip install virtualenv
    
    # this step is my idea, do what you want
    mkdir ~/.virtualenvs
    
    virtualenv --distribute ~/.virtualenvs/mdid3

Make sure the following is in your ~/.bash_profile file (```nano ~/.bash_profile``` to edit):

    # brews before ...uh... the apple-distributed binaries
    export PATH=/usr/local/bin:$PATH
    # use custom python
    export PATH=/usr/local/share/python:$PATH
    # this gives a short command that activates the venv for working on mdid3
    alias m3py='source ~/.virtualenvs/mdid3/bin/activate'


    