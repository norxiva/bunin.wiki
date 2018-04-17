## volumes is too big

    docker volume rm $(docker volume ls -qf dangling=true)

or

    docker volume ls -qf dangling=true | xargs -r docker volume rm