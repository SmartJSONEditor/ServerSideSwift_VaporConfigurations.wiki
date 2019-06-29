# Installing Swift 

## Install necessary dependencies

**Ubuntu Terminal**

`wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | sudo apt-key add -`

`sudo apt-get update`

`sudo apt-add-repository "deb http://apt.llvm.org/bionic/ llvm-toolchain-bionic-6.0 main"`

`sudo apt-get install -y clang-6.0 lld-6.0`

`sudo apt-get install libcurl3 libpython2.7 libpython2.7-dev`

`wget https://swift.org/builds/swift-4.2.1-release/ubuntu1804/swift-4.2.1-RELEASE/swift-4.2.1-RELEASE-ubuntu18.04.tar.gz`

`tar xzf swift-4.2.1-RELEASE-ubuntu18.04.tar.gz`

`echo "export PATH=/usr/share/swift/usr/bin:$PATH" >> ~/.bashrc`

`source  ~/.bashrc`

## Test Swift

**Ubuntu Terminal**

`swift --help`

`swift -v`

To exit swift console type **Control+d**

## Install cURL

**Ubuntu Terminal**

`sudo apt install curl`



