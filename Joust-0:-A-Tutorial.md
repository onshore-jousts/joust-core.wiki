# Onshore Jousts Tutorial
This tutorial will walk you through completing and submitting a solution for a (relatively easy) [joust](https://github.com/onshore-jousts/joust-0). If you need help with setup, installation, or other aspects of getting ready to work on a solution, [check out the quickstart](https://github.com/onshore-jousts/joust-core/wiki/Quickstart).

### Getting Started
Let's review the requirements from the README.md file for [Joust 0](https://github.com/onshore-jousts/joust-0).

> Jousters will create an implementation of a link tester. Given a URL, the link tester will return true if the 
> link:
> 
> * Is a properly formatted http(s) link
> * Returns a "Success" class status code in response to a GET request after following any redirects
> 
> and false in any other scenario.

Quickly, we know we'll need the ability to validate a URL and make HTTP requests. Luckily, the [`HttpClient`](https://docs.microsoft.com/en-us/dotnet/core/api/system.net.http.httpclient) class, part of the .NET standard libraries, has this functionality.

Let's go ahead and start writing our implementation.

### Writing the Class
First, create a new file, `LinkTester.cs` inside `src/DotNetCore.Joust`, and have it implement `IJoust`.

```c-sharp
using System;

namespace DotNetCore.Joust
{
    public class LinkTester : IJoust
    {
        bool IsLinkValid(string url)
        {
            throw new NotImplementedException();
        }
    }
}
```

Now that we have our implementation class defined, let's update our tests to reflect that. Open `test/DotNetCore.Tests/Joust_IsLinkValidShould.cs` and update the constructor:
```c-sharp
public Joust_IsLinkValidShould()
{
    solution = new LinkTester();
}
```

> If you'd like, you should now be able to run the test, and it should fail after encountering the NotImplementedException.

### Structuring the Public Method
Now that we have a testable solution, let's start reasoning out how we'll actually implement our algorithm. We know that we'll need to validate the URL, make a request, and, if it succeeds, determine if the request was successful.

In pseudocode, we might come up with something like:
```
    if link is not valid:
      return false
    try making a request
    if we receive a response:
      if the status is ok:
        return true
    return false
```

So, with that pseudocode in mind, let's lay out the structure of our method inside `src/DotNetCore.Joust/LinkTester.cs`:
```c-sharp
    public bool IsLinkValid(string url)
    {
        if(!IsValidFormat(url))
        {
            return false;
        }
        try
        {
            var response = MakeRequest(url);
            if(IsSuccess(response))
            {
                return true;
            }
        }
        catch(Exception e)
        {
            // we'll leave this blank for now
        }
        return false;
    }
```