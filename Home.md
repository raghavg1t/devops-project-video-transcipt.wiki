Welcome to the devops-project-video-transcipt wiki!

https://www.youtube.com/watch?v=q4g7KJdFSn0

Search in video
0:01
hello welcome to today's tutorial today we're going to cover a complete devops pipeline this is a full Hands-On
0:08
tutorial everything will be live it's designed for beginners so we'll walk through all the stages that are required
0:14
to build a complete uh devops pipeline this includes building the artifacts creating a
0:21
container pushing the container doing some Security checks and uh with that said let's actually walk through what it
0:26
is we'll be doing so the pipeline that we're building today is once a developer pushes the code into an SCM in our case we're going
0:34
to be using GitHub we'll push the code into an application Repository
0:39
Jenkins will then be notified that there's been a new application update
0:44
Jenkins will then build and test the application in our case we're using a Java application so we'll use Maven to
0:52
build the application to perform some tests once the application has completed building we'll analyze that application
0:59
using a static code analysis tool called sonar Cube this will help us identify any potential code code smells security
1:06
issues and help the developers remediate any potential problems before code is
1:12
pushed into production if everything is successful we'll build and push a Docker image into our Docker
1:20
Hub registry at the same time we'll also scan the docker image with trivi
1:26
using a SCA or a static analysis this will identify any additional
1:32
vulnerabilities that may reside within the container so this is another Security check before the image gets
1:38
pushed into our production kubernetes cluster we'll then update a set of manifest
1:44
files these manifest files will reside in a separate Repository in our case it's going to be a devops
1:51
repository it'll contain a deployment manifest as well as a service manifest and we'll update these with each
1:58
successful pipeline build to have the latest version of the tag
2:03
once the tag has been updated Argo CD which is a continuous delivery or
2:08
continuous deployment application will be monitoring that repository for any
2:13
changes as soon as a new tag is detected it'll deploy the latest version of the tag into our kubernetes cluster
2:21
we'll then send a slack notification if the deployment and build is successful we'll also send a notification if there
2:28
are any problems during the build steps along the way we'll do this using a declarative
2:35
pipeline in Jenkins so we'll walk through each of the stages and I'll explain in as much detail as possible
2:42
to keep you informed so please fuel up this is a live
2:48
real-time tutorial which means that it is going to take some time I do encourage you to watch the entire
2:54
video because we'll get into some of the specifics we'll address some questions that may potentially come up on interviews for folks that are
3:00
potentially looking to get into a devops role so with that said let's jump right
3:07
into the Hands-On portion of this
3:12
okay so the first thing that we need to do is we need to set up Jenkins in my case I'm using individual virtual
3:19
machines but you can install this all on a single node or a single virtual machine but to simulate as close to
3:25
production as possible I'm going to go ahead and use individual virtual machines I've also gone ahead and
3:31
created DNS entries for each one of the IP addresses so that we can use reverse
3:37
proxies as well as TLS certificates again to simulate as close to production
3:42
as possible so the first thing that we need to do is we need to sign into our first virtual machine where the Jenkins UI will reside
3:50
and then become root so in my case that is running on this
3:56
particular IP address and then we're going to become root the next thing that we need to do is we
4:01
need to make sure that we have updated our packages and then install Java and we can just copy and paste
4:08
these commands directly from the documentation and I'll leave the documentation uh Link in the video description below
4:15
so let's update our packages let's go ahead and install Java again you here you can use openjdk I've chosen
4:22
to use adopt-ins Tamarin version 17. um and you can copy and paste these
4:28
commands or please feel free to use open jdk if that's something that you prefer so let's copy that command
4:35
paste that here and then we'll go ahead and update and install
4:41
Java so as you can see I've already installed this in the past so it doesn't need to
4:46
upgrade since it's already running the latest version next what we need to do is we need to install Jenkins so to do this we're
4:53
going to use the official repository from Jenkins directly and we'll install the latest LTS of the long-term support
5:00
version of Jenkins so to do that let's go ahead and configure our Repository
5:06
so we can copy these commands here
5:16
and then we'll want to add our
5:22
actual packages here so let's go ahead and copy this
5:34
okay once we've done that we'll want to update just to make sure that we can fetch the latest versions
5:40
and then we can go ahead and install Jenkins now this may take a a moment or two
5:48
um but I'm going to leave this recording going because as I promised it's going to be a live unedited version of a tutorial just to
5:55
give you a real world sense of how the insulation goes as well as a complete devops
6:02
pipeline uh if you're enjoying this video um I'll take this opportunity to ask if you could please give it a thumbs up a
6:10
subscription is greatly appreciated um it also helps the YouTube algorithm
6:16
so it looks like Jenkins is almost completed here and if we go back to the documentation and we look at the next
6:22
steps we'll need to start Jenkins and then we'll need to go ahead and do some
6:28
configuration so let's see if Jenkins has now finished installing which it has
6:33
so let's start it and we can take a look at the startup to see if it's uh finished starting up by looking at the
6:40
status so let's look at the status of Jenkins and we can indeed see here that it is
6:45
active and running so now that's uh completed we can access
6:51
our Jenkins user interface using the IP address by default Jenkins runs on Port 8080. now keep in mind we haven't done
6:58
any reverse proxy configuration yet so we do need to access this via our IP address
7:05
so if we were to go to http 192
7:10
68 and it's running on 10 port 8080.
7:15
we'll see that we can now see Jenkins now the initial password is stored on the file system and we could we can
7:21
retrieve it by taking a look at this file here so let's copy this
7:28
and cap that file so this will be our initial password
7:35
so let's add our initial password and then we're just going to go ahead and install the suggested plugins
7:42
this may take a few moments to get installed so what we can do in the
7:49
meantime is we can proceed with the documentation to start installing nginx and setting up our reverse proxy so we
7:57
can access Jenkins through a domain name so if we go back over to our documentation
8:03
we can see here that we have a a guide that's specifically designed to
8:09
help install the reverse proxy so here what we need to do is we need to install nginx
8:16
so let's go back to our terminal window and install nginx
8:23
once nginx is installed we'll be able to access our
8:31
uh our server on the IP address and we can see that it is running
8:37
so here we actually accessed our Jenkins application directly on port 8080 but
8:43
now what we can do is we can actually just hit the IP address and we'll see that we get the welcome to
8:49
nginx so next we need to go ahead and configure our
8:56
nginx to point to Jenkins through a reverse proxy
9:02
so to do that we need to create a configuration file so let's
9:08
copy this let's create the configuration file and I've already gone ahead and created a
9:15
a sample config file just remember to change your domain name in my case I'm using my domain name that I've already
9:22
created a DNS record for so let's copy that and paste that in here
9:29
we'll then want to test to make sure that the configuration is correct but before we do that we need to enable it
9:35
and we can do that by creating a symbolic link for the configuration file into our sites enabled
9:42
so let's first do that and then let's test to make sure that there's no typos in the configuration
9:51
and everything looks good so the next thing we need to do is we need to restart Jenkins
9:56
perfect so what this now means is if we go back into our browser window we
10:02
should be able to access the server using the domain name so if we go to
10:09
jenkins.dev.dman.cloud and by default it does try to redirect it to https so
10:15
let's make sure that we we change that to http and we can see that it is indeed bringing us to our
10:22
Jenkins installation as expected so we're going to ignore this just for a second because we're we want to complete
10:27
our setup so if we head back over to the window where we had originally kicked off our
10:33
plug-in installation we can see the plugins have finished installing and it's now asking us to create our first
10:39
admin user so let's go ahead and create an admin user and be sure to set a secure password
10:45
because we are going to be exposing this to the Internet so we want to make sure that the password is not easy to guess
10:54
and then we'll give it a email address and then we can save and continue so
11:01
since we have already created a domain name that's mapped to our Jenkins
11:07
we can change this by default it's going to use what we had access this with originally but in our case we know
11:14
that we're going to be using a domain name and we're also going to be using the certificate so let's just get a head
11:20
start on that and we can configure this to use https and we know that it's going to be using
11:25
the domain name of Jenkins in our case jenkins.dev.dman
11:31
a cloud remember to include the trailing slash
11:36
so let's save and finish so we can now hit start using Jenkins
11:42
but before we move any further let's go ahead and add a certificate to secure our installation so what I'll do is I'll
11:49
close out these two windows and then we'll head back into the documentation
11:55
and there's a tutorial here which uh
12:01
shows you how to configure Jenkins with TLS now a lot of this work we've done by installing nginx uh previously so we can
12:09
skip down to the section here where we need to install certbot so let's copy that
12:15
let's install startbot and then we can skip the rest of this
12:21
section because we've just confirmed that nginx has been set up since we just did it a moment ago and then we just need to go ahead and
12:27
create a certificate so you can use this command again just make sure you use the domain name that you're using in your
12:34
setup so let's copy that and then we will need to provide our
12:41
email address and then accept the terms of services we
12:47
can say no to sharing our information and then this will now go ahead and
12:53
request and install our certificate into nginx
12:58
this usually only takes about 10 to 15 seconds depends on how busy the
13:03
uh the servers are so we can see that it's already facial certificate it's deployed it and everything is now
13:10
running so if we go back to our browser we can now or we should be able to hit
13:17
our Jenkins installation on our secure URL
13:22
and we can indeed so you can see that we've now got the the security lock or the padlock here and we have a valid
13:30
certificate so let's sign in
13:37
and the next thing that we need to do is we need to configure a agent for us to execute our jobs on it's best practice
13:44
to not run any jobs on the machine that's running the user interface now
13:50
there's lots of different ways that you can do this you can have a dedicated virtual machine that runs jobs you can use Docker this
13:59
can also be installed inside of kubernetes for the sake of this tutorial we're going to actually use a separate
14:04
virtual machine that'll act as the agent node and we'll configure that using SSH
14:11
so if we head back into our documentation we have a tutorial here that shows us
14:16
how to add an SSH based agent into Jenkins so what we need to do is we need to sign
14:23
into our agent machine and run these steps so let's go back to our terminal
14:29
we will exit out of the Jenkins UI and then we will now sign into a another
14:36
virtual machine that I've created that's going to act as our agent so we can see that we are now signed
14:43
into this second machine so let's go ahead and become root
14:48
and just like before we want to make sure that we've got the latest versions of the packages that are installed so we
14:54
can run a quick update followed by an upgrade and then we want to run our agent as a
15:02
specific user we don't want to run it as root so let's create a user in our case we'll use the user Jenkins
15:09
so let's add a user Jenkins set a secure password now remember this
15:14
password because you will need to use this in the future and we'll call this the Jenkins agent
15:23
and then we'll want to make sure that we Grant pseudo privileges to the user that we've just created and we can do that by
15:30
copying this command the next thing that we need to do is we need to install Java on this machine as
15:37
well so just like before I've got the installation instructions here this
15:43
tutorial talks about Java 11 but we'll change that to use Java 17 but the steps
15:49
are the same so let's just copy the adoptium repository and add that and
15:54
again we are missing wget here so let's install oops
16:00
wget on this machine and then now we can add the repository
16:06
and in this case what we're going to do is we'll update but we will install version 17.
16:21
and once that's installed uh since we're going to be building and pushing Docker containers we'll want to make sure that
16:27
we have Docker installed on this machine as well so I do have instructions here uh these instructions
16:33
are actually for Ubuntu Linux so what we'll do is let's just head over to docker's official webpage and copy the
16:41
commands to install Docker on Debian 11. so let's just search for
16:48
this and we get presented with the steps that we need to run here so let's go through and
16:57
copy these blocks of code
17:03
foreign I'm not getting into the specifics of the installation of the tools here
17:08
because we want to focus on building that pipeline
17:15
and then let's update and then finally we can install docker
17:25
now once this is installed we do want to make sure that we give privileges to the Jenkins user and the way to do that is
17:32
to make sure that we add the Jenkins user to the docker group if we scroll down to the bottom of this
17:38
page there's some post installation steps so here what we can do is create a a
17:46
group called Docker and in our case this has already been created so if I run this it'll say already exists
17:52
and then we want to add the Jenkins user here
17:59
into the the docker group and then we can run a new group Docker
18:06
as the user Jenkins so right now we're we're signed in as root so let's go
18:11
ahead and become Jenkins and then we can run Docker run hello
18:18
world just to make sure that we're able to successfully run Docker and we can
18:24
perfect so now that we have Docker installed let's head back to our documentation
18:32
we've already added the the non-root user here so the next thing to do is we need to connect our two virtual machines
18:41
to communicate via a remote SSH ssh agent so here what we need to do is from the
18:49
Jenkins UI we need to sign in to our Jenkins agent
18:55
so again the UI is the first in the first virtual machine that we set up that's the one
19:01
that has the user interface and the agent is where we'll be executing our jobs
19:06
so let's clean up our screens here a little bit just to make it easier and I'm going to open up two terminals
19:13
so on the left hand side I am going to sign into our Jenkins
19:20
UI and then from here we want to connect as
19:25
the user Jenkins to our agent host and this is also that we can get the SSH Keys set up correctly
19:32
there's lots of different ways that this can be accomplished this is just the easiest way that I found uh that works
19:39
so let's sign into our machine here
19:47
and we've signed in as Jenkins so the next thing we need to do is we need to create some SSH key pairs
19:53
so let's copy this command and let's get those key pairs set up we're not going to use a passphrase
20:01
and we're going to change the permissions just to make them a little bit more secure
20:09
okay and it looks like that we may have a typo here but that is okay
20:16
that's not a uh not a big deal we just missed the
20:23
the dot Pub here so we can
20:41
foreign
20:46
not quite sure what happened there anyway so the next thing that we need to do is we need to
20:53
take a copy of our private key so let's cut the private key
21:02
I will need to keep keep note of this now the other thing that I want to do is just to make sure that the SSH doesn't
21:09
keep prompting us for uh assign it on the first time let's go
21:15
into our Jenkins agent which is the one that will be connecting to
21:22
the UI for it to run its jobs so I know we're already signed in here so what we
21:27
can do is from this machine Let's SSH as the user Jenkins but this time we're going to go back into the
21:36
user interface virtual machine
21:42
so let's go ahead and sign it in here so this just ensures that we've
21:48
gone ahead and created the note host and I didn't set the uh
21:54
a password yet so we can go ahead and sign into this machine
21:59
and let's create a password for Jenkins
22:05
and we need to do that as root
22:11
so now that we've done that we can log into that machine okay perfect
22:18
okay so the next thing that we need to do is let's head back over into our
22:24
Jenkins UI and we're going to manage Jenkins
22:32
and we're going to manage nodes and clouds and the first thing that we'll do is we'll disable any executors from running
22:40
on our user interface so let's click on configure under this guy
22:48
and make it zero and then if we head back up to nodes
22:55
add a new node and then let's give it a name so let's call this Jenkins
23:01
agent we'll make this a permanent agent
23:06
and then the description is optional will allow two concurrent executors to run at the same time and here we need to
23:13
specify the remote root directory so we want this to be home
23:19
Jenkins we'll assign this a label of Jenkins
23:25
agent and again keep in mind what you use here because we'll use this in our pipeline uh upcoming here in just a
23:33
little bit we're going to use this node as much as possible and we're going to actually connect via SSH
23:40
so here we need to specify the agent's IP address so again pick the IP address
23:46
that matches what you have set up in our case it is running on Dot 11.
23:52
and we don't have any credentials so here's where we need to add that private key so let's click on ADD Jenkins
24:00
and then we're going to choose SSH username with private key and then we're going to call this
24:07
our Jenkins agent key we'll give it the same description
24:13
the username is Jenkins and then we're going to enter that
24:20
private key directly so what we need to do is go back over
24:25
and we need to copy this entire block that we had catted earlier so let's copy
24:32
this and let's paste that in here
24:37
there's no passphrase so we can add now it's important to make sure you go
24:42
back and actually select the key here and everything else we can leave as
24:49
default so let's go ahead and hit save and now this agent should be connected
24:56
so let's go into the agent and look at the log
25:01
and it looks like no known host was found okay so this is what what
25:09
we were describing earlier so we can see here that on our Jenkins UI there's no known host file so if we copy
25:18
this and this is good this is why I wanted to do it live so we can troubleshoot some of these issues so let's copy that
25:26
let's go into our Jenkins UI and change into
25:31
that directory so we can see here if we look at the logs it's looking for a DOT SSH known
25:38
hosts and it doesn't exist and the easiest way to create this is just to Simply SSH
25:45
from here as the user Jenkins into our agent node
25:53
so let's do that and this will create the the known host
26:01
file for us so now we can exit back out to our UI and if we take it out take a look at the listings we now see a DOT
26:09
SSH and we can see this known hosts has been created
26:14
so if we go back into our UI what we can do is we can just hit configure
26:21
and then hit save and relaunch agent
26:31
so this should now allow us to connect okay let's see it looks like there's another failure
26:38
so the SSH key does not match the known host
26:44
the SSH key exchange was not finished
26:52
now let's troubleshoot why this might be happening so just give me a moment here while I
27:01
think why this might be happening
27:08
so let's go back over here again let's make sure that that known host
27:15
is in here let's go into our agent machine
27:22
and actually before we do that let's just make sure we didn't miss a step in our documentation so
27:30
uh so what we did we forgot this step this is a very important step so
27:37
we need to make sure that we add the public SSH key to the list of authorized
27:42
hosts on that agent machine so what we need to do is we need to cat
27:47
the the public key and add it to our authorized hosts
27:52
so let's copy this and let's go back into our agent host which is here on the
27:58
right hand side then we can head into our SSH directory
28:04
and then here we need to run this command
28:09
so now we can go back take a look at our nodes
28:16
let's go into our agent and launch that agent again
28:21
okay so now we can see that we've successfully connected and and come online
28:26
again these are the types of things that will come up uh nothing will be perfect as you go through your devops journey so
28:33
it's good to be able to do some troubleshooting so we've already identified one area where you could
28:39
potentially run into issues which is um making sure that the agent and the user interface for Jenkins can communicate
28:45
okay so now that we've got that out of the way and we know that we can
28:52
um connect our agent let's do a very quick test let's just make sure that we can execute a job so let's just call
28:59
this test we'll create a pipeline job and what we'll do here is we'll just use
29:05
a a hello world that's built into Jenkins
29:10
here and since we've disabled any executors on the UI and we've got this
29:15
set to agent any this should now run on our agent node so let's just go ahead
29:21
and Save build now
29:27
and we can see that it has successfully built perfect so we now know that we can run our jobs on our agent node so we can
29:33
go ahead and clean this now up so let's delete this
29:40
okay so the next thing that we need to do is we need to make sure that we configure our
29:49
Pipeline with a complete devops pipeline so let's go ahead and do that so what
29:56
I've done is I've created an application that you can use I'll make the the repos
30:03
public after this demonstration but just to uh to show you how to use the the
30:08
credentials against private repos it's private for right now and the application is just a simple
30:14
Java application that uh launches a a very basic web page so
30:20
if we go back into our terminal we can clean up these windows here
30:28
and then let's just go back to our our local machine and I've got
30:37
a project created here and you can clone this so it's called complete end-to-end pipeline production
30:44
this is on uh my git repo here and I'll make these links all available
30:50
so I've already gone ahead and cloned this uh there's no Jenkins uh or or pipelines that have been configured but
30:57
just to show you what this does let's very quickly just run a a build of this job so if we do a
31:05
a clean install
31:10
and then we'll run the application from our local
31:15
machine which of course is not our ultimate goal our ultimate goal is to create this
31:21
um into a Docker container and publish it into kubernetes but let's take a look at what it is we're doing here
31:28
so we've built it and then by default uh spring boot will
31:34
launch its application on localhost port 8080 so let's go back and take a look at
31:42
what the application is so here we can see this is just a an each other page that talks about the end-to-end devops
31:49
pipeline perfect so we know the application itself works so now let's head back into
31:55
our local machine
32:03
and here uh what we can do is we can start building out that Jenkins file
32:08
so let's go ahead and create a Jenkins file
32:13
I'm going to be using visual studio code uh it's my editor of choice again you
32:18
can use anything that you're comfortable with that could be Sublime maybe you're used to just using VI in my case I'm
32:24
used to using visual studio so let's open up this project from its current working directory
32:31
and then what we'll do is we'll create a new file at the root and we'll call it
32:36
Jenkins file so let's create a new file we'll call it
32:41
Jenkins file and then here what we need to do is we
32:48
need to first set up our initial pipeline so if we start with typing pipeline I
32:57
have a plugin installed that goes ahead and just creates a skeleton but we'll walk through each one of these so we'll
33:02
remove some of these sections because we'll build them out as we go through the project so we're going to eliminate this this post section to start with
33:10
and then we'll remove some of the post sections that exist in the first stage here so let's
33:15
go ahead and remove that and then what we need to now do is first
33:21
set our agent so if you remember I told you to remember the label that was assigned to that agent in our case we
33:27
had called it Jenkins agent this needs to match the name of the label that you
33:33
had created when we had set up Jenkins earlier so the first thing that we need to do is
33:39
we actually need to install a few tools since our application is using
33:45
um is rather based on Java and we're going to build it using Maven we need to install the
33:52
Jabba and maven tools for it to to be able to build so
33:59
let's save this file for a second and head back over into our
34:04
Jenkins UI so from here what we need to do is we need to install a couple of plugins so
34:12
let's head into manage Jenkins under manage plugins
34:17
we want to search for maven
34:22
and then here you can see that we're provided with a list of options the two that we're going to use are miven
34:28
integration as well as the pipeline Maven integration and then the next
34:36
uh plugin that we need to search for is Java so if we search for Java
34:42
we can see might be a better one to search for actually instead of searching for Java let's search for
34:54
the and then here we can see the eclipse Tamarin installer
35:02
so let's go ahead and download and install after restart
35:07
so again this may take a few moments we can see that it is installing
35:13
and then what we'll do is we will restart when Jenkins is complete
35:19
so while that installs and restarts we can head back into our our Pipeline and
35:26
start configuring it here so we'll we'll talk about what these uh
35:31
these labels are in a second when we when we set it up but in preparation let's go ahead and add the tools that
35:36
we're going to use so to do that we need to create a a tools section
35:42
and what we'll do here is we're going to create
35:47
um two different tools one for Java and one from even so the first is the jdk that we're going to use
35:54
and we're going to use Java 17. now this Java 17 is a label that
36:02
will specify uh within our UI here in a second the next thing is the miven version so
36:08
let's do Maven and we're going to call that one maven 3.
36:13
so let's save that and head back into our UI so see if
36:19
Jenkins it's still still pending so let's continue with our pipeline build so the first thing that we need to do is
36:26
we need to understand how the pipeline works the pipeline is broken down into stages and each
36:32
set of stages has a stage within it we're just going to use a single uh
36:38
stage at this point and we're going to use multiple stages within a single set of stages so it's not a multi-stage
36:44
pipeline I know that's a little bit confusing but uh in some Advanced videos we'll get into multi-stage
36:50
pipelines as well so the first thing that we need to do is we should always start with a clean
36:57
workspace so let's go ahead and clean up our workspace so we'll call this cleanup
37:05
workspace and then each stage contains a step and
37:10
then within a step is what it is that you want to do so here what we're going to do is we're
37:16
going to actually use a built-in function that comes with Jenkins
37:22
called clean WS and clean WS will clean our
37:28
our workspace and once we've done that uh the next
37:33
thing that we would want to do is we would want to check out our code from our source source code repository in
37:40
order to do that we'll need some credentials so since our repository is private we'll need to
37:45
create a uh a username and password now remember
37:51
you can't use your password directly you need to go ahead and create a personal access token so
37:58
that's outside of the scope of this but it's quite straightforward if you do a quick search for Google GitHub personal
38:03
access token it'll show you how to very quickly create one of those so what we'll do is we'll build the
38:09
stage out first and then we'll go back and create that token so once we've cleaned up let's take a
38:16
copy of the stage and then we'll add another stage directly below it
38:22
but this time what we're going to do is we're going to check out our code so
38:27
let's check out from SCM
38:35
and for our steps what we're going to do here is we're
38:40
going to use the main branch so to do this we need to use get
38:45
branch and then we need to select the branch that we're going to use which is mean
38:54
and then we need to use a credential helper so to do that you do credential
39:01
ID and then what we need to do is specify the ID that we're going to
39:07
create so in our case it's going to be uh let's call it GitHub just so we can
39:14
remember what that is and then we'll need to specify the URL
39:20
of the project so it's probably easier if we just go back
39:26
in here and copy that
39:31
and then that's it so what this does is it tells us that we're going to check out the main branch using a credential
39:39
that we'll create here in a cycle in a second called GitHub and we're gonna check out this repository that we've
39:46
specified here so let's save that and let's see if our Jenkins is back
39:52
[Music] and let's give this a refresh
39:58
and it looks like Jenkins is back so let's sign back in again
40:06
now the first thing that we need to do is we need to configure the plugins that
40:11
we just installed so let's go back into manage Jenkins
40:16
we'll head into Global configuration tools
40:23
and then let's search for maven so we actually want the the second one
40:29
here and we need to add maven
40:34
we'll give it a name so this is the name that needs to match what we created in our pipeline here so Maven three
40:44
and then what we're going to do is we're going to install this from Apache and you can select a specific version we'll
40:50
just go with the latest version of 3.9.1 and then we'll hit apply
40:58
and let's save that now if we head back again into Global
41:03
configuration tools we'll need to also configure Java so let's go here and search for
41:10
jdk and under jdk we want to do the same
41:15
thing so let's click on ADD jdk and again we want to make sure that we use the same name so let's copy
41:23
what we'd set up in our pipeline in our case Java 17 and then we can leave the Java home
41:30
blank and what we want to do is we want to install automatically and we're going to use the
41:37
adoptium.net and we're going to select version 17.
41:44
and then we can hit apply and Save
41:49
so now we've configured the tools that we're going to use now there are other workarounds Some people prefer to
41:56
install Java and Maven directly onto their agents this is just another option
42:02
I prefer to use this approach but there is a lot of flexibility with uh with how you can do this
42:09
so before we run this pipeline what we need to do is we need to make sure that uh we set up this GitHub uh
42:16
credential so let's go back into Jenkins let's go into manage credentials
42:23
and then we're going to add a new credential and this will be a SSH
42:29
with username and password but remember here you cannot just use
42:35
your password you have to use the personal access token that was created
42:41
in in GitHub I've already gone ahead and done that this is just a temporary token
42:47
I'll delete this after this video is complete so I can share that on the screen and then we're going to call this GitHub
42:53
which is what we referenced in our in our pipeline so let's make sure we
42:59
get the spelling correct here and we'll match that description so
43:04
again very quickly make sure that you use a personal access token here and not the password otherwise it will not work
43:12
so let's go ahead and create that so we can see that that has now been created
43:17
so the next thing that we need to do is we need to set up an actual pipeline so let's create a new Pipeline and what I
43:24
like to do is I like to just name the pipeline the same as the uh the application again this can be anything
43:30
that you would like it to be but in our case I'm going to just use
43:35
the application name or the GitHub repo in this case and it's going to be a pipeline
43:43
we hit OK there are a couple of things that we want to set up here just to make sure that we clean up after ourselves so
43:50
let's discard our old builds and we only want to keep two of them again in
43:56
production you may have some requirements that say that you need to keep a certain amount of builds but
44:01
since this is a tutorial we're just going to create uh or rather keep two days worth of builds
44:07
and then what we're going to do here is for the pipeline we're actually gonna
44:13
use our pipeline from our Repository and then here we can select git
44:21
and then now we now need to specify our repo URL or repository URL so let's copy
44:26
that [Music] paste that in here
44:33
and you can see that it's going to uh complain that it's not authenticated it
44:38
doesn't support uh you know password as the authentication but we've already created uh credentials using a personal
44:44
access token so let's go in here and select GitHub and once we do that we can see that
44:49
everything is okay also make sure that you match the correct branch in our case it is being
44:58
pushed into the main branch and then that's all you need to specify we're going to call our file Jenkins
45:05
files we created in our repository so let's save and apply that
45:11
now we need to commit that into our repository so let's head back in
45:17
let's add and then what we need to do is commit
45:26
so we added our Jenkins file again best practices to make sure that you use messages that you can refer to in
45:35
the future it may make sense today but if you come back and look at this code or you need to revert something in the
45:40
future it's always helpful for you to create messages that that make sense
45:46
so now that we've done that let's go ahead and push this up and that should just take a moment and
45:54
once it's complete we should be able to execute that pipeline so let's head back into our Jenkins
45:59
and let's build now we can see that the bill just started
46:04
and let's look at the console output so we can follow along okay so it looks like we've got some typos in here so
46:10
this is great so Let's uh let's troubleshoot what's actually happening here so it looks like we've got multiple
46:17
instances of stages okay so it looks like we've got some some error in our
46:22
pipeline let's go back and take a look and indeed we can see what's happened here right so what we've done is when I
46:29
copied uh the previous um stage for the the checkout of the sem I
46:35
copied the the full block so what we want to actually do is we need to Nest our stages inside of stage
46:44
we need to Nest our stage inside of stages so in order to fix that let's go ahead and let's remove this
46:53
and then we're going to remove this guy as well
46:58
so now we can see that this stage completes here
47:04
and this one matches correctly and then this one matches so we should
47:09
now be good so the first thing we'll do is we'll clean up our workspace and then our second stage will be to
47:16
check out our Branch so let's make sure that this works let's save let's add
47:25
commit
47:32
again helpful message
47:38
let's push okay so let's see
47:43
what happens this time so let's build it now
47:50
so let's take a look at our console output this time
47:56
and the first time it may take just an extra minute or two because it is going to go ahead and fetch the version of jdk
48:04
and Maven that we'd specified and you can see that that's already happened we're now doing a checkout
48:12
and this should finish in a second again I'm leaving this unedited I'd like to you know
48:19
go through all the troubleshooting steps nothing is ever Flawless so there are a lot of YouTube videos out there where
48:25
everything just seems to work uh but we know in reality that's not the case so it's good to understand how how to
48:31
troubleshoot some of these issues so let's see here
48:37
um we're almost done okay so it's cloning the Repository
48:43
and then we've got a finished success so if we go back and look here we can now see that our stages executed
48:50
as expected great so now if we go back and take a
48:55
look at our pipeline that we're building
49:00
what we've done so far is we've pushed our code to the application repository we've started building our
49:06
uh Jenkins user interface and the agent so the next thing that we need to do is
49:12
we now need to build the application itself and execute some tests so to do
49:18
that we're going to need to create a uh two more stages a stage for build and a
49:23
stage four test so let's go back into our editor and this time let's make sure
49:30
that we copy the right stage and what we're going to do is we're
49:37
going to add two more stages so here what we're going to do is we're
49:42
going to build application
49:48
and we're going to test application
49:55
now since this is a Java application the first thing that we'll need to do to build the application is we'll need to
50:02
run a shell script that is going to do an mvn
50:10
clean package and then to test what we need to do is
50:16
we need to run a shell script and here we will do
50:21
nvn test so as you can see we've just copied the
50:28
previous stage twice we're gonna now clean the package
50:34
build it and then we're going to run a test so let's save let's commit that code
50:41
first of all we need to add the changes
50:49
so we added our build and test stage foreign
50:55
and then let's push that back up again okay so now we should be able to run
51:01
this pipeline Again by hitting build now we can see that the job has started
51:08
let's follow along inside of the console
51:14
again it's completely normal for there to be problems uh arise as you're going
51:19
through building out your your pipeline the important thing is to learn from
51:24
your troubleshooting steps so the next time that you do it you have a sense of
51:30
of what you did wrong the first time and you'll probably make the same mistake over and over again but it'll cut down
51:36
on the amount of time that it takes for you to uh to troubleshoot so here you can see that it is now
51:42
running its tests and it has finished so if we go back and take a look we can see the two new
51:48
stages that were introduced so we built the application and we've tested the application great so now we're making some progress
51:55
and what is the next thing that we need to do so the next thing that we need to do in our pipeline is
52:01
we've now successfully built and tested we want to do some static code analysis and we're going to use a tool called
52:08
sonar Cube to do this so let's go ahead and set up sonar Cube I actually have a
52:15
tutorial here that walks us through how to set up sonar Cube
52:21
[Music] okay so in the tutorial we can see here
52:28
there's an installer Cube I'm going to be installing this on its own virtual
52:33
machine uh you may have already done this so feel free to go ahead and Skip these steps but I'm going to keep
52:39
mentioning I want to go through a complete Hands-On tutorial so we'll do this from scratch so in my case I have a
52:47
third virtual machine that I have created so let's sign into that
52:52
um that virtual machine and it is running on ip12. and then we can very quickly just copy
52:58
and paste these commands so let's update our
53:05
virtual machine and we're going to run sonar key with postgres there's a couple of different
53:10
options I've chosen to use postgres this is not a tutorial specifically about
53:15
sonar Cube I do have some separate videos if you're interested in learning more about it so let's go ahead
53:21
and add in the postgres Repository
53:27
and just like before we do not have wget installed so let's go ahead and
53:34
install that first okay so now that that's installed
53:40
we should be able to run through these commands so we're going to go ahead and update and install postgres and we'll enable it
53:53
okay so while that's installing let's look at the next step so the next thing that we need to do is we need to set up a database for sonar Cube to talk to so
54:00
to do that we're going to need to set the password for the postgres user which we just created in our prior step
54:08
so let's go ahead and set a password remember this password because you will need it in the future
54:15
the next thing we need to do is we need to become the postgres user
54:20
and then now we're going to set up the the actual database itself so first let's create the user
54:27
and then we're going to sign into the database and then we're
54:33
going to execute these commands so again all this is doing is it is
54:40
granting privileges to that user sonar to this database sonar Cube
54:46
once we've done that we can exit out of the database and then we can also exit out of the postgres user
54:55
so now we need to install Java again so we're already root so let's go ahead and
55:00
just like we did before we'll use the Tamarind version of
55:07
Java and we're going to use jdk17 sonar cube is particular so please uh pay
55:13
attention to the version of java that you're installing here so let's go ahead and install this version
55:21
and while that installs let's go ahead and take a look at some additional configuration that needs to happen so
55:26
there is some kernel tuning that needs to happen first sonar Cube to perform uh
55:32
optimally and I've gone ahead and just uh created uh some documentation here that talks about the limits um that we
55:38
need to change for sonar Cube to run so we'll just go ahead and execute these
55:44
commands we're not going to dive into each one of these specifics um just know that you do need to do this
55:50
in order for sonar Cube to run so the first thing that we're going to need to do is we're going to need to make some limits changes
55:56
so let's edit the file and we can just go all the way to the bottom and then we'll paste in
56:03
these values the next thing that we need to do is we
56:09
need to increase our mapped memory region so we can do that by editing this
56:14
particular file and again just go all the way to the bottom and then we need to paste in
56:22
this value and then we can save that and then let's go ahead and reboot
56:29
our virtual machine just so that those take effect permanently so that'll just
56:34
take a moment to reboot and then let's take a look at what the next steps are going to be so what we'll do is we'll
56:40
download and extract uh sonar Cube I've already got the latest version here so
56:45
at the time of this recording the latest version is 9.9 uh we'll create a user we'll set some permissions
56:52
and then we'll update the sonar Cube properties to make sure that it can talk to the database
56:58
okay so let's go back our virtual machine should have rebooted by now which it has let's go ahead and become
57:04
root and then here what we need to do is just um copy these commands
57:12
so this is going to download the version of sonar Cube extract it
57:18
it'll move it into the opt directory structure
57:23
and then it'll set the um we'll then need to set the appropriate permissions after we create a a user for sonar so
57:30
let's go ahead and copy this command so now if we go into opt and we take a
57:37
look we can see that the sonar Cube application has been extracted and the permissions have been set correctly
57:43
so we now need to make sure that sonar Cube uses the appropriate database that we'd set up so let's go
57:50
ahead and edit the properties file so again I'm moving through this a little bit quickly because I do have
57:55
dedicated videos on this but I did want to include it in this video because it is an important part of the process
58:02
so here we're going to copy the the settings if you recall earlier we just created a
58:07
user called sonar and we set the password to be sonar we're using postgres which is also running on this
58:13
virtual machine and by default postgres runs on Port 5432 and the database that
58:19
we're using is sonar Cube so let's copy that we want to find the section here
58:24
where it says database and then we can either uncomment and fill in the
58:29
username and password or you can just copy and paste the um the configuration from the documentation
58:36
so let's do that the next thing that we need to do is we need to create a service so that sonar
58:43
Cube starts and stops with our virtual machine so let's create a service called sonar
58:50
and again I've already gone ahead and created the uh the values that you need to use here so
58:56
let's copy this let's paste those values
59:01
and then we just need to Simply start sonar we'll enable it and then we'll check on the status so let's go ahead
59:08
and do that so you can see that it is started we've enabled it and we can see
59:13
that it's on our Cube service is now actively running now just because it's actively running doesn't mean that it's
59:19
fully online yet we can take a look at that by watching the log files
59:24
so the log files are written into the opt sonar Cube logs directory so let's take a look at the
59:30
the logs here and we can tail along and we can see that it looks like it is
59:36
still coming up so sonar Cube by default runs on Port 9000 so what we can do is we can now go
59:44
over to our browser and go to the IP address of the virtual machine and access port 9000
59:53
and you can see that sonar cube is up in all systems are operational so let's go ahead and click on
1:00:01
let's change that and that should go back in again this time it'll prompt us for our username and password so by
1:00:07
default the username and password is admin and password
1:00:13
uh sorry admin admin and then it'll ask us to change
1:00:18
the password so the old password is admin let's set a secure password so
1:00:24
again we are going to expose this to the internet in my case most organizations
1:00:29
may not choose to do so um you may still want to configure a domain name with an SSL certificate but
1:00:36
then have some firewall rules that only allow you to access it internally but that's outside of the scope of this so
1:00:42
in my case it'll just be directly exposed and I'm gonna tear this down as soon as this tutorial is complete anyway
1:00:48
so let's go ahead and uh complete our password and we can see that we now have sonar Cube up and
1:00:55
running so great so now that we have sonar Cube um there are a couple of things that we
1:01:00
need to set up for Jenkins to be able to send the applications code to sonar Cube
1:01:07
for analysis so the first thing that we need to do is we need to set up an API key so to do that we go into the top
1:01:15
right corner under administrator we can go into my account we go into security and then generate a
1:01:22
token so create a token that's um that's friendly here uh but before we do that
1:01:28
let's go ahead and actually set up a reverse proxy so that we can access this um through a domain name uh through a
1:01:35
secure URL and if we head back into the documentation uh you can see I've got
1:01:40
that laid out here it's an optional step um but you will want to do this especially
1:01:46
if you want to use a web hook in the future where it doesn't really like you
1:01:52
to use the same machine for the web hook again that's outside of the scope of
1:01:58
this but let's just go ahead and very quickly run through this it will just take a few seconds so we're going to
1:02:03
install nginx we're going to create a config file
1:02:11
and I've already gone ahead and created the config file that's necessary so this is really just proxying all requests
1:02:18
that come in to localhost Port 9000 and it's going to listen on this domain so
1:02:24
please make sure you update the domain name whoops let's write and save that we want to
1:02:32
then create a symbolic link to make sure that it's enabled we'll test the configuration and if all looks good we
1:02:38
can restart nginx so it looks like everything is good let's restart nginx
1:02:46
and now we should be able to hit our sonar Cube insulation
1:02:52
on http without needing to go to a port and we can see that we need to do that but it's
1:02:58
not secure so let's go ahead and quickly install a certificate to do that we need to install certbot
1:03:04
again so we can copy the command
1:03:09
and then we just need to create our certificate again for the domain make sure that you choose a domain that
1:03:16
matches one that you have configured within your environment so let's do that
1:03:22
we will need to enter our email address again
1:03:28
accept the services we can say no to sending our data and then in just a moment you will see
1:03:36
that it will return the certificate install it into nginx and
1:03:41
then we should have a secure access into our sonar Cube setup
1:03:47
so we can see that it's cleaning up the challenges deployed the certificate and everything now looks good so if we head
1:03:52
back and then this time what we'll do is let's close this tab and let's go to https
1:04:01
and we can see that sonar cube is now running on a secure Port so let's sign
1:04:07
in with our new password that we had set
1:04:13
and then let's get back to creating that API key so as I was explaining earlier to do that we go into the administrators
1:04:21
account so in the top right my account security generate a token give it a
1:04:27
friendly name so that you can recognize it uh we'll call this the name of our Jenkins server so
1:04:36
uh you can select the token type in our case we'll get we'll go ahead and just use a global analysis token and we'll
1:04:43
set this to no expiration and generate that token now it's important this token is only shown once
1:04:49
so if you leave this page this token will disappear so let's go ahead and copy that token
1:04:55
we'll store that token in a notepad for now and then we'll create a a secret so
1:05:03
let's head back into Jenkins let's go into dashboard manage Jenkins
1:05:10
we want to manage credentials and then let's add a credential
1:05:16
and this time we're going to create a secret text
1:05:22
so here we need to paste the contents of our token so let's copy that
1:05:29
and paste that here and then here you need to create a an ID that you will
1:05:37
reference in your pipeline so let's go ahead and just call this Jenkins
1:05:43
sonar Cube token
1:05:50
and then we'll use the same for the description as well great so now we have the credential uh
1:05:57
set up we've got sonar Cube and the there is a couple of plugins that we
1:06:02
need to install so that the application can send its uh its code over for analysis so if we head back
1:06:09
into our Jenkins we want to go under manage Jenkins we want to go back to manage plugins
1:06:16
under available plugins let's search for
1:06:22
sonar Cube and what we're going to install is we're going to install the sonar Cube scanner
1:06:30
um and then if you actually search for quality
1:06:37
Gates we want to install the sonar quality Gates will install
1:06:42
quality Gates and what this will allow us to do is it'll allow us to pause or block the
1:06:50
build if it doesn't pass its analysis so let's go ahead and install after
1:06:56
restart so this should just take another few
1:07:01
moments so while that's happening let's uh go ahead and start setting up our pipeline
1:07:07
so we can see that everything is downloaded let's restart Jenkins and then go back into our Pipeline and
1:07:12
add an additional stage for the sonar Cube analysis
1:07:18
so once we've tested the application the next thing that we need to do is create a new stage so we can just simply copy
1:07:26
this stage block let's paste that here
1:07:34
and then we can call this something that's recognizable so in our
1:07:40
case we'll just say sonar Cube
1:07:46
analysis and then in order to do this we need to
1:07:52
make sure that we use a sonar cube with its credentials and then there's a maven
1:07:58
command that allows us to run the tests so the command to run is very simple
1:08:03
it's just nvn sonar colon sonar
1:08:09
but right now it's not passing any credentials so this will fail so what we need to do is we need to make sure that
1:08:14
we do this with credentials so let's go ahead and create a another line here
1:08:20
that reads with sonar
1:08:27
Cube EnV and this reminds me we do need to set up sonar Cube so we'll do that here
1:08:33
in a second and then we need to do credentials
1:08:41
ID and then we need to specify the token
1:08:48
which we called Jenkins sonar Cube
1:08:58
token okay so that looks good
1:09:09
and then we do need to add an additional curly bracket here which we need to
1:09:16
close here
1:09:22
so let's indent this to get the the spacing correct so and I always like to make sure that we've got the the
1:09:28
appropriate amount of open and close brackets so if we if we click here in Visual Studio code you can see that this
1:09:35
closes the entire stage this wraps around the steps
1:09:41
and this wraps around the environment variable so let's take another quick look here just to make sure I don't have any uh spelling mistakes
1:09:49
so it's with sonar Cube EnV credentials ID
1:09:56
and that is the correct token that we are using okay perfect
1:10:03
so let's save that and Jenkins has restarted so let's sign
1:10:09
back in so we installed the plugin but we didn't
1:10:15
configure it so let's go back into manage Jenkins let's go into configure system
1:10:24
and I always forget it may be under Global configuration tool but let's take a look let's search for
1:10:30
oh it is under configure system so that's great okay so under sonar Cube
1:10:36
servers it's very important that we check environment variables and then we need to add a scanner so let's go in
1:10:44
here and give this a name so let's call this sonar Cube scanner so this will download the
1:10:52
actual scanner binary and then we need to specify the URL for
1:10:58
our sonar Cube system so in our case since we
1:11:04
use the reverse proxy we can copy this URL now in your case you may have
1:11:10
chosen not to do that so in that case make sure that you specify either the IP address or localhost followed by the
1:11:16
port now we had already set up this authentication token so if we select the
1:11:23
drop down we can use the authentication token and we can hit apply
1:11:31
okay now there is one more so that I I misspoke that was setting up the actual
1:11:37
scanner so if we now go back into manage Jenkins and we go into
1:11:43
Global configuration tool let's also search for
1:11:50
sonar here so here we do need to install the
1:11:56
scanner so before we were just setting up the the location of sonar so here what we
1:12:01
need to do is we need to add sonar Cube we can call this so in our
1:12:09
Cube scanner and we'll just call it latest we're going to install it from Maven
1:12:16
since we're going to use the um the MPN command to execute this and then we can
1:12:21
apply save now these are just warnings
1:12:28
um there's nothing that we can do about them it does tell us that some credentials may be transmitted in plain
1:12:34
text if you don't like seeing these we can remove them since this is a complete devops pipeline I may as well go ahead
1:12:40
and show you how to do that so here you can go ahead and just click on configure which warnings are shown it'll redirect
1:12:46
you to this page and then if we scroll down just a little bit here
1:12:53
um it'll tell It'll ask us under hidden security warnings which warnings we want
1:12:59
to be notified about so I'm okay to accept these again this is personal preference I just don't like to
1:13:05
see the big red on the screen uh but certainly before you do that I would encourage you to read the security
1:13:11
advisories to understand what it is that's happening here but let's save and apply
1:13:18
and that should take care of the the warning messages for us so if we take a look at that pipeline one more time
1:13:25
we're now going to tell it to [Music] um do the analysis we've got the right
1:13:31
credentials hopefully so let's go ahead and Commit This and give it a test so
1:13:37
what we need to do is we need to go back to our machine where our source code is
1:13:43
which is here so let's add let's commit
1:13:55
and then we can push this and if all is well we should be able to
1:14:02
now run this pipeline
1:14:10
and monitor the console output and it looks like we made a typo here so
1:14:19
credentials ID so I think that is a
1:14:25
a typo so let's go back and take a look here what did we do here so if we
1:14:34
940 okay so let's take a look
1:14:40
with sonar q b and V credential
1:14:47
[Music]
1:14:57
okay let's make sure we type this correctly correct whoops
1:15:04
Shoals capital i d
1:15:12
so that looks correct we can save that and there's one other
1:15:18
way we can quickly validate the syntax so let me actually show you that so if we go back into art Jenkins and we go
1:15:26
into um the main pipeline we can click on this
1:15:34
pipeline syntax so let's open it in a new tab and then let's search for
1:15:43
sonar cube in here so with sonar Cube
1:15:49
and prepare environments so we're going to use this token
1:15:56
let's generate that pipeline I could not find any tokens
1:16:03
could not find any credentials with ID Jenkins okay so let's see what is going on here let's go back into
1:16:12
our dashboard manage Jenkins let's take a look at our credentials
1:16:20
so we do have our token here which we've got as a secret text
1:16:33
and it is saying that it cannot find it
1:16:41
okay so let's let's troubleshoot What's Happening Here
1:16:50
before we do that let's actually just copy the the generated pipeline
1:16:56
make sure that we didn't make a spelling mistake so let's go into Visual Studio
1:17:02
code here okay so it looks like that is correct I
1:17:09
have a suspicion that we need to change the type of
1:17:14
[Music] um token or key that we created so let's go back in here again and it says that it
1:17:20
cannot find any credentials so if we now go back let's delete
1:17:28
let's delete this token or this credential rather
1:17:35
and then what we can do is let's go back under credentials
1:17:41
let's add a new credential
1:17:46
and let's use a
1:17:56
secret text which I believe is the right one but let's go in back over here and just copy and recreate it so let's
1:18:04
Jenkins token
1:18:12
and then we still have this here luckily and we also did copy and paste it so we
1:18:18
we did have that saved but let's go ahead and recreate that secret and see what's going on here
1:18:27
so if we go back into our pipeline token it might just remove that for a second let's now select
1:18:34
okay so I'm not sure why it's giving us that warning but let's go ahead and try
1:18:39
to run our our pipeline again so let's go back into manage Jenkins
1:18:46
sorry dashboard I believe let's build it now
1:18:54
and these are some of the the troubleshooting steps that you'll end up having to go through and we can see here
1:19:00
that it's already failed again so let's take a look a little bit more
1:19:05
closely at that message
1:19:16
so
1:19:25
and we did create that key
1:19:35
let's make sure that we configured everything correctly so let's go back into our configure system
1:19:43
let's search for sonar Cube
1:19:52
so we can see that the let's uncheck
1:20:01
okay so we know that that is correct we have this checked
1:20:07
you don't need to specify any additional arguments
1:20:19
so let's actually change this to server for a second
1:20:27
this should not make a difference but we're just um troubleshooting what's happening here so let's go back into
1:20:33
global tool configuration let's look for
1:20:40
sonar Cube and we do see that that is correct
1:20:49
changes name to scanner
1:20:58
okay and I do want to just take a look at the pipeline again so let's just make sure we're doing this correctly
1:21:06
so with sonar Cube okay so we copied that we know that that is correct
1:21:17
let's make sure there was no difference there okay so let's
1:21:26
let's add let's commit and push
1:21:33
then let's go and rebuild that there could have been a typo that I just did not see when I copy and paste it so
1:21:39
let's go ahead and build it again
1:21:52
okay so it is still failing let's see
1:22:05
multiple compilation errors
1:22:21
hmm
1:22:40
I don't think this makes a difference but let's try adding this in a script
1:22:46
tag
1:22:56
now let's make sure we close these correctly we've got that one that's correct
1:23:04
and we'll tap these out so
1:23:14
that can go there now I don't think this will make a
1:23:21
difference but let's try
1:23:38
okay I think that was it so I think since we're adding multiple lines inside
1:23:43
of our Jenkins file we need to wrap it inside of a script
1:23:50
so that's a an important lesson so again you know troubleshooting as we do in this live
1:23:55
um we we found out that we need to wrap this inside of a script so let's see if
1:24:00
that actually now completes two succession so it looks like it is testing the application we're running
1:24:06
through the sonar Cube analysis now and then hopefully this will finish in
1:24:13
just a few few moments and since we know the token is correct let's go back to our main sonarq page
1:24:24
and once this finishes it should now post the results into our Sonic key
1:24:29
which it has done and we can see here that that has passed okay all right so
1:24:35
again like I said I'm doing this live no editing so I'll keep this all in the video so you can hopefully learn from
1:24:43
some of the mistakes or some of the oversights that that I've been making here okay great so let's uh let's go back and
1:24:51
continue so if we go back and look we've we've done our static code analysis
1:24:57
um but we haven't introduced a quality gate so let's go ahead and introduce a quality eight
1:25:03
uh what that means is if the project doesn't pass we can block the um the
1:25:09
deployment in order to do that you do need to have a web hook that can respond back to Jenkins to do that we need to
1:25:16
set up our web hook so let's go into Administration let's go into
1:25:23
um actually it's right under configuration web hooks there's no web hook defined so let's
1:25:29
create one we'll give it a name and then the URL that we need to to pass back so
1:25:36
here it's important so in our case this is where our Jenkins and Jenkins is installed
1:25:41
and then you need to add a sonar Cube Dash web hook and it's very important that you include the trailing slash
1:25:48
we're not going to use any secrets so let's go ahead and create that web hook
1:25:54
now we can go back into our Jenkins file
1:26:00
and let's add an additional stage so let's make sure we
1:26:05
copy the previous stage
1:26:11
and then here what we can do is we can add a quality gate
1:26:21
and then in order to do this we'll leave our our script in
1:26:26
um and by the way just as a side note there's no harm in wrapping everything in a script even if you're just
1:26:32
executing a single shell command so we can leave that in here and what we're going to do here is we
1:26:38
want to wait for Quality gate so let's change this and we don't need that additional
1:26:46
bracket so but here what we're going to do is we're going to wait for
1:26:53
quality gate and then we want to abort
1:26:59
the pipeline is false so we'll continue it'll just
1:27:06
report back in our case we're going to use the credentials that we had specified earlier
1:27:13
so let's go ahead and just copy the the same credentials now there are some
1:27:21
additional options in here so again we're not going to abort the the pipeline we're just going to report back the status
1:27:27
so let's just very quickly take a look at this uh so we're going to wait for Quality gate we're going to not abort
1:27:33
the pipeline our credential is as specified
1:27:40
so this time let's save and see if we
1:27:45
got it right the first time so let's add and then let's Commit This
1:27:57
so we'll add the quality eight check let's push that code
1:28:03
and then let's build this again so hopefully you guys are are learning
1:28:10
um or finding this useful uh you know we are building a complete pipeline so apologies for this being a long video
1:28:17
but you certainly can pause this and come back to it at a later point if uh if
1:28:22
it's getting a little bit long but I do want to make sure that I keep all the um
1:28:28
the troubleshooting as part of this video because I think a lot of people will find this useful
1:28:34
all right so let's watch our pipeline so it's going through its sonar Cube analysis
1:28:41
and we can see it's now doing a quality gate and as you can see it has passed
1:28:50
so now we can see that the quality gets faster we refresh this page we can actually now see that it's
1:28:56
reported directly under this pipeline so we get the results of our quality gate now if we didn't create that web hook
1:29:02
what would have happened is it would have just hung or stayed on that stage
1:29:07
because it would have been waiting for a response to come back from sonar Cube so it's very important to make sure that
1:29:13
that webhook is configured if you do find that your pipeline is hanging or
1:29:18
appears to be stuck that could be one of the reasons why great so now let's go back and take a
1:29:26
look at our pipeline here so we've already gone through we've uh built and test we've
1:29:33
done our sonar Cube we've introduced our pipeline the next thing that we want to do is we want to now
1:29:38
build and push our Docker container so in order to do that let's go ahead
1:29:44
and install some plugins okay so let's head back into Jenkins and
1:29:53
under manage Jenkins we want to install some plugins that'll help us
1:30:00
build and push our Docker container so under available plugins we want to search for docker
1:30:06
and here we're going to select a few plugins so we're going to select Docker Docker Commons Docker pipeline Docker
1:30:14
API Docker build step and then finally the docker build and push
1:30:21
so let's download and install after restart so we can go ahead and check this and
1:30:28
while the plugins installed let's go ahead and start preparing our pipeline so if we
1:30:33
head back into our Visual Studio code there are a few environment variables
1:30:38
that we're going to use to help us build the container and these are again you know some best practices uh
1:30:45
organizations may vary to vary but I like to set this up so that we can have a uh an appropriate way to version and
1:30:53
tag our applications so the first thing that we'll do is let's go ahead and introduce some environment variables so
1:31:01
under the tools section what we want to do is let's go ahead and add
1:31:06
so environment and what we're going to do is the review
1:31:12
that we're going to add so the first is we'll um we'll create a variable called
1:31:19
app name and we're going to set the app name equal to
1:31:25
the application name that we're building so in our case I'm going to just use this here which is the name of the git
1:31:32
repository or the application itself so we'll call our application complete production end-to-end pipeline
1:31:39
will also create a release and we'll use this in the the docker
1:31:44
build stage here as you'll see in a second so let's start this with version 1.0.0 and then we'll append the tags to
1:31:52
this release version we can then set our docker
1:31:57
user so again make sure that you change this to match your
1:32:03
your Docker Hub username so in my case I am going to use
1:32:11
eye doctor username and then we can set a Docker password
1:32:17
I will just call it Docker pass to make it a little bit shorter in this case what we'll do is we're going to actually
1:32:22
create this as a secret because we don't want to leave this in our public repo
1:32:28
so here what I'm going to do is I'm going to say that the docker pass environment variable is equal to a
1:32:33
secret that is called Docker Hub and we'll set that up here in a second
1:32:39
next what we'll do is we'll create a format for our image name so let's say
1:32:44
our image name is going to follow a specific pattern so what we'll do here is we'll
1:32:52
say that the image name is going to be r
1:32:58
Docker username so in this in this case it'll be docker
1:33:04
user so to do that what we need to do is we need to specify
1:33:11
it inside of our these curly parentheses so Docker user
1:33:18
and then it'll also be the docker uses so in this case that'll
1:33:23
be dman Cloud as you can see here and then we're going to add
1:33:29
a slash which is the the format that's required by Docker Hub hub and then
1:33:35
we're going to add the app name so to do that we do just like we did before so
1:33:41
we'll do dollar and then inside of the curly parentheses
1:33:47
it's the app underscore name so our image name should be in this case Docker
1:33:54
user which is dman cloud slash and then the app name which will be this
1:34:01
so again hopefully this makes sense this is really just you know building out some environment variables so that we
1:34:06
can use them later on um but it's following the the docker Hub that's uh you know standard uh for
1:34:12
naming and then the next thing that we need to do is we need to create an image tag
1:34:18
so this image tag will will be changing later on um once we update it inside of our
1:34:25
second pipeline but for now what we're going to do is we're going to say our image tag is equal to
1:34:32
and then we're going to say it's the release
1:34:37
so and let's just copy and paste this because there's definitely room for
1:34:42
error here so it's going to be the release
1:34:48
followed by the build number now the build number is something that
1:34:56
is a Jenkins environment variable so for example build one two three four five
1:35:02
and you can see that here if we just very quickly jump in
1:35:09
and show you what the build number is again I just want to be very thorough so you you have a full understanding of
1:35:14
what is happening so once we go into the pipeline here our build number are these build numbers
1:35:21
um so in our case when we create our image tag it's going to be our release which will be 1.0.0
1:35:28
and then Dash and then the build number
1:35:35
and then we want to make sure that we put that inside of quotes so let me just double check that syntax
1:35:42
to make sure that there's no mistakes and I'm sure that they Pro there probably will be
1:35:47
um so let's see release
1:35:52
okay so that does look good let's make sure that we've got our parentheses close correctly here
1:36:02
so it looks like there's a mismatch so let's let's figure out what's happening here so we know that that one's correct
1:36:07
that's correct
1:36:12
that looks good and we do not need that
1:36:21
double quote there so now we can see that everything lines up as expected and I wouldn't be surprised if there's some
1:36:27
some problems here but let's uh let's go through it and we'll troubleshoot if anything
1:36:32
um comes up okay so now that we've defined some of our environment variables let's
1:36:38
go ahead and create our uh Docker image and then push it up into
1:36:46
uh GitHub it's uh sorry into Docker Hub itself uh but before we do that let's save this and we do need to create a
1:36:53
token before we uh before we forget so let's go ahead and go into manage
1:36:59
Jenkins manage credentials and then this time we'll add a
1:37:07
new credential username and password and then this is your Docker Hub sign in
1:37:15
so again just like with uh GitHub we want to make sure that we create a uh an
1:37:22
API token that that can be used as a password uh I've already gone ahead and done that
1:37:27
um it's very straightforward you can just search on Google how to create an API token outside of the scope of this
1:37:34
video but you've probably done that before so since I've already gone ahead and done that let me just copy what I
1:37:40
have again I'm going to delete these tokens as soon as this tutorial is complete so it's okay if you see them
1:37:48
and then let's match the the ID so if we go back and we take a look
1:37:54
we said that we were going to call it Docker Hub so let's go back
1:38:00
and create that new credential okay great so now that
1:38:07
we've done that we can go back and actually start working on our Docker build stage so let's copy this
1:38:18
and then let's call this stage our
1:38:24
build and push Docker image
1:38:32
okay so since we installed those plugins as uh a couple of uh shortcuts again if
1:38:38
you look at a different YouTube videos you may see some different ways of this being done these are just the steps that I prefer
1:38:44
to use when building a and pushing a Docker container I just find it to be very uh straightforward
1:38:51
so in our case what we need to do is we need to tell it that we're going to use
1:38:56
Docker with registry
1:39:01
and since we're using just regular Docker hub and then we can pass it our docker
1:39:09
pass which is our Docker password that we defined earlier
1:39:15
and then here what we need to now do is we need to say our docker
1:39:21
image is equal to am I going to do a docker
1:39:28
build and then this is where we can start using those environment variables so before we had created this called image
1:39:37
name and then we finish that stage there so once that's finished the next thing that
1:39:43
we need to do is to push it so let's go ahead and
1:39:48
create a another Docker with
1:39:53
foreign
1:39:59
the spelling correct here
1:40:04
then what we need to do is again use our docker pass which is an environment variable
1:40:11
that we had defined earlier and then this time what we're going to
1:40:16
do is we're going to do a docker image
1:40:22
push because this time we want to push it and we want to push it with the tag
1:40:27
that we had generated so let's go
1:40:34
the image underscore tab whoops tag
1:40:40
and we need I think we're missing some quotes here so this needs to be wrapped
1:40:46
inside of double quotes okay
1:40:52
so let me just take a quick look at that again
1:40:57
so we are going to push it and the image tag so I think I've got my
1:41:04
quotes in the right place so this will push it with the um the image tag that we're generating
1:41:11
based on what we use in our environment variables before but you may also want to just re-tag the latest build as uh
1:41:19
the latest tag so you can do that by simply doing a Docker image push
1:41:27
and then you can just tag this with latest as well
1:41:34
now again you probably won't deploy with latest in in production use cases but
1:41:40
this way you know that the latest build has will always have the latest tag as well so give that one quick look through
1:41:48
everything seems to be okay but if not we will troubleshoot so let's
1:41:53
save that let's go ahead and commit
1:42:03
let's commit our changes so add it Docker build and push
1:42:12
and then let's trigger that pipeline again so let's go back in here
1:42:17
go build and then while that's building let's go into
1:42:23
Docker Hub and you'll see that that repository does not actually exist so if I sign in you can see I've got a a
1:42:30
complete devops pipeline that I'd push to two days ago but we don't see our
1:42:36
complete end-to-end pipeline so if all is successful it should create a new repository with the tag
1:42:43
um and push it up here so let's see what happens let's go back we can see that it's going through our
1:42:50
testing of the application it's doing ours on our Cube analysis and we can actually
1:42:56
follow along inside of the console just in case there's any errors that pop up
1:43:03
and and we do have a error message okay so let's see
1:43:11
so it is saying that it has failed to
1:43:17
ah it would be helpful if we had created a Docker file so in this case uh what we
1:43:24
forgot to do is we actually forgot to build a uh or rather create a Docker
1:43:29
file so there is no Docker file for it to build which makes sense all right so let's go
1:43:36
back into our Visual Studio code and then we need to create a
1:43:42
Docker file so these are the things that you will probably run across as your
1:43:49
building your your pipelines there's just a lot to to remember so okay so this is a Java application so
1:43:57
what we'll do is we'll use a multi-stage build process and we'll build it first
1:44:04
and then we'll package it up so let's see so what we're going to do is we'll use the
1:44:09
uh the maven image and we'll use version 3.9.0
1:44:16
again you probably want to check with your developers to see if there's any specific versions that they want to use
1:44:22
um since this is just a quick uh a quick example we'll just use the the
1:44:29
3.9.0 and what we'll do is we'll just go ahead and use the
1:44:34
uh the tamarin 17. and we'll do this uh since we're going
1:44:39
to do multi-stage as build again I'm not getting into the specifics
1:44:45
of the actual Docker file here if that is something
1:44:50
that you're interested in learning more about in detail um I'm more than happy to create some
1:44:56
additional content so please just leave a comment below and I'll uh I'll
1:45:01
certainly help you with that so here we're going to set our work directory to app and then we're going to copy
1:45:06
everything into that working directory and then we're just going to do a simple
1:45:12
nvn and then this time we'll do a clean install
1:45:18
so that'll build our package and then the second stage what we want to do is let's
1:45:24
again use our eclipse
1:45:30
we'll use um the camera
1:45:37
and I'm hoping I could just order complete here but it's not Rin
1:45:46
and then we'll use version 17.0
1:45:55
6 and these are just versions that I've identified on Docker Hub so if you're wondering what
1:46:02
where I'm coming up with these versions I just happen to know that these uh these are the versions that I want to use
1:46:07
uh okay and then once we've done that we want to set our work directory to app which is where
1:46:13
everything is and let's make sure we get that correct
1:46:19
and then what we would like to do is we need to copy
1:46:25
from the build and it's under at
1:46:31
Target and the jar file that it builds is the
1:46:40
demo app.jar now again I'm not getting into the specifics of the the Java side
1:46:45
of this but this will be something that your your developers can help you with and we have a spelling mistake here
1:46:52
because this should be from build and we're going to copy it from the
1:46:57
applications Target the demo app dot jar into app
1:47:03
and then we're going to expose the port Again by default the port is 80 80.
1:47:11
and then we need to set a entry point so what we'll do is we'll run Java
1:47:20
and then we'll do Dash jar
1:47:28
and then we need to specify the jar file itself
1:47:34
okay so let's take a look at that to see if it looks good so we're going to
1:47:42
execute the build okay that looks good but again if there are any issues we'll troubleshoot it live here so let's go
1:47:49
ahead and save that so
1:48:06
okay so let's see what happens if we run that build now
1:48:13
okay so let's follow along in the console
1:48:20
and if there are other areas that you would like me to create any tutorials on please feel free to
1:48:27
leave some comments below I'm always looking for Content ideas
1:48:32
um I did have a lot of requests for this particular tutorial to go through an end-to-end uh
1:48:38
devops pipeline so uh more than happy to create any additional content that you that you uh
1:48:45
may feel is valuable all right so it looks like we're going through our Docker build stage here
1:48:54
so hopefully we got our syntax correct in the Jenkins in the Jenkins file
1:48:59
the build is done
1:49:05
and then we should be on our way to pushing that container up into Docker Hub so
1:49:19
let's see what happens
1:49:24
hopefully you guys are enjoying what you're seeing so far you're finding it useful something that you can use either
1:49:31
in your day-to-day jobs or potentially as you're interviewing uh and looking at
1:49:38
uh maybe starting a career in the devops world
1:49:44
okay so it looks like this has finished and is successful so let's go ahead and look you can see that everything passed
1:49:52
if we go into our Docker Hub and give it a refresh we can see that it did indeed create the
1:50:00
new repository it was pushed just a few seconds ago and we should see two tags
1:50:06
so here we can see exactly what we expected to see which is the release which we defined as version 1.0.0 the
1:50:14
build number which is 10 and then we also tagged it with the latest tag
1:50:19
so this is great so everything so far is working as we expected it to
1:50:25
so let's move on and see what the next stage is so we have a a trivi artifact scan that
1:50:32
we can run um trivia against what I might do this video is getting a little bit long if this is something that's important to
1:50:39
you uh just let me know and I'll update um yeah this video with uh with this build
1:50:45
step for now but what we're going to do is let's just go ahead and move on to deploying this into our
1:50:52
uh kubernetes cluster and in order to do that we're going to need to set up two
1:50:58
more virtual machines one virtual machine that will run Argo CD another virtual
1:51:04
machine that'll run kubernetes and um let's go ahead and do that now
1:51:12
okay so just like before I've got this documented we'll quickly go through and set up our two additional servers we'll
1:51:20
go through this a little bit quickly just to move this video along but I've got um
1:51:25
two tutorials here that explain how to get Argo CD installed and then we'll just create a blank cluster for our
1:51:33
kubernetes cluster so let's open up a another shell prompt
1:51:39
so what we'll do is I'll open up a new terminal window and we'll we'll do two
1:51:45
at the same time here so we can help move things along a little bit quickly so let's sign into our Argo CD machine
1:51:52
and then on the right hand side we're going to build another cluster at the same time as well so if we go back into
1:51:58
our documentation we'll just do a copy and paste and I'll move through this
1:52:04
pretty quickly so let's update both virtual machines and then we want to create a kubernetes
1:52:11
cluster so here I'm just going to use k3s which is a lightweight kubernetes cluster it'll install we'll copy the
1:52:19
config file and we'll move that into our home directory so we can access the cluster itself so let's just go ahead
1:52:26
and very quickly copy this command here and this will be the same for both our Argo CD setup as well
1:52:34
as our cluster where we'll run the application so let's go ahead and
1:52:41
install that here and I don't think the copy and paste
1:52:48
worked correctly so let's just run that again let's become root on this side
1:52:56
and we're disabling traffic traffic is a an Ingress controller and we're going to
1:53:01
actually just use nginx um for our setup so you can see here
1:53:07
that it's already installed and the next thing that we need to do is we need to
1:53:13
then create a a folder for where our Cube config will uh will reside so let's
1:53:20
go ahead and do this so let's exit out of
1:53:27
[Music] both of these and then what we can do is just copy
1:53:37
this block of code and actually I think there's a missing step here so let's
1:53:42
create the cube directory on both folders and then we need to actually change into that directory
1:53:49
and I'll be sure to update the documentation uh By the time this video is released so once we've changed into the directory
1:53:55
we can and just go ahead and copy these commands and then now just to test we can do a
1:54:04
Cube CTL get nodes and we can see that this Argo CD cluster is up and running
1:54:10
and let's do the same on this machine and over here it's called app cluster so the the name of the cluster takes on the
1:54:17
the host name of the machine and as you can see I've created the hostname of Argo CD
1:54:23
cluster for this virtual machine and app cluster for this machine okay so now that we've done that
1:54:29
let's go ahead and quickly get Argo CD installed uh we're just going to deploy it using
1:54:35
um the Manifest files so let's copy and deploy Argo CD and then what we're
1:54:43
going to do is we're going to change it from cluster IP to node port so once it's installed
1:54:49
we can use this patch command and we'll edit service to to now be running as a
1:54:56
node port and then we can fetch the password so this is the password that's going to
1:55:02
be the default password that gets created for Argo CD so let's copy that and save that over here
1:55:09
and then what we now want to do is let's go ahead and get everything set up for
1:55:15
enabling with uh with TLS and exposing it via an Ingress controller so in order
1:55:21
to do that we need to run or rather install cert manager so I will
1:55:26
install cert manager and again I'm only doing this on the Argo CD node for now
1:55:33
so once the cert manager is installed we'll need
1:55:38
to create a cluster-wide issuer using let's encrypt
1:55:44
again this is outside of the scope of this video but if you're interested let me know in the comments below and I can
1:55:51
dive into some more detailed videos on on how this all works so now that
1:55:57
cert manager is installed we're going to go ahead and create the issuer if you're
1:56:02
following along and copy and pasting just make sure that you change your your email address here so let's save that
1:56:09
and then let's apply that so this will go ahead and create a cluster-wide issuer and we can check that that's
1:56:15
working by taking a look at the cluster issuer so let's do a cluster
1:56:24
ensure and we can see that it's created and enabled great so the next thing that we need to
1:56:31
do is we need to install the nginx controller I'm just using the nginx controller from kubernetes
1:56:37
and not doing anything special here so let's just go ahead and apply that once that gets installed we should now
1:56:45
get a an IP address that's mapped to the Ingress so we can check by doing a cube
1:56:50
CTL get Ingress
1:56:56
and we can see that there's no resources that are found yet oh rather sorry let's we didn't create an Ingress we need to check the services
1:57:02
so let's check the services and we can see that the load balancer IP address is
1:57:08
still pending but that will just take a moment and there we go we can see that the the load balancer has been created
1:57:15
and the next thing we need to do is we need to actually create an Ingress to expose this
1:57:20
so I just took this directly from the Argo CD documentation but I've included it in this guide just to make things
1:57:27
easier again if you copy and paste just make sure that you update the references to the hosts that are defined here so
1:57:34
let's create a file called Ingress
1:57:40
and then we can copy this
1:57:46
whoops let's make sure that we
1:57:51
[Music] do this correctly
1:57:57
and then we can apply that Ingress and then this time if we do
1:58:05
I get Ingress we'll see that it is um trying to get a certificate from
1:58:12
the Acme servers using cert manager and this usually just takes about
1:58:18
anywhere from 30 to 60 seconds but if we just give this a few seconds in fact we can just put a
1:58:24
a watch in front of this and we should see that this comes back and there we go so now we should be able to access our
1:58:31
Argo CD using our hostname over a secure https
1:58:37
connection so let's go back into our browser and then let's go and try
1:58:44
and access our Argo CD and there we go we can see that Argo CD
1:58:50
is up and running it it's your connection so here we can sign in using that
1:58:58
password that we had collected earlier so I'm just going to go ahead and copy this
1:59:03
and I'm going to sign in perfect so now we have a blank Argo CD
1:59:10
there are no applications no git repos nothing has been set up yet so there's a couple things that we need to do so the
1:59:16
first thing that we need to do is let's go ahead and add that second cluster
1:59:21
that we'd created so in order to do that we need to copy over our cubeconfig file and use that
1:59:30
context to register with Argo CD so again just bear with me as I go
1:59:36
through this it may appear a little bit complicated but hopefully it will make sense
1:59:42
so on this machine on the right hand side which is our application cluster which is what we want to register with
1:59:48
Argo CD we need to take a look at the config file
1:59:54
so let's take the contents of this cubeconfig file and we're going
2:00:00
to go to our host where Argo CD cluster is running and we're going to create a
2:00:06
new config here we're going to call this Argo CD sorry
2:00:11
app cluster
2:00:17
and then we'll paste the contents of that configuration in here now we need to change the IP address
2:00:23
this is the IP address that Cube CTL will talk to so since we
2:00:29
copied it from the local host of the APT cluster it won't work if we try to talk to it
2:00:35
from the Argo CD cluster so let's go ahead and change oops let's change the IP
2:00:41
address and in my case it is running on 192.168.1.20
2:00:48
and then we can save this now what we want to do is we want to export that Cube config
2:00:55
so that we can talk to the Argo CD cluster so we can do that by doing export Cube config
2:01:01
dot Cube and then we can specify the app cluster and then let's make sure that that indeed worked as expected so if we
2:01:08
do a cube CTL get nodes we can see
2:01:13
right now that it is using the Argo CD cluster so that is incorrect so what did
2:01:18
we do wrong here did we made a typo in the cube con
2:01:25
thick okay so it's always good to check so I'm glad
2:01:30
that I'm glad that we did that so now that we exported the right config
2:01:35
file we can see that we're we're now talking to the app cluster which is where our application will be deployed
2:01:41
so let's go back and take a look at our installation notes Here so we can install the Argo CD command
2:01:49
line utility which will help us do a couple of things we can change the password if we choose
2:01:55
to do so but it'll also help us register that cluster so let's copy this
2:02:00
and then let's install the Argo CD command line utility so this
2:02:06
will fetch it from Argos GitHub and then it'll move it into
2:02:11
the user local bin directory so once we've done that if you want to you can
2:02:16
go ahead and change the password um in my case I'm just going to skip over that for saving some time
2:02:24
and then what we'll do is we'll actually just go ahead and register the uh the cluster so in order
2:02:33
to do that let's just do a quick search so if we say Argo CD
2:02:39
add cluster and the top link here that comes up
2:02:46
shows us the com the command that we need to enter so basically we can just
2:02:51
copy this and there's some additional arguments that you can pass like the name if you want to override the cluster
2:02:57
name which which we will use so let's copy this
2:03:04
and then what we want to do is we want to add it's Now the default context and then we're going to call it we're
2:03:10
going to use the dash dash mean and then we're going to call this the app cluster
2:03:18
and then it's going to ask us if we want to give it the privilege to to do this we'll say yes it's going to create some
2:03:25
cluster roles a service accounts and cluster role bindings and
2:03:33
let's see why did that fail let's just make sure that that did not indeed create let's go into settings and take a
2:03:39
look at clusters okay so it didn't create it let's take a look we must have made a typo here
2:03:45
uh let's take a look at the documentation very quickly
2:03:55
what did we do here let's take a look at this one
2:04:03
so I think I'm missing
2:04:14
okay so what we need to do
2:04:19
let's actually take this because I think I may have typo let's see so
2:04:25
the name is
2:04:34
boot app cluster okay so app cluster
2:04:50
and we need to make sure we specify the default context which is what it is set
2:04:56
as so let's see why is it telling me
2:05:05
service address
2:05:18
foreign let's just make sure I've got the right context exposed here so
2:05:26
let me do
2:05:40
okay so let's see what is going on let's take a look at that config make sure
2:05:45
we've got the right context okay so it is default and when we try to do a oh
2:05:54
I know exactly what's going on again this is what happens when you do a live
2:06:00
tutorial so what we didn't do is we did not sign in to Argo CD so what we need to do is we need to do an Argo CD login
2:06:07
and then we need to log into our cluster so before we do that let's fetch that password again
2:06:15
um and before we can do that we need to switch our contacts back so let's
2:06:22
change our context back to
2:06:27
the default fetch the password and then change
2:06:37
our contacts back okay so now what we need to do is we need to log in
2:06:43
to argocd.dab.dman Dot
2:06:48
cloud
2:06:56
okay so now that we've actually connected our CLI to the Argo CD
2:07:03
instance we should be able to now register
2:07:11
and there we go it was added so again sometimes these small things will will catch you off guard
2:07:17
um but at least now we know that we we're in business okay so we can see that the
2:07:23
app cluster has now been added with the correct IP address so what we now need to do is we need to
2:07:29
set up a secondary repository where we will create a deployment and a service
2:07:35
manifest and I've already gone ahead and done that so if you take a look at my git repo I've created a repository that
2:07:43
is called git Ops complete end-to-end production and there are two
2:07:48
manifest file rather a deployment and a service file that are listed in here
2:07:54
so if we take a look at the the deployment you can see it's a very basic kubernetes deployment file
2:08:00
again this is uh outside of the scope of this uh tutorial but I I would assume
2:08:07
that you you have a good idea of how to create these manifest files and then here what I've done is I've created
2:08:13
um a placeholder that basically tells us the image but then they change me and
2:08:18
this is what will get changed with all the tags so what we need to do is uh clone this
2:08:26
repository and then let's just first make sure that the application deploys as we expect it to
2:08:31
so if I go back over here and I we no longer need to be over here but we'll
2:08:37
we'll leave that window open so let's go back to our host machine and
2:08:43
go into the projects folder and I've already cloned that Repository
2:08:51
so let's edit the deployment file and then let's just very quickly update
2:08:56
this tag so we we've already pushed a version of a an image that we built already so
2:09:03
let's go back into Docker hub
2:09:12
and then let's take a look at what it was right so this is our image name and then the tag
2:09:19
so let's just make sure that we have set this name up correctly in our
2:09:27
or deployment here and then we'll use this tag
2:09:36
okay and then bear with me because you'll see in a second in our Jenkins pipeline we'll actually update this automatically through our build process
2:09:42
but for now what I'm going to do is I'm going to add this and I'm going to commit it
2:09:51
and I've updated the image tag
2:10:01
so if we go back and take a look at our repository and we'll refresh this page you'll see that it's now got the right
2:10:07
tag in here so let's go ahead and create a application so before we can do that
2:10:13
we need to make sure that we specify the credentials for our GitHub repository
2:10:19
inside of Argo CD so let's go under settings
2:10:24
and then we'll go to repositories we want to connect a repository
2:10:29
we're going to connect via https I'm going to deploy it to the the default namespace
2:10:36
and then we can take this URL directly from here this is where our
2:10:41
manifest files reside remember this is a separate repository from our application
2:10:47
so let's go in here and create that repository for the username we want to
2:10:52
use our username and then just like we had to in Jenkins we want to make sure that we use
2:10:59
our personal access token to connect so let's specify that and
2:11:05
connect and we can see that that's successfully connected so now we can create an application so let's create an
2:11:11
application we'll give it a name so again let's give it the the same name as
2:11:18
our application so if we get that deployment file we'll
2:11:23
call our application simply this and again you could use
2:11:29
whatever you like here and then we're going to deploy it into
2:11:35
the default project we're going to automatically sync this we'll prune and self-heal
2:11:42
and we're going to get it from the repository that we just configured we'll
2:11:48
use the head and then our files are all located in the root directory so we can
2:11:54
just do a DOT slash and then here we want to make sure we select the application cluster
2:12:00
so let's select the application cluster we'll deploy it into the default namespace
2:12:05
and then we can just go ahead and create that so once we do that we can see that it's
2:12:11
already starting to sink if we click in we'll see that it has started fetching
2:12:18
our image and is deploying it and while that's going through we can actually take a look on the terminal and take a
2:12:24
look at what's happening so if we do a cube CTL get pods we can see that it is indeed pulling our
2:12:32
container and it's entering into a crash loop back off but that could just be let's see what's actually
2:12:38
happening here take a look at the events
2:12:50
quick look at this
2:13:01
so if we describe the pod let's see why it is back off restarting
2:13:20
and it could just be because we don't have enough resources or allocated but let's take a quick look
2:13:41
okay so we'll do some more troubleshooting and let's take a look at what's happening here let's take a look at the logs
2:13:50
oh it looks like when we built our container that we had a problem it's unable to find the demo app.jar so let's
2:13:59
see what happened here so if we go back to our project
2:14:07
so we expect it to create this
2:14:12
demo app.jar so let's take a look at where that actually is so if we go back to our
2:14:19
application let's take a look at the complete project let's go to source
2:14:30
Target so app Target demo
2:14:35
app.jar so it is that is where it gets created
2:14:40
but when we built this for some reason it did not work so let's let's take a look at the Stocker file one more time
2:14:46
to make sure that we're building it correctly
2:14:53
and I already see the problem here so the problem is is its app
2:14:59
so again I'm glad that we we took a look at that so let's go back here
2:15:07
and we can push that so if we do a get status we'll see that we modify the
2:15:13
docker file so let's add that let's commit
2:15:24
fixed typo and Docker file
2:15:32
and then let's push and then we'll have to rebuild that
2:15:37
again so this is the beauty of live
2:15:45
demos what we're going through everything from the beginning and we can uncover any problems but again this is
2:15:52
stuff that um you'll run into as a devop uh devop engineer
2:15:58
so it's good that you see the troubleshooting steps and possible areas that that you could run into any issues
2:16:04
so we know that this is now going to build we can see that it's running build 11. so when this finishes we can predict
2:16:12
that our new container is going to have a tag of dot 11 as it gets pushed into Docker Hub so let's go back and get that
2:16:19
ready so let's just go into here since we're doing this manually let's go back into our
2:16:25
get Ops repository let's edit that deployment and we'll change our image name to
2:16:34
11. and then let's get this staged so
2:16:42
we updated the image tag and then before we push it let's just make sure that everything
2:16:50
gets pushed up as expected and this should just take a few more
2:16:56
seconds
2:17:02
okay so it's almost done and if we go into our Docker hub
2:17:09
we'll see that the dot 11 tag has been pushed so now let's commit that
2:17:14
let's go back into Argo CD and let's do a sync so this time hopefully we should be able
2:17:22
to have a fully deployed application and it
2:17:29
looks like it is indeed so if we go back and we can check
2:17:38
our pods and we can do we can see that that is running and then these will fail off as
2:17:46
um as the other application comes online so perfect so we can give that a second
2:17:54
and everything will will sync itself back up again here and if we want to force it let's just go
2:18:00
ahead and do that and force this application to sync
2:18:07
so that is what the the problem was I'm glad that we were able to sort that out let's just go back and take a look here
2:18:16
and make sure that that one container stays running and it does and
2:18:21
we'll see that this one will um we'll drop off here in a second
2:18:31
and we can actually probably just delete that
2:18:40
and just go ahead and delete the pod [Music]
2:18:53
okay so it's not behaving so let's do this the easy way let's just actually go
2:18:58
ahead and recreate this application so let's delete the application from here
2:19:04
we'll let this delete we'll make sure that everything is cleaned up on the cluster which it is so
2:19:11
let's just go ahead and quickly create that application again deployed into default automatic
2:19:21
prune for path is dot slash as we described
2:19:28
earlier
2:19:40
okay perfect now we are healthy and synced all right so
2:19:47
now that that is running and we have our deployment and service manifests that
2:19:53
have been configured what we now need to do is we need to make sure that every time a build occurs
2:20:01
that it Updates this tag so in order to do that let's jump
2:20:07
back into our Jenkins file and we're going to need to add another
2:20:12
stage so what we'll need to do here is we'll need to use some shell script and we'll
2:20:19
use set to replace the um the tag inside of our container
2:20:24
so in order to do that let's go ahead and create a
2:20:30
a new stage so let's copy
2:20:36
the stage
2:20:41
and we can actually clean this up so there's quite a few things inside of the script tag so let's
2:20:48
clean that up and now we're going to call this Mom
2:20:55
trigger continuous delivery pipeline
2:21:01
okay so I'll go through this as slowly as possible again I do apologize I know this video is quite long but I want to
2:21:08
make sure that this is a an important step to make sure that we can automatically update the manifests
2:21:14
so here um Jenkins has the ability to trigger another pipeline by passing it
2:21:20
parameters and there's a couple of things that you need to set up for this to work so we do need to create an API token for the
2:21:28
Jenkins user and then we'll match it with a token in the build step for the
2:21:33
second pipeline but first let's just go ahead and create this um
2:21:39
uh the actual script that does that so it's a shell script and what we're going to do is we're going to actually curl
2:21:45
over to our Jenkins machine to trigger it so
2:21:50
I'm just going to go ahead and type this out so we're going to use the user admin
2:21:58
and then what we'll do is we'll create a an API token so let's just put a
2:22:03
placeholder in here for now we'll call it Jenkins Epi token
2:22:12
and then we're gonna post and then we need to specify some headers
2:22:19
here so again you can look up these headers um I mean it's not not too important uh
2:22:25
just know that you need these headers to be passed [Music] so we need to pass uh cache control and
2:22:31
we need to say no cash uh another header that we need to pass
2:22:38
is the content type
2:22:44
and what we're going to be setting is application x dot uww and it's a form
2:22:54
and it's a URL and who did
2:22:59
encoded let's just make sure we got the spelling correct here and then data that we're gonna pass
2:23:07
along so now this is the actual image tag variable that we're going to pass so
2:23:13
we're going to say image underscore tag
2:23:19
and that's equal to what we had defined earlier which is
2:23:27
image tag and then we need to specify our Jenkins
2:23:34
server which in our case is running at Jenkins dot whoops
2:23:41
jenkins.dev Dot email.cloud
2:23:48
okay so here we need to specify which job that we want to trigger so what we're going to do is let's go ahead and
2:23:55
go into Jenkins
2:24:00
and then let's create a
2:24:06
new item we'll call this
2:24:11
get Ops
2:24:17
complete pipeline so let's just make sure we we save that name we'll come back and adjust this but for right now
2:24:24
it's let's just create that so we have it uh waiting for us let's go back in
2:24:29
here so the job name so this is the second pipeline the pipeline that's going to do our
2:24:35
updating of the Manifest um for us
2:24:41
so let's pass the
2:24:47
um the the pipeline name and then what we also need to do is we need to pass some additional parameters
2:24:53
so here we need to say build with
2:25:01
parameter let's make sure we spell that correctly power and enter
2:25:10
and then a token so this is a token that will set up on our on our pipeline which
2:25:16
I'll show you here in a second and then for the token we can just call it anything we want so we can just say
2:25:21
for example get Ops token
2:25:28
and we need to close that and then end it with a single quote
2:25:38
perfect so that
2:25:44
should be all we need here
2:25:51
and if we've got all the okay so we're missing a
2:25:58
a curly bracket somewhere so let me just make sure Jenkins we've got that
2:26:07
I do not need that there I'm just going to go through and make sure I don't have any spelling mistakes
2:26:13
in here and I'm sure I will which we'll find when we when we run the pipeline but so there's a cache control with no
2:26:19
cash the header type is URL encoded we're gonna pass it the
2:26:28
image tag
2:26:33
and then that should be good okay so let's save that and then what
2:26:40
we're going to do is let's go into our Jenkins
2:26:46
and configure this pipeline so we'll do the same thing here so this remember this is the git Ops pipeline now
2:26:53
so we'll keep a maximum of two builds
2:26:58
this build is parameterized so the parameter that we used was
2:27:06
image tag so this is what will be passed in and again this image tag will be passed in based on what we're building
2:27:11
above so let's add a string parameter
2:27:18
of image tag we don't need to specify any default values
2:27:24
and then what we do need to do is
2:27:30
specify a token so where just make sure that we have that correct
2:27:51
and then we need to trigger remotely because we're gonna this is our first pipeline is going to call this Pipeline
2:27:57
and then here is where we need to specify the token that we'd made up so in our case
2:28:03
we just called it get Ops token
2:28:13
and then here we're going to again use the SCM we're going to use get
2:28:22
this time we want to make sure that we used our GitHub sorry our git Ops repo
2:28:29
so let's specify that one and we don't have a Jenkins file here yet but we'll we'll create one
2:28:36
we can use the same GitHub credentials that we'd set up earlier
2:28:43
we want to make sure that we're using the main branch
2:28:49
we'll call it Jenkins file so let's apply and Save okay
2:28:55
so now we have this pipeline built what we need to do is we now need to create
2:29:00
the Jenkins file that will replace the tags undeploy the file and push it to
2:29:05
GitHub so let's go back into our let's go back into our command prompt
2:29:12
and what we want to do here is let's take a look here for one second
2:29:18
so
2:29:25
what we need to do is we need to create a Jenkins file so
2:29:33
let's see
2:29:42
okay sorry for that delay what I was actually doing is from another machine I was copying over a Jenkins file uh just
2:29:50
to save us some time instead of going through and building it so let me uh let me show you that Jenkins file
2:29:59
so what we did is I copied over this file and again I'll walk you through it uh it'll just save us some time uh from
2:30:07
building it out and it's quite straightforward so let's go ahead and enable word wrap so just like we did
2:30:13
before we need to specify the the Jenkins agent in this case uh the label
2:30:18
that we specified matches what we've created in our Jenkins UI we've created an App name so this is
2:30:25
just the application name which will use a little later on again we'll clean up
2:30:30
our workspace it's always a good practice to do that we're checking out the get up
2:30:35
uh sorry the GitHub repository so we want to make sure we're checking out the actual repository for uh the Manifest
2:30:43
files and then this is the the trick here the trick is really just a very basic shell
2:30:49
script so if you want to run multiple commands on different lines you can just use
2:30:54
three quotes so we're just going to cut the deployment file to see what it looks like and then we're going to use said to
2:31:00
basically just search and replace uh the image tag
2:31:06
with an image tag that we're passing in as the build argument and then we're going to modify the deployment.yaml
2:31:13
and then the next stage will be just for us to push that deployment file to get this is very straightforward again we're
2:31:19
just setting our Global username email address we're going to add that deployment yaml we're going to commit it
2:31:26
with a message and then we're going to use our credentials so again this Jenkins file is not anything complicated so I just
2:31:32
wanted to save some time and copy that over for us so there there's one more modification
2:31:38
that we'll we'll have to make in our other Jenkins file so here you can see that we've got this app name that's been
2:31:43
specified so we'll need to also do this in our Jenkins file for
2:31:50
the application repository so let's go into that one which we can find over here
2:31:59
so we'll just need to go ahead and add that in here and then we do need to
2:32:07
create the application token so we didn't create the the Jenkins token before so
2:32:12
that's the other thing that we need to do so let's go back into our Jenkins
2:32:19
let's click on our username click on configure and then we want to create an API token
2:32:26
so we can give it a token name of Jenkins API
2:32:36
token so this is the token that we're going to use to
2:32:42
allow the second pipeline to be triggered from so let's copy this
2:32:48
to make sure that we have that saved and then we need to go into the dashboard
2:32:55
manage Jenkins
2:33:04
system is running just a little bit slow here
2:33:10
and then for manage Jenkins we want to manage credentials we want to create a
2:33:16
new credential we're gonna create a secret text
2:33:23
we need to paste them that secret text and then here we can call this Jenkins
2:33:31
VPI token let's give it the same name
2:33:38
and then we can create that so now that we've created that we need to then go back into our Jenkins file
2:33:47
and add an additional variable so we need to say that the Jenkins EPA token so this is what we were following
2:33:53
it down here so if we go look we see with Jenkins API token
2:33:59
but since we're calling it as a variable we'll need to Define that as well so let's also call that and we'll Define
2:34:06
that as and we called it the same name so we can just do that simply
2:34:12
great so now if everything works correctly we should be able to run our
2:34:18
pipeline the last stage of this pipeline will make a call
2:34:24
using the admin user and the Jenkins token that we just created it'll call that new job
2:34:31
with the parameter and in this case it's the image tag which will be the new updated image Tag
2:34:37
and Call that second Pipeline and that second pipeline should then trigger so if we go back and
2:34:45
take a look at the second pipeline it'll clean up its workspace check out the repository where the deployment and
2:34:52
service yamls are it'll search and replace the image tag with the build parameter tag that we just pass in
2:34:59
commit that and push it to our git repository so let's go ahead and
2:35:06
give this a run and see what happens so
2:35:12
more than likely it'll fail the first time because nothing ever works the first time but it should give us some good troubleshooting steps so let's go
2:35:20
ahead and let this let this run through so we're building the application
2:35:45
okay so it's going to go through our sonar Cube analysis
2:35:52
it's on to the build stage so now this should create a new Docker
2:35:59
image it'll tag it with 1.0.0.12 if you remember that's what we
2:36:06
had set up for our image tag to be it'll also tag it with latest
2:36:12
and if all goes well it should then call our second pipeline job
2:36:18
which will update the tag and then commit that to our git Ops
2:36:25
Repository which will then be picked up by Argo CD
2:36:30
and and and be continuously deployed so let's see we should be almost done so
2:36:37
it looks like the build finished so let's go back to our job let's look at the get UPS Pipeline and
2:36:44
see if this one actually triggered so it doesn't look like it has triggered so
2:36:50
let's see why that did not happen maybe we didn't specify the right name
2:36:56
so let's go back and take a look oh I know why because we did not save and
2:37:03
commit those files so we need to commit everything before we change it so if we go back here
2:37:11
so we're in the get Ops pipeline so this one we need to make sure that we commit our Jenkins file so let's
2:37:20
commit so this is the Jenkins file
2:37:27
and then we need to push that but then in our application we also made
2:37:33
changes to our Jenkins file so if we take a look
2:37:39
just to show you what happened here if we do a git diff on that Jenkins file we added that whole stage but we never
2:37:45
actually committed it so that's why it didn't trigger the second job so let's add
2:37:51
this as well and then added
2:37:59
CD stage and then let's push that up so now we
2:38:06
should have everything committed and if we go back into our pipeline let's go ahead and rebuild this
2:38:12
again so this time it's going to run another job in this case it's going to be bill
2:38:19
13. I guess we'll see if uh the number 13 is going to be lucky for
2:38:25
us um so let's see what's happening it looks
2:38:30
like there's a failure so not so lucky let's see what happened here let's look at the console output
2:38:38
uh app name equals to
2:38:44
oh I do not think that we actually need that in here so let me fix that
2:38:53
if we go back into our Visual Studio code
2:38:59
and it is not this is one it's this one that it's complaining about
2:39:07
so complete and let's just look at that error message again
2:39:13
yep so we'd already specified
2:39:18
this or is it duplicate so it's been a long video so you can
2:39:25
imagine um so let's
2:39:32
hit that again so it's a duplicate entry that we'd made which is why that had actually happened
2:39:39
so let's remove foreign duplicate
2:39:45
EMV okay so now
2:39:54
let's go back in and build this job
2:40:01
okay so this time it is running indeed
2:40:06
so as you can see there are lots of moving Parts when you're building a complete devops pipeline so it is
2:40:13
important that you're careful you use git as we've been doing so in case you need to go back and revert any changes
2:40:19
but hopefully um you are learning
2:40:24
um something by watching this tutorial if you do find it useful again please do
2:40:29
comment if you found this too long um I'm happy to take negative feedback as well so any
2:40:36
comment is uh is a good comment so please just uh let me know what you think if this is useful
2:40:42
these types of videos are useful it certainly does take a a lot of time for me to put these together so if you're
2:40:49
finding them useful I'm more than happy to create uh more content like this
2:40:54
so let's see here we should be almost done with our pipeline
2:41:03
a few more seconds and if we are lucky this time it will
2:41:09
kick off that second job unless of course we've made any more
2:41:17
silly little mistakes that we may need to fix
2:41:23
okay so that has now finished let's go back to our dashboard let's take a look at this job
2:41:31
and we can see that it has not triggered so let's go back and see why did that
2:41:37
not trigger so let's let's look at the output
2:41:44
of the console here and then we'll want to go all the way to
2:41:49
the bottom so we can see that it did the docker
2:41:55
login here
2:42:00
so that's okay so it looks like it did try to connect
2:42:06
and we're getting some specific warnings which is fine
2:42:17
and it looks like it does not like our token
2:42:22
so let's see what did we do wrong with that token let's go back and have a quick look
2:42:28
so we created a Jenkins API token which is stored here we scroll down and
2:42:36
take a look or signing in with the token that was
2:42:41
created
2:42:49
would be the problem here let's take a quick look
2:42:59
okay so I see what the problem is the problem is that we didn't specify the environment variable correctly so this
2:43:05
is actually incorrect the way that we need to specify this is we need to say credentials
2:43:11
and then we need to specify the credential this way
2:43:17
so let's make sure that we've got that spelled correctly let's save that
2:43:26
and then let's take a look at our status here
2:43:33
so let's go let's go get commit
2:43:39
fixed typo but this time it was in
2:43:47
trying to get this file okay so fingers crossed let's see if
2:43:53
this is the last run that we need to do so let's go ahead and build this
2:44:00
appreciate you guys hanging in there with me again this is a long video uh hopefully you did load up on some coffee
2:44:08
or some Red Bull um I will be leaving
2:44:14
um some chapters in the bottom of the video description so you'll be able to fast
2:44:19
forward and look at certain parts of this but again I'm not going to edit any of this because I think it is important
2:44:25
um I keep reiterating that but it is important to to see
2:44:30
the troubleshooting steps that need to take place as you're building these pipelines because they can get very complex and there are a lot of moving
2:44:37
parts and things that you need to remember okay so let's see what happens this time
2:44:43
let's actually go ahead and watch the console while this is all this is running
2:44:49
so let's look at the console output we should be nearing the end of our docker
2:44:55
build here and then once it pushes it we're gonna hope that this time it actually
2:45:02
authenticates to our second Pipeline and triggers the job
2:45:12
so let's see okay so it's pushed
2:45:17
successful okay so we didn't get any error messages this time now let's go back to our dashboard
2:45:24
it looks like this pipeline has indeed triggered but we do have some errors Okay so we've made progress let's let's
2:45:31
troubleshoot this one now let's take a look at what's happening here hopefully this is something
2:45:36
straightforward so let's take a look
2:45:45
and it is authenticating
2:45:50
I want to make sure that we have the right repository that we're checking out here maybe that is the
2:45:58
let's just make sure that we have the right repository so if we refresh this page
2:46:04
we want to make sure that we are indeed using this Repository
2:46:10
in our Jenkins file so let's
2:46:15
quickly make sure that that we are
2:46:24
okay so everything looks good here
2:46:29
oh and very simple we have the wrong credentials so this is
2:46:35
GitHub so we need to make sure we set the correct
2:46:40
uh credentials okay so I am pretty confident that this will be the final
2:46:46
run so let's change that in our git Ops
2:46:53
so let's add and then let's commit
2:46:58
fixed GitHub oh it's okay
2:47:04
let's push this okay and this should be our final run
2:47:12
let's go back in here build now
2:47:20
let's give this just a see it takes about a a minute for each one of these to to
2:47:27
finish so let's uh let's go through this again if you've stuck with me this far I
2:47:33
appreciate it thank you so much if this has been valuable consider subscribing to the channel giving it a thumbs up
2:47:39
sharing this video um I'm new to to YouTube so I'm sure
2:47:45
there's certain things that I could be doing better so please leave comments below let me know what I can do to provide
2:47:52
more value if there's anything that I can change if these are too long I'm happy to try and break these up into
2:47:57
smaller videos as well so any feedback would be uh greatly appreciated
2:48:04
so let's give this a few more seconds uh based on our prior runs it looks like it takes about 40 to 45 seconds for for
2:48:11
Docker to uh to finish building and pushing and the good news is our second pipeline
2:48:18
should only take a few seconds because all we're doing there is we're checking out the code and we're doing a search
2:48:25
and replace of the image tag and then just pushing that back out again so that should only take uh less than 20 to 30 seconds
2:48:33
so it looks like this is nearing its completion here so that has finished let's go back and take a look at our
2:48:40
second job and this should trigger
2:48:46
um which it did and it looks like it completed successfully so let's take a look at the console
2:48:52
output and make sure that it did update our tags as we expected it to
2:48:57
so if we scroll down so the initial the first time we we looked at the cadded
2:49:03
rather the deployment file was tag 11 we did a search and replace it updated it
2:49:09
to tag 16. and if all is well our Argo CD should
2:49:16
now be able to pick up that latest change and run version 16 so let's see
2:49:24
if we look at app details
2:49:30
we can see it is indeed running version 16 okay so thank you all for bearing
2:49:36
with me I know this was a very long video but hopefully you found this helpful
2:49:42
um again appreciate your time appreciate you sticking through to the end if
2:49:47
there's anything else that I could help you with leave a comment below with that thank you so much
