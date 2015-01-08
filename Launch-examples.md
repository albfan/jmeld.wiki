Welcome to the jmeld wiki!

If you find snapshots from readme interesting, just try it issuing:
    
    $ git clone <repo>
    $ cd <repo>

Decompress a test git repo

    $ cd src/test/resources/vcs
    $ unzip git.zip            


    $ cd ../../../../

Define JAVA_HOME to jdk7

    $ mvn clean install        
    $ mvnexec -CBDPaqf Vcs     

-C -B -D stands for no-clean, no-build, no-dependencies, see [mvnexec](albfan/mvnexec)

That will lauch org.jmeld.VcsComparison. It has a main method who expect to locate `src/test/resources/vcs/git` repo

![VcsComparison](https://raw.githubusercontent.com/albfan/jmeld/master/res/jmeld-vcsdiff.png)