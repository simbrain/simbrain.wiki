## Summary 

This page is for those who want to contribute to Simbrain development or build custom Simbrain scripts or in general modify or add Simbrain code.  We use [IntelliJ IDEA](https://www.jetbrains.com/idea/download/). The community edition is free.

To run Simbrain from source code, you will need to install (1) the java development kit or "JDK" (we recommend using [Amazon Corretto 17](https://aws.amazon.com/corretto/?filtered-posts.sort-by=item.additionalFields.createdDate&filtered-posts.sort-order=desc)), (2) git and related tools, and (3) an IDE, preferably IntelliJ. Once you have these programs installed, you can create a new project in IntelliJ.

## Basic process 

Here is the basic process to get it straight from the repository:

1. Run IntelliJ and from the welcome screen, click `Get from VCS`.

2. Click GitHub on the left panel, and then search for `simbrain/simbrain` and click `clone`.

3. A project will be created. It will take some time to download a bunch of things. 

4. Eventually you will see a gradle window on the right that with a `run` task in it (see below). If Simbrain then runs, you are good to go!

![run task in intellij](https://simbrain.net/images/run_task.png)

Gotchas:

- You should use java 17
- Set java 17 in Project Structure 
   1. File > Project Structure
   2. Click Project (under Project Settings) on the left panel
   3. Change SDK to 'corretto-17'

## If you plan to submit pull requests 

 First, make this make sure you have an account on http://github.com.

If you plan to make changes and submit [pull requests](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-pull-requests), you must fork the repository and then clone that fork. 
1. Click the `fork` button on the top right of this page. This creates a copy of the Simbrain repository in your personal account.
2. You can see your newly forked personal copy of Simbrain at `https://github.com/YOUR_ACCOUNT/simbrain`.
3. [Clone](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository) the repository using
   - GithubDesktop,
   - the command line, or
   - the "fast process" described above (i.e., in Intellij, click GitHub on the left panel and then search for `YOUR_ACCOUNT/simbrain` and click `clone`).

The process for making actual pull requests is [here](https://github.com/simbrain/simbrain/wiki/Submitting-a-Pull-Request).




