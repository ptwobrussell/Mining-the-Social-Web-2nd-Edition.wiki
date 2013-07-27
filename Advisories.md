## 26 July 2013 - An Important Note to Virtual Machine Users

A significant pull request was merged in on July 26, 2013 around 9pm (CST) that provides an enhancement to the way the book's Vagrant-based virtual machine is configured. If you were an adopter of the book's virtual machine on or before 26 July 2013, you will probably want to do complete the following steps to get in a good spot for moving forward with the code. If you pulled the code after July 26, this advisory will not affect you.

* Save any work in IPython Notebook that you don't want to lose by copying the ipynb file to another location
* `git pull` - Update your repository's code
* `vagrant destroy` - Kill the existing virtual machine
* `vagrant plugin install vagrant-berkshelf` - Install a required Vagrant plugin
* `vagrant up` - Re-bootstrap your virtual machine with Chef-based configuration management. The first bootstrap takes ~20 minutes, which is significantly faster than the previous approach.

Enjoy!