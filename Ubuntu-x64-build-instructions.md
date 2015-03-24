### Ubuntu 64-bit 14.04 build instructions

```
sudo apt-get update
sudo apt-get install lib32stdc++6
sudo apt-get install lib32z1
```

Install Oracle JDK7

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java7-installer
```

Set your JAVA_HOME and add JAVA_HOME to your executable path:

```
export JAVA_HOME=/usr/lib/jvm/java-7-oracle/
export PATH=$PATH:$JAVA_HOME/bin
```

Now you're ready to clone and build the system.

```
git clone git@github.com:mozilla/MozStumbler.git
cd MozStumbler
make clean; make test
```

It's important that you run either `make clean` or `make debug`.  We use an Android deployer to setup your Android SDK for you, but you need to run `make clean` or `make debug` to get that to run the first time.