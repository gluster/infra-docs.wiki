We need to upgrade our Gerrit server. It runs on Centos 5. Here's a rough plan of what we plan to do about it

## Use a standalone PostgreSQL instance
* **Risk**: Low
* **Planned Automation**: PostgreSQL ansible role.
* **Date**: late Oct.
* Setup PostgreSQL on Centos 7 and use a DB on that instance for Gerrit.

## Create a new VM with Centos 7 
* **Risk**: Medium
* **Planned automation**: Gerrit config in Ansible, Apache config in Ansible.
* **Date**: Mid-Nov
* Create a new VM with Centos 7. Get a staging site working on Centos 7.
* We need to test replication onto an external server with the right keys to confirm they all work.
* Once the staging VM is ready, do a quick rsync for /git directory and any config changes
* Switch out the IP address so we're up and running quickly.

## Create a new VM for staging
* **Risk**: Medium
* **Planned Automation**: Gerrit install and setup, python-bugzilla configuration
* **Date**: Early December (Sufficiently before Christmas Shutdown)
* Once we've on Centos 7, create a new VM to use as staging.
* This time upgrade the Gerrit version and make it available for testing for 3 weeks.