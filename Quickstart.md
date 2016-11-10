# Onshore Jousts Quickstart
This document will walk you through the process of setting up your environment, forking a joust, running tests to verify that your solution operates correctly, and, finally, submitting your solution.

### Setup
1. Install [Visual Studio Code](http://code.visualstudio.com/). Note, this is not the same as Visual Studio.
  * We will be using VS Code as our primary development environment. If you want to use Visual Studio instead, you can get it working relatively easily by using `File > Open > Project/Solution...` and selecting the `project.json` file under the test directory, e.g., `/test/DotNetCore.Test/project.json`. It should pull in the appropriate references by itself.
  * Beyond the MS family, feel free to use whatever editor or IDE you'd like, but make sure your solution works and tests correctly using the provided resources and VS Code
2. Install the required frameworks, compilers, runtimes, and/or tools required
  * For the purposes of this documentation, we will prefer [C# and DotNet Core](https://www.microsoft.com/net/core)
3. Install [git](https://git-scm.com/)
  * For Windows users, when prompted, we recommend you choose to integrate git with command prompt. [A 15 minute tutorial on git.](https://try.github.io)

### Forking and Cloning a Joust
1. Log into GitHub (if you haven't already)
2. Go to https://github.com/onshore-digital/onshore-jousts
3. [Fork and clone the Onshore Jousts repository](https://help.github.com/articles/fork-a-repo/) - note, you can stop before "Step 3: Configure Git to sync your fork with the original Spoon-Knife repository"
![](https://github.com/onshore-jousts/joust-core/wiki/forking.PNG)
![](https://github.com/onshore-jousts/joust-core/wiki/cloning.PNG)
4. Open the newly cloned repository in Visual Studio Code using File > Open Folder (the directory is probably C:\Users\\\<you>\onshore-jousts or /home/\<you>/onshore-jousts unless you specified otherwise)
![](https://github.com/onshore-jousts/joust-core/wiki/finding_directory.PNG)

### Editing a Joust
1. Open `src/DotNetCore.Joust/Program.cs` in VS Code. You may get a recommendation to install ms-vscode.csharp - install and enable it. You may also get a request to restore missing packages, go ahead and do so.
![](https://github.com/onshore-jousts/joust-core/wiki/vsc_extension.PNG)
2. You can see that Program.cs implements the IJoust interface which defines the behavior required by the Joust. The test cases will rely on IJoust.
3. Open `test/DotNetCore.Test/Joust_AddShould.cs`. Inside, you'll see a test case. Note that the test class name begins to describe the system under test Joust, as in IJoust, and the name of the tested method, Add. Setup, instantiating the system under test, is done in the class's constructor. The method `ReturnFourAddingTwoAndTwo` performs a basic test to ensure that, given the factors 2 and 2, the system returns 4.
4. Run the test by clicking "debug test"
![](https://github.com/onshore-jousts/joust-core/wiki/debug_test.PNG)
5. Add a second method under `ReturnFourAddingTwoAndTwo()` as follows:
```csharp
[Fact]
public void ReturnFortyAddingTenAndThirty()
{
  int result = solution.Add(10, 30);
  Assert.Equal(result, 40);
}
```
Ensure your test works and add more until you feel comfortable
![](https://github.com/onshore-jousts/joust-core/wiki/test_result.PNG)

### Submitting Your Solution
Finally, commit your changes and push them back to your own branch.

Command line instructions below. You can also use the Git tools built into VS Code.
```bash
git add .
git commit -m "added my tests"
git push origin master
```

After the changes are pushed, go to your repository on GitHub, click "Pull Request", and follow the steps to create your pull request.
![](https://github.com/onshore-jousts/joust-core/wiki/add_pull_request.PNG)
Once opened, others can comment on, vote on, and ask questions about your pull request.

> Check out [the tutorial](https://github.com/onshore-jousts/joust-core/wiki/Joust-0:-A-Tutorial) to complete a sample joust