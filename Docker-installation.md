* make sure you have Docker installed
   - Linux (ubuntu) - https://docs.docker.com/install/linux/docker-ce/ubuntu/
   - Windows        - https://docs.docker.com/docker-for-windows/install/
   - Mac            - https://docs.docker.com/docker-for-mac/install/


* make sure "docker-compose" is installed
   - run "sudo docker-compose -h" and make sure its outputting docker-compose help information


* python dependencies for ops CLI tools also have to be installed.



* AWS S3 buckets (default values, can be changed via config). These buckets should also be enabled for public static-file serving.
   - gf--img
   - gf--discovered--img
   - gf--uploaded--img


* Run local cluster:
   - "sudo python cli__build.py -run=start_cluster_local -docker_sudo"