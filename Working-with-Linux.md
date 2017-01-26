***
##Working from personal machines##

If you aim to work from your personal machines and not use the ones provided in the laboratory, **it is crucial that the versions of packages you use are reported**. As discussed with the module supervisor, the assignments could be carried out in **any** programming language and software version.

Find out which versions are available in your machine:

`python -c"import nltk, sklearn, scipy, numpy as np;print 'Versions installed\n','sklearn:',sklearn.__version__,'numpy:',np.__version__, 'scipy:',scipy.__version__,'nltk:',nltk.__version__"`

Regarding Python, the laboratory machines work with **v2.7**, while running the above line produces:

**_sklearn: 0.16.1 numpy: 1.11.0 scipy: 0.17.0 nltk: 3.0.5_**

###Attention###
**Please note** that it was recently decided to shift the laboratory content towards Python3. Although this change is preferred, in order to provide equal opportunity to those without personal machines, the labs are going to follow the closest working configuration of the lab-machines. This is due to the lack of administrative privileges, which are required for modifying core OS content.

***
##Installing multiple, but only using specific versions of software##
Using the **virtual environment** command (for more information visit [this](http://askubuntu.com/questions/244641/how-to-set-up-and-use-a-virtual-python-environment-in-ubuntu) page or the [official](https://virtualenv.pypa.io/en/stable/) page) and after installing the preferred versions, one can set-up environments that use specific combinations of package versions, i.e., python v2.7, numpy 1.11.0, e.t.c., without having to compromise the ones defined by the system.