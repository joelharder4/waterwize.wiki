# Deployment Instructions

### Steps

1. Open a terminal and run `ssh socs@aquametric.socs.uoguelph.ca`. You can also do this through VSCode or whatever you prefer.
    - Remember that if you are off campus you will have to be using the VPN
    - The password is RatingSeediestCramping
2. Once you are connected, `cd waterwize`
3. Stop the docker container
    - `sudo docker compose -f compose.deploy.yaml down -v`
4. Pull the most recent changes:
    - Note: the server does NOT have write permissions, you will not be able to push anything and that is intentional
    - `git checkout main`
    - `git pull`
5. Start the docker container to make sure it works
    - `sudo docker compose -f compose.deploy.yaml up -d --build`
    - It will take a little while for it to rebuild
6. Test the app at https://aquametric.socs.uoguelph.ca/ and make sure everything works.
    - If something doesn't work - do not continue deploying. Raise the issue in the Teams chat and get the problem resolved.
7. Once you know everything works, stop the docker container - we'll come back to it.
    - `sudo docker compose -f compose.deploy.yaml down -v`
8. Open the repository on your local machine but keep the remote ssh terminal open.
9. Pull the most recent changes:
    - `git checkout main`
    - `git pull`
10. Merge the latest changes into the deploy branch:
    - `git checkout deploy`
    - `git merge main`
11. If there are any merge conflicts, resolve them now.
    - The best option is probably to accept incoming changes because that is what you tested in step 6.
12. `git push`
13. Go back to the remote server terminal, or ssh again if you closed the connection.
14. Switch to the deploy branch
    - `git checkout deploy`
15. Pull latest changes
    - `git pull`
16. Start the docker container to make sure it works (again)
    - `sudo docker compose -f compose.deploy.yaml up -d --build`
17. Double check everything is working as intended at https://aquametric.socs.uoguelph.ca/.
18. Done!