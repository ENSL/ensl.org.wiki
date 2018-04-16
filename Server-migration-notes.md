1. Try to use Dockerfiles to minimize effort for re-migration
1. Make sure assets + everything are precompiled to Docker image
1. Install etckeeper to track changes in /etc
1. Optimize MySQL so you don't run in to performance issues: run mysqltuner
1. Perhaps even simulate load a bit.
1. Save ALL config files to ENSL repo at least stripped so they are there.
1. Avoid installing software on host machine as much as possible.
1. Make sure you have live data
1. Start DNS transfer in morning so by late evening its all done.
1. Create and TEST how to change DNS settings to fix DNS issues.
1. Make sure root domain is redirect to www
1. Make sure you have a working production environment that is easy to restart if something goes wrong
