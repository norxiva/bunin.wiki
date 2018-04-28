## volumes is too big

    docker volume rm $(docker volume ls -qf dangling=true)

or

    docker volume ls -qf dangling=true | xargs -r docker volume rm


## Reference

http://www.docker.org.cn/page/resources.html