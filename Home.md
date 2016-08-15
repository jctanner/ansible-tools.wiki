## Docker
https://developer.fedoraproject.org/tools/docker/docker-installation.html
```
$ sudo groupadd docker && sudo gpasswd -a ${USER} docker && sudo systemctl restart docker
$ newgrp docker
```

## Ansible Integration Tests
TARGET=fedora23 MAKE_TARGET=destructive TEST_FLAGS='-vvvv -t test_git' test/utils/run_tests.sh