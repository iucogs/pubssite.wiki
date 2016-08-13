
## Key paths
- Apache config: `/etc/apache2/sites-enabled/nupubs.cogs.indiana.edu`
- Live folder: `/var/pubs/pubssite/`
  - The user that currently has the checkout setup is the `pubs` user, so we will need to login as `pubs@mind2.cogs.indiana.edu`
- Logs: `/home/pubs/log/`
- Production configuration: `/var/pubs/pubssite/production.ini`

## Update procedure:
1.  `ssh pubs@mind2.cogs.indiana.edu`
2.  `cd /var/pubs/pubssite/`
3.  `git pull`
4.  Close the ssh session by pressing Ctrl+D.
5.  Login as your user on mind2.cogs.indiana.edu.
6.  Run `sudo apachectl restart` to restart the apache instance

## What if things go wrong?
One of the beautiful things about `git` is that you can quickly revert.

Debug using the log files in `/home/pubs/log/`:
- Use `access.log` to find server requests.
- Use `error.log` to get stack traces from the WSGI Application.