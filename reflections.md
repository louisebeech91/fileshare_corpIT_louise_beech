# Reflections

## Set up 

I first cloned the repo inside my VM, but since Ansible and Vagrant code is run
from the host computer in this lab, I had to clone it on my host instead. This
meant I had to set up a new SSH key on my host computer and upload the public
key to GitHub.

**Lesson learned:** SSH keys and git settings belong to the machine, not to the
GitHub account, so each computer I push from needs its own key. I also learned
to only share the public key (`.pub`) and never the private one.
