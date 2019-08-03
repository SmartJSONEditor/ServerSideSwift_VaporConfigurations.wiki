# Instal

Copy link of development build or release from swift.org https://swift.org/download/#snapshots

Ubuntu terminal (root cd ~)

```
wget https://swift.org/builds/swift-5.1-branch/ubuntu1804/swift-5.1-DEVELOPMENT-SNAPSHOT-2019-07-25-a/swift-5.1-DEVELOPMENT-SNAPSHOT-2019-07-25-a-ubuntu18.04.tar.gz
```

Extract the tar archive

```
tar xzf swift-5.1-DEVELOPMENT-SNAPSHOT-2019-07-25-a-ubuntu18.04.tar.gz
```

Move into the folder where (usr) folder is located

```
cd swift-5.1-DEVELOPMENT-SNAPSHOT-2019-07-25-a-ubuntu18.04/
```

Remove previously installed swift files from /usr/share/swift/usr

```
sudo rm -r /usr/share/swift/usr
```

Move the usr folder into /usr/share/swift/

```
mv usr /usr/share/swift/
```

Update config files to point to new version

```
echo "export PATH=/usr/share/swift/usr/bin:$PATH" >> ~/.bashrc
```

Restart

```
source  ~/.bashrc
```

Check swift version

```
swift --version
```
