### windows

#### scoop

```console
$ scoop bucket add java
$ scoop install openjdk@17
```
see https://github.com/ScoopInstaller/Java/wiki

#### choco

```
$ choco install openjdk --version=17.0
```

### macos

#### brew

```console
$ brew install openjdk@17
$ ln -sfn $(brew --prefix openjdk@17)/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk
$ export JAVA_HOME=$(/usr/libexec/java_home -v 17)
$ export PATH=$JAVA_HOME/bin:$PATH
```

see https://formulae.brew.sh/formula/openjdk

### linux

#### apt

```console
$ sudo apt install openjdk-17-jdk
```

