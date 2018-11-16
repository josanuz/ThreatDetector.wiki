We are using Couchdb for storing Thread data on Ubuntu 16.04 Xenial. 


<img src="http://couchdb.apache.org/image/couch@2x.png" alt="drawing" style="width:100px; height:100px;"/>

***

# Windows 10

Follow this [link](http://docs.couchdb.org/en/stable/install/windows.html) for instructions of couch installation on a computer running Windows 10

# Ubuntu 16.04

## Install and configure LAMP Server 

Install tasksel

``` bash
 $ sudo apt-get update
 $ sudo apt-get install tasksel
```

Then after a correct installation install LAMP  (Linux Apache Mysql and PHP) packages easily using Tasksel tool

``` bash 
   $ sudo tasksel 
```

The following image will pop up in your terminal: 


![Taskel](http://1.bp.blogspot.com/_rXsrBwhm5So/S_0UvwfyGLI/AAAAAAAAAHM/wh4BOL8POos/s1600/tasksel+screenshot.png)

Then select Lamp Sever. Remember to configure MySQL with your credentials

After installing Lamp Server, check Apache is running using the following command 

```bash 
 $ sudo service apache2 status

```

## Install and configure Apache CouchDB


Add the official repository of CouchDB itself for easy installation through the package manager with the following command:


```bash 
$ sudo echo "deb https://apache.bintray.com/couchdb-deb xenial main" \ | sudo tee -a /etc/apt/sources.list
```

Remember Xenial is the official name for Ubuntu 16.04

Add keys with the folowing command 

```bash
$ curl -L https://couchdb.apache.org/repo/bintray-pubkey.asc \ | sudo apt-key add -
```

Then install Couchdb using apt


```bash 
$ sudo apt-get install couchdb
```


The following image will popup
![CouchDbPop1](https://www.hugeserver.com/kb/wp-content/uploads/2018/02/couchdbprmpt1.png)

### Stand Alone

Bind your address, this allows to be access by any network 
![ImagePop up 2](https://www.hugeserver.com/kb/wp-content/uploads/2018/02/coudbprmpt2.png)

Then add a new password for you admin user









