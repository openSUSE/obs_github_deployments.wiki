To make sure that we are all in the same page. That's how we are going to use the github deployment backend:

- Block the next deployment:
  - Technically, we are going to create a new deployment in the GH deployment database, with a status queued and a reason for the block

- Unblock the next deployment
  - if the last deployment has the status queued, we update its status to "inactive"

- Check if Deployments are locked:
  - Check if the last deployment has a "queued" status. If not, deployment is unblocked.


How it work together with Ansible:

The tool, will be then integrated into ansible. Ansible, before to run any step in the playbook, will check if the deployment is blocked. If it's blocked, it will print the reason of the block to the user, and exit. 


- After ansible ran without issues, it will update the status of the last deployment to success or failed
  - We can add the commit SHA to that, similar with what we do with the rocket chat notification: The last deployed commit.

Conditions to mark a deployment a success:
  - Ansible deployed the new package, no error was thrown and the systemd services are running

Conditions to mark a deployment as failure:
  - Errors by ansible deployment or systemd services aren't running after deployment 