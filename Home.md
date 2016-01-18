Welcome to the ac-wiki wiki!

Whether you need to read up on the latest flim-flam or shimblongle, here's the place to do it. 

Currently, our infra is basically mapped out as

CI
----
git(hub) -> Circle CI -> (TESTING) -> docker container

CD
---
artifact (tar.gz?) -> docker run (artifact) -> digital ocean docker machine