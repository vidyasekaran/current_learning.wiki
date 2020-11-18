# Book1 : **Pro Continuous Delivery: With Jenkins 2.0**

**What You'll Learn**

Create a highly available, active/passive Jenkins server using CoreOS and Docker, and using Pacemaker and Corosync

Use a Jenkins multi-branch pipeline to automatically perform continuous integration whenever there is a new branch in your source control system
NOTE: Multi-branch pipeline - When you create a new branch on the GitHub repo, Jenkins multibranch pipeline will automatically detect it
and create a pipeline for it based on the Jenkinsfile. To see this in action, let’s create a new branch on Github.

Describe your continuous delivery pipeline with Jenkinsfile

Host Jenkins server on a cloud solution

Run Jenkins inside a container using Docker

Discover how the distributed nature of Git and the “merge before build” feature of Jenkins can be used to implement gated check-in

Implement a scalable build farm using Docker and Kubernetes

Who This Book Is For

You have experience implementing continuous integration and continuous delivery using Jenkins freestyle Jobs and wish to use the new **Pipeline as a Code feature** introduced in Jenkins 2.0

Your source code is on a Git-like version control system (Git, GitHub, GitLab, etc.) and you wish to leverage the advantages of a **multi-branch pipeline** in Jenkins

Your infrastructure is on a Unix-like platform and you wish to create a scalable, distributed build/test farm using Docker or Kubernetes
You are in need of a highly available system for your Jenkins Server using open source tools and technologies

**Setting Up a Kubernetes Cluster**

There are various platforms on which we can set up Kubernetes. It can be Cloud, On-Premises VMs, and
even Bare Metal. To keep this demonstration simple, I have chosen to set up Kubernetes on Vagrant. To
Jenkins it does not matter where and how our Kubernetes Cluster runs.



What This Book Covers
Chapter 1, “Elements of Continuous Delivery.” A short talk on Continuous Delivery and its elements,
which are the following: importance of branching strategy, manageable and reproducible pipelines,
scalable build/test infrastructure, fungible build/test environment, and more. All the forthcoming chapters
(Chapters 2–8) are the practical implementation of the concepts discussed in this chapter.
Chapter 2, “HA Jenkins Setup Using Pacemaker, Corosync, and DRBD.” A step-by-step guide to
implement a highly available setup for Jenkins using Pacemaker, Corosync, and DRBD.
Chapter 3, “HA Jenkins Setup Using CoreOS, Docker, and GlusterFS.” A step-by-step guide to implement
a highly available setup for Jenkins using CoreOS, Docker and GlusterFS.
Chapter 4, “Setting Up Jenkins on Docker and Cloud.” A step-by-step guide to install Jenkins on various
platforms such as Linux (Fedora, Ubuntu), Docker, and Cloud (AWS).
Chapter 5, “Pipeline As a Code.” The chapter is all about the Jenkins pipeline, Jenkins multibranch
pipeline, Jenkinsfile, and Jenkins improved integration with GitHub. All this using a practical example that
involves creating a CI (build-test) pipeline for a Maven project.
Chapter 6, “Using Containers for Distributed Builds.” A step-by-step guide to creating a scalable build
farm using Docker alone and using Kubernetes.
Chapter 7, “Pre-Tested Commits Using Jenkins.” A short note on Pre-tested commits (Gated Check-in)
along with a step-by-step guide to achieve it using the distributed nature of Git and the “Merge before build
feature” of Jenkins.
Chapter 8, “Continuous Delivery Using Jenkins Pipeline.” A step-by-step guide to creating a continuous
delivery pipeline using Jenkins pipeline Job along with the required DevOps tool chain. All this using a
practical example that involves creating a CD pipeline for a Maven project


Branching Strategy is also covered...
Has details about Jmeter, Pipeline Code to Perform Static Code Analysis,
Pipeline Code to Perform Integration Testing,Pipeline Code to Publish Build Artifacts to Artifactory

*******************************************************************************************

Book 2 : Jenkins 2 Up and Running
Code Samples for book : https://resources.oreilly.com/examples/0636920064602

What Is Jenkins 2?

Jenkins 1.x versions for some time via plugins. (And, to be clear, Jenkins 2 gains much of its new functionality from major
updates of existing plugins as well as entirely new plugins.)
But Jenkins 2 represents more. It represents a shift to focusing on these features as the preferred, core way to
interact with Jenkins. Instead of filling in web forms to define jobs for Jenkins, users can now write programs 
using the Jenkins DSL and Groovy to define their pipelines and do other tasks.

DSL here refers to Domain-Specific Language, the “programming language” for
Jenkins. The DSL is Groovy-based and it includes terms and constructs that
encapsulate Jenkins-specific functionality. An example is the node keyword that tells
Jenkins that you will be programmatically selecting a node (formerly “master” or
“slave”) that you want to execute this part of your program on.

JENKINS AND GROOVY
Jenkins has included a Groovy engine for a long time. This was used to allow advanced
scripting operations and to provide access/functionality not available through the web
interface.

The DSL is a core piece of Jenkins 2. It serves as a building block that makes other
key user-facing features possible. Let’s look at a few of these features to see how they
differentiate Jenkins 2 from “legacy” Jenkins. We’ll quickly survey a new way to
separate your code from Jenkins in a Jenkinsfile, a more structured approach to
creating workflows with Declarative Pipelines, and an exciting new visual interface
called Blue Ocean.

The Jenkinsfile
In Jenkins 2, your pipeline definition can now be separate from Jenkins itself. In past
versions of Jenkins, your job definitions were stored in configuration files in the
Jenkins home directory. This meant they required Jenkins itself to be able to see,
understand, and modify the definitions (unless you wanted to work with the XML
directly, which was challenging). In Jenkins 2, you can write your pipeline definition
as a DSL script within a text area in the web interface. However, you can also take the
DSL code and save it externally as a text file with your source code. This allows you
to manage your Jenkins jobs using a file containing code like any other source code,
including tracking history, seeing differences, etc.

The filename that Jenkins 2 expects your job definitions/pipelines to be stored as is
Jenkinsfile. You can have many Jenkinsfiles, each differentiated from the others by the
project and branch it is stored with. You can have all of your code in the Jenkinsfile, or
you can call out/pull in other external code via shared libraries. Also available are DSL
statements that allow you to load external code into your script (more about these in
Chapter 6).

**The Jenkinsfile can also serve as a marker file, meaning that if Jenkins sees a**
**Jenkinsfile as part of your project’s source code, it understands that this is a**
**project/branch that Jenkins can run.** It also understands implicitly which source control
management (SCM) project and branch it needs to work with. **It can then load and**
**execute the code in the Jenkinsfile.** If you are familiar with the build tool Gradle, this
is similar to the idea of the **build.gradle** file used by that application. I’ll have more to
say about Jenkinsfiles throughout the book.

----------------------





