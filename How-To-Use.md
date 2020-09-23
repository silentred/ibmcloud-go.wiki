# Working branch
```
git clone https://github.com/silentred/ibmcloud-go.git
git checkout dev
cd ibmcloud-go
```

# Steps to push
```
rm -rf binary-example

cd static
bash install.sh
rm install.sh
cd ..

ibmcloud target --cf
ibmcloud cf push
```

# After app is running

- Open the app in IBM CloudFoundry
- Runtime tab
- SSH tab
```
cd bin/static
vi config.json # write your own config to this file
./v2ray -c config.json &
disown %1
```

