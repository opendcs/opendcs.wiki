Here are some settings that were useful in running OpenDCS in the debugger inside IntelliJ.

Currently Java 1.8 is used

```cmd
cd \project
git clone https://github.com/opendcs/opendcs.git
cd opendcs
ant jar

Open the opendcs/README.md file
 -Under General Development section
    -run the ant test at the command prompt
```

File->Project Structure->SDKs   =   C:\Programs\Java\jdk1.8.0

![image](https://github.com/opendcs/opendcs/assets/4818531/fae1f19f-e238-4fb9-b890-315aad74a526)
Set ivy dependencies (You need a successful build before paths under .\opendcds\build\ivy are valid)
To set that click (+)  Add Jars or Directories.  Select directories as shown.

![image](https://github.com/opendcs/opendcs/assets/4818531/42c031d3-29db-4805-b749-ffdb03336fd2)



Using program arguments copied from opendcs\bin\decj.bat

```
-DDCSTOOL_HOME=C:\bin\OPENDCS-7.0.8 -DDECODES_INSTALL_DIR=C:\bin\OPENDCS-7.0.8 -DDCSTOOL_USERDIR=C:\bin\OPENDCS-7.0.8 
```
![image](https://github.com/opendcs/opendcs/assets/4818531/1dbe01b6-defd-4637-becb-628b49cfb18e)


In the window (View -> Tool Windows->Ant)  Right click 'OPENDCS Toolkit' then select properties, then Execution.  The Ant version with IntelliJ was not new enough.  Using version 1.10.14. (Minimum Ant version is 1.10.12 to support a parameter for test reporting.)

![image](https://github.com/opendcs/opendcs/assets/4818531/5a168450-5790-4991-b2ed-06b8d89bbe12)


