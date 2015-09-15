So you made a simple Dockerfile that adds your project's files to a container's FS, installs for example Node and runs your app by exposing some ports? Great! 

If your project needed to copy some files from the container to the host, it was an easy task by using "docker cp". But what happens if you want to have a real two way live sync between app files and a host folder? You could rebuild the container image and re-run it. It could be done but takes some time. Of course you can also use "managed volumes" or even a "host directory volume" to solve this. 

Until now we could use "docker cp" to only copy files from a container out to the host, but with Docker 1.8 it now works the other way around as well: 

docker cp foo.txt mycontainer/foo.txt

Let's see what we can hack with this new feature.
