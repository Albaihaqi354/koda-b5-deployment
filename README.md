# Mini task: File Permission & Ownership Practice

### Add Group
``` shell 
    sudo addgroup devteam
```

### Add Users and Create user
``` shell
    sudo adduser koda
    sudo adduser dako
```

### Create Directori /srv/projectX
``` shell
    sudo mkdir srv
    sudo mkdir projectx
```

### Add User To Group devteam
``` shell
    sudo usermod -aG devteam koda
    sudo usermod -aG devteam dako
```

### Make koda the owner devteam
```shell
    sudo chown koda:devteam /srv/projectX
```

### Restricting access
```shell
     sudo chmod 750 /srv/projectX
``` 

### login koda
```shell
    su koda
```

### Enter folder /srv/projectX
```shell
    koda@Gracias:/$ cd srv
    koda@Gracias:/srv$ cd projectX
    koda@Gracias:/srv/projectX$
```

### Create struktur folder
```shell
    touch README.md
    mkdir src
    mkdir data
    touch src/app.sh
    touch data/input.txt
```

### Fixing permission app.sh
```shell
    chmod ug+x,o-x src/app.sh
```

### Protecting sensitive data
```shell
    chmod 600 data/input.txt
```

### Allow group colaboration all member devteam
```shell
    chmod -R g+rwx src
```

### Change owner ship
```shell
    sudo chown -R koda:devteam /srv/projectX
```

### Cannot be delete by user outside devteam
```shell
    sudo chmod 1770 /srv/projectX
```

### Make README read only
```shell
    sudo chmod 644 /srv/projectX/README.md
```

### Resignation and project handover
```shell
    sudo chown -R dako:devteam /srv/projectX
```