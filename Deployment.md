## Overview
Most Tornado apps are run as single processes. For production, there are no officially endorsed/preferred ways of managing your Tornado deployments, however this page will recommend and gather some best practices.

## Development
When [debug mode](http://www.tornadoweb.org/documentation/overview.html#debug-mode-and-automatic-reloading) is enabled, templates are not cached and the app will automatically restart during development. This will fail if a Python syntax error occurs, however.

You might want to run your app from a terminal multiplexer like [screen](http://www.gnu.org/software/screen/)or [tmux](http://tmux.sourceforge.net/) for more flexibility in leaving things running and tracing fatal errors. 

### Instrumentation

## Production
Typically in production, multiple tornado app processes are run (at least one per core) with a frontend proxy.  Tornado developer bdarnell has a [tornado-production-skeleton](https://github.com/bdarnell/tornado-production-skeleton/) illustrating this using [Supervisor](http://supervisord.org/) (process management) and [nginx](http://nginx.org/) (proxying).

### Process Management

### Proxying
The official docs includes an [example for running nginx](http://www.tornadoweb.org/documentation/overview.html#running-tornado-in-production) as a load balancing proxy and for serving static files.
* 