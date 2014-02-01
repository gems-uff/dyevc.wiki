Dye over Version Control (DyeVC) is an analogy to the usage of dye over cells to visualize the mitosis process. This way, we aim at visualizing how clones of Distributed Version Control Systems (DVCS) evolve and at supporting users on controlling this evolution.

DyeVC is a non-obtrusive application that monitors Git repositories in order to keep the user informed about what is going on around repositories that are related (i.e. connected or not) to the repositories that are locally registered in the application.

##Running DyeVC
DyeVC does not need to be formally installed. As it uses [Java Web Start technology](http://docs.oracle.com/javase/6/docs/technotes/guides/javaws/), all you have to do is point your browser to [this link](http://www.ic.uff.br/~ccesario/DyeVC/DyeVC.jnlp) and the application will automatically download and execute, creating a shortcut in your computer to ease future access.

###Pre-requisites
You must have java 1.7 or above in order to run the application. If you have a previous version of java installed, the application will automatically download a newer version of java and will install it onto your machine. There is no need to have a Git client installed, as DyeVC uses java libraries to connect directly to Git repositories.

Even if you have Java already installed, sometimes a Java update can break the association between the jnlp extension and Java Web Start (that runs under the `javaws` binary). If you access the application link and your machine tries to download the DyeVC.jnlp file instead of running it, you will have to associate the extension again, which must be done according to your operating system. The following list points to some links you can use to find out how to do it:

* [Firefox running on Linux](https://support.mozilla.org/pt-BR/questions/787983)
* [Windows](http://faq.mydocsonline.com/518/desktop-app-wont-launch-in-windows-7/)
* [Mac OS](http://support.apple.com/kb/ts2828)

If your specific combination of browser / operating system is not listed above, the chances are that the configuration will be already done when installing java.

###Security Settings
DyeVC does not run inside java sandbox, because it needs access to local file system in order to read the local Git repositories and to write work clones. The work clones are written under the `.dyevc` folder, stored in the user's home directory. DyeVC does not make any kind of changes to the user's clones. To have this write access, the application is sealed and all classes are signed with a certificate. As this is an experimental work, a self-signed certificate is used.

Beginning with Java 1.7.51, Oracle established a new security policy to prohibit by default the execution of  applications that use a self-signed certificate. Thus, if your java version is 1.7.51 or above, DyeVC execution will be blocked with the message "_The application execution was blocked by security settings_".

If this happens, all you have to do is to follow the procedure at [this site](http://www.java.com/en/download/faq/exception_sitelist.xml). You must include `http://www.ic.uff.br` in the **Exception Site List**. After this, DyeVC will run normally.

Notice that this configuration must be done in the Java Control Panel associated with the java plugin used by your browser, and not the jdk. It is possible that you have Java installed on different paths on your machine. Check the correct path to configure the plugin properly.