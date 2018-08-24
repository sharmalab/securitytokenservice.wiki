### Download the [latest version](https://github.com/sharmalab/securitytokenservice/releases/download/pre-release-january-10-2014/rakshak-dist-1.0.8-201401131602-min.tar.gz) of Rakshak from the downloads page.

### Unzip the contents of tar.gz 

``` theme:
$ cd $RAKSHAK_HOME
$ tar -xvf <<rakshak_binary_dist>>.tar.gz $RAKSHAK_HOME
```

### Configure server port (optional)

Edit the <span
style="color: rgb(0,0,255);">`org.osgi.service.http.port`</span>
property to change the server port
in `$RAKSHAK_HOME/bin/configuration/config.ini` file

``` theme:
osgi.bundles=com.google.gson_2.1.0.v201203072145.jar@start,org.eclipse.equinox.console_1.0.100.v20121001-124408.jar@start,org.apache.felix.gogo.shell_0.10.0.v201211091412.jar@start,org.apache.felix.gogo.runtime_0.10.0.v201209301036.jar@start,org.apache.felix.gogo.command_0.10.0.v201209301215.jar@start,org.apache.felix.configadmin-1.6.0.jar@start,log4j.osgi-1.2.15-SNAPSHOT.jar@start,org.apache.felix.eventadmin-1.3.2.jar@start,org.apache.felix.fileinstall-3.2.6.jar@start
felix.fileinstall.dir=../bundles/third-party,../bundles/system,../bundles/pickup
eclipse.ignoreApp=true
org.osgi.service.http.port=8081
org.osgi.framework.bootdelegation=sun.*,com.sun.*,javax.*,org.w3c.*,org.xml.*,sunw.*
```

### Start Rakshak

``` theme:
$ cd $RAKSHAK_HOME/bin
$ ./startup.sh
```

 

### Stop Rakshak

``` theme:
$ cd $RAKSHAK_HOME/bin
$ ./shutdown.sh
```

 

### Verify Installation

Open a web-browser and go to the following URL : <span
class="nolink"><a href="http://localhost:8081/rakshak/administration/home" class="uri external-link">http://localhost:8081/rakshak/administration/home</a></span>

<span class="nolink">You should see a login page :</span>

<span class="nolink"><span
class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="https://user-images.githubusercontent.com/225631/44597060-6ec5e580-a79c-11e8-80e7-46f601c3b33a.png" width="500" /></span>  
</span>

<span class="nolink">Login using the default admin credentials : <span
style="color: rgb(0,0,255);">`admin/password`</span></span>
