Create a *~/.ssh/config* file and set its permissions:

```bash
$ touch ~/.ssh/config
$ sudo chmod 400 ~/.ssh/config
```

Add these entries to the file:

```
Host camera-gear camera-gear.local
  HostName camera-gear.local
  User pi
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null

Host lidar-gear-right lidar-gear-right.local
  HostName lidar-gear-right.local
  User pi
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null

Host lidar-gear-left lidar-gear-left.local
  HostName lidar-gear-left.local
  User pi
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null

Host lcd1 lcd1.local
  HostName lidar-gear-left.local
  User pi
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null

Host mqtt-turtle mqtt-turtle.local
  HostName mqtt-turtle.local
  User pi
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null
```