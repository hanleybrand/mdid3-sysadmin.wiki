# Setting up a Mac for MDID3 Development 

## Getting python right

Unless you know better, just follow the [Hitchhiker's Guide To Installing Python on Mac OS X](http://docs.python-guide.org/en/latest/starting/install/osx.html)

### Summary of the guide:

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

    
    
    


    
