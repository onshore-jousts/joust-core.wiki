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

Let's go ahead and start writing our implementation.

### Writing the Class
First, create a new file, `LinkTester.cs` inside `src/DotNetCore.Joust`, and have it implement `IJoust`.

```csharp
using System;

namespace DotNetCore.Joust
{
    public class LinkTester : IJoust
    {
        public bool IsLinkValid(string url)
        {
            throw new NotImplementedException();
        }
    }
}
```

Now that we have our implementation class defined, let's update our tests to reflect that. Open `test/DotNetCore.Tests/Joust_IsLinkValidShould.cs` and update the constructor:
```csharp
public Joust_IsLinkValidShould()
{
    solution = new LinkTester();
}
```

> If you'd like, you should now be able to run the test, and it should fail after encountering the NotImplementedException.

### Structuring the Public Method
Now that we have a testable solution, let's start reasoning out how we'll actually implement our algorithm. We know that we'll need to validate the URL, make a request, and, if it manages to contact a server, determine if the request was successful.

In pseudocode, we might come up with something like:
```python
    if link is not valid:
      return false
    try making a request
    if we receive a response:
      if the status is ok:
        return true
    return false
```

So, with that pseudocode in mind, let's lay out the structure of our method inside `src/DotNetCore.Joust/LinkTester.cs`. 

>You're going to get a bunch of red squigglies in this step because we haven't defined and implemented the private methods I'm referencing here (`IsValidFormat`, etc.). I often recommend writing out a method as if the supporting methods already existed - it helps you (or at least, me) think about what you're trying to express without having to run down every single implementation detail. Kind of a compromise between pseudocode and finished product.

```csharp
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

### Writing `IsValidFormat`
Great! Now let's start writing those private methods that we referenced. First, let's write `IsValidFormat`. `IsValidFormat` needs to take a url and return true if it's a properly formatted hypertext link. From some quick research, we could probably use a [built in class](https://docs.microsoft.com/en-us/dotnet/core/api/system.uri#System_Uri_TryCreate_System_String_System_UriKind_System_Uri__), but, since this is a tutorial, we're going to write a simplistic validator using regular expressions (Regular Expressions are extremely powerful tools for validating and searching text, you can learn more about them [here](https://regexone.com/)).

Any time I write a regex, I open up [regexpal.com's RegexTester](http://www.regexpal.com/). Give it some text and a regex, and it will handily highlight all the regex matches in your text. After a bit of tweaking, I came up with: `/^http(s?)://(.*?\.)?[a-z0-9]+\.[a-z]{2,10}$/i`

> While this is close enough for our purpose, you should use a library or a regex reference for any real world work. When you finish the tutorial, go back and give it a try on your own!

Let's implement:
```csharp
private bool IsValidFormat(string url)
{
    return url != null && Regex.IsMatch(url, @"^http(s?)://(.*?\.)?[a-z0-9]+\.[a-z]{2,10}$", 
        RegexOptions.IgnoreCase);
}
```

Make sure you add `using System.Text.RegularExpressions;` to your class!

> In case you're wondering about my syntax here, the `i` flag from the original regex translates into the `RegexOption.IgnoreCase` which allows us to be case insensitive when evaluating a URL for formatting. The `@` symbol allows me to freely use backslash (\\) as an escape character within my Regex without having to escape it multiple times.

### Writing `MakeRequest`
The purpose of the `MakeRequest(string url)` method is to encapsulate the actual request out to the web and return the response.

Luckily, the [`HttpClient`](https://docs.microsoft.com/en-us/dotnet/core/api/system.net.http.httpclient) class, part of the .NET standard libraries, has the functionality we need to handle that task. We can import it with: `using System.Net.Http;`.

Let's implement:
```csharp
private HttpResponseMessage MakeRequest(string url)
{
    using(var client = new HttpClient())
    {
        try 
        {
            return client.GetAsync(url).Result;
        }
        catch(AggregateException e)
        {
            throw e.InnerException;
        }
    }
}
```

Note that we used the `using` statement to automatically dispose of our `HttpClient` once the request was complete to ensure that we are releasing resources appropriately. We also unwrapped the AggregateException that the asynchronous `GetAsync` method would throw if it ran into an error - we'll need the type of this inner exception to determine what to do in our calling code.

> We overrode the asynchronous nature of `HttpClient.GetAsync` here by immediately demanding the result for the sake of simplicity. I don't recommend this in practice.

### Writing `IsSuccess`
Finally, we need a method to examine the response data we received and determine whether or not the request was successful. [All success codes are in the format 2XX](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes), so we could check for that. However, the `HttpResponseMessage` class returned by our client above actually contains a shortcut property: `IsSuccessStatusCode`. Knowing this, we can just eliminate the method and slightly refactor our `IsLinkValid` method.

```csharp
        public bool IsLinkValid(string url)
        {
            if(!IsValidFormat(url))
            {
                return false;
            }
            try
            {
                var response = MakeRequest(url);
                if(response.IsSuccessStatusCode)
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

### Revisiting Our Catch Block
At last, we need to (well... actually just "should") make a more intelligent decision about how we handle our errors. We can see from the [`HttpClient` class documentation for GetAsync](https://docs.microsoft.com/en-us/dotnet/core/api/system.net.http.httpclient#System_Net_Http_HttpClient_GetAsync_System_String_) that it throws a couple types of exceptions. The `ArgumentNullException` should never occur, as we've already validated our url. However, `HttpRequestException` might be valid depending on the reason. 

If you're feeling ambitious, you could design error handling that would allow for a limited number of retries in cases of timeout or similar. For our purposes, we're going to return false if it fails on an `HttpRequestException` and throw anything else.

```csharp
        public bool IsLinkValid(string url)
        {
            if(!IsValidFormat(url))
            {
                return false;
            }
            try
            {
                var response = MakeRequest(url);
                if(response.IsSuccessStatusCode)
                {
                    return true;
                }
            }
            catch(HttpRequestException) { }
            return false;
        }
```

### Wrapping Up
Go back to run your tests. Once they're all passing, submit your solution (the Quickstart will walk you through submitting a new pull request).

A complete set of all code from this project can be found here: https://github.com/nixondanielj/joust-0

> You'll notice we more or less ignored the requirement for redirects from the original specs. `HttpClient` transparently follows redirects by default. For a bit of a challenge, feel free to disable redirect following and write your own mechanism!