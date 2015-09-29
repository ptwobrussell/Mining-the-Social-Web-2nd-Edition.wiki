I don't know if this is the place to discuss these kinds of problems but I am having trouble installing vagrant and running in on my mac OX Yosemite 10.10.5. I have installed the Virtual Box and Vagrant and have run the command: 

```
vagrant init hasicorp/precise32
```
without problems. When I try "vagrant up" I get the error message: 
> ==> default: Box 'hasicorp/precise32' could not be found. Attempting to find and install...
    default: Box Provider: virtualbox
    default: Box Version: >= 0
The box 'hasicorp/precise32' could not be found or
could not be accessed in the remote catalog. If this is a private
box on HashiCorp's Atlas, please verify you're logged in via
`vagrant login`. Also, please double-check the name. The expanded
URL and error message are shown below:

URL: ["https://atlas.hashicorp.com/hasicorp/precise32"]
Error: The requested URL returned error: 404 Not Found

Any suggestions from anyone? 